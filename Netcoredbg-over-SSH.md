This is specifically a guide for how to debug with `netcoredbg` over `ssh` targeting a Windows "client" to run a Windows application on the Windows machine, while debugging in Neovim on the machine you ssh "from"

This is handy for cases like mine, where you do your development on a Debian machine over SSH, and you want to "push" and remote debug a windows app on a windows box.

# Requirements

## Have a secure ssh key ready on your "from" machine
You already have gone through all the steps such that you have a ssh key generated for your "from" machine to ssh into the Windows box

## Setup OpenSSH server on the windows box

**Note the following: Many steps below refer to `<username>`, it should be your windows username you see under `C:/Users/`**

We actually *dont* want to set it up as an automatic service. This is because when run as an automatic service on windows it runs under the System user, which does *not* have access to the Gui. We have to instead create a startup file in an actual logged in users startup folder to fire up their own instance of openssh server under their account.

1. Execute the following as admin in powershell
```
# Install OpenSSH
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
# Initialize as admin
Start-Service sshd
Stop-Service sshd
# Confirm the Firewall rule is configured. It should be created automatically by setup. Run the following to verify
if (!(Get-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -ErrorAction SilentlyContinue | Select-Object Name, Enabled)) {
    Write-Output "Firewall Rule 'OpenSSH-Server-In-TCP' does not exist, creating it..."
    New-NetFirewallRule -Name 'OpenSSH-Server-In-TCP' -DisplayName 'OpenSSH Server (sshd)' -Enabled True -Direction Inbound -Protocol TCP -Action Allow -LocalPort 22
} else {
    Write-Output "Firewall rule 'OpenSSH-Server-In-TCP' has been created and exists."
}
```
2. Now as the normal user, ensure the directory `C:/Users/<username>/.ssh/` exists

3. Copy each of the following files from `C:\ProgramData\ssh` to `C:/Users/<username>/.ssh/` (if any dont exist, skip em)
* ssh_host_dsa_key
* ssh_host_ecdsa_key
* ssh_host_ed25519_key
* ssh_host_rsa_key
* sshd.pid
* sshd_config (this one should for sure exist though)

4. Create the file `C:/Users/<username>/.ssh/authorized_keys` (make sure it doesnt have an extension), if you are familiar with ssh you should know what to do with this file. Copy your public key into this, if this is unfamiliar to you, google the process of how to setup key auth for ssh in general, this guide assumes you are already comfortable and familiar with ssh

5. Edit `C:/Users/<username>/.ssh/sshd_config` now and update the following values:
```
HostKey C:/Users/<username>/.ssh/ssh_host_rsa_key
HostKey C:/Users/<username>/.ssh/ssh_host_dsa_key
HostKey C:/Users/<username>/.ssh/ssh_host_ecdsa_key
HostKey C:/Users/<username>/.ssh/ssh_host_ed25519_key

AuthorizedKeysFile	C:/Users/<username>/.ssh/authorized_keys

PidFile C:/Users/<username>/.ssh/sshd.pid
```
6. Create the file `C:\Users\steff\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\sshd-interactive-mode.bat` with the contents:
```
powershell -windowstyle hidden -command C:\Windows\System32\OpenSSH\sshd.exe -f C:\Users\<username>\.ssh\sshd_config
```
7. Run that bat file, it should open a terminal and then minimize it
8. While that is open and running, confirm you can now successfully ssh into your windows box without a password prompt
9. To test opening Gui programs works, try the following `ssh <username>@<machineName> notepad`, this should cause notepad to pop open on the windows box

## Install netcoredbg on the windows machine
1. Head to https://github.com/Samsung/netcoredbg/releases/latest and download the win64 zip. Extract it out to a folder, I typically put the contents in `C:/Program Files/netcoredbg/`, such that the file C:/Program Files/netcoredbg/netcoredbg.exe` now exists

2. Add `C:/Program Files/netcoredbg/` to system path

3. You'll need to restart your openssh server from step 7 above by cancelling with Ctrl-C, then re-running the bat file

4. If you open a new terminal you should be able to confirm that `netcoredbg --version` works

5. Additionally from your other machine you should be able to do `ssh <username>@<machineName> "netcoredbg --version"` as well

## Setup the launch.json

The launch.json has 2 extra fields for SSH setup, other than that its largely the same, but setting these triggers an `scp` copy of the CWD to `C:/Users/<username>/AppData/Local/Temp/<project-Name>/`, then it runs netcoredbg off that

```
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "cs",
            "name": "netcoredbg - ssh",
            "request": "launch",
            "program": "Your.Project.Name.dll",
            "cwd": "${workspaceFolder}/Your.Project.Name/bin/Debug/net8.0/",
            "ssh": {
                "user": "<username>",
                "domain": "<machine name>"
            }
        }
    ]
}
```

A caveats to keep in mind: **double check it is indeed `net8.0` in cwd, if you are specifically targeting windows this can instead be `net8.0-windows` in the bin folder.**

Also, **make sure you build your project first before pushing**, I havent configured automatic building yet for this setup, so it will just blindly push whatever you have atm in the bin folder without doing a fresh build.

## Run and debug!

You should now be able to invoke `<leader>dr` to run the debugger, and it'll prompt you with the option to use `netcoredbg-ssh` option, itll then `scp` the contents of the CWD directory in your launch json over to the temp folder on the windows machine, then run it with `netcoredbg` over ssh!

Breakpoints, inspecting values, etc should all work as normal!