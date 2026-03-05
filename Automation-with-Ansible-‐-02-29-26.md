# Corrections and Notes

Lab was quite long.  I made lots of typos.  Please, please check for typos.

The lab doc notes that semuadmin.webadmin is deprecated, so I looked for another one and found... Semuadmin.  I only realized that I had actually done this just now going over this doc, but it was properly functional and worked fine.

I was and still am entirely unable to get ansible functional on my wks VM.  Trying to install OpenSSH Server simply hangs and eventually gives up.  If I check Proxmox while it's going, it typically shows somewhere in the range of 102-105% cpu usage.  I tried 3 different install methods, and eventually gave up and continued the lab without it.

Steps to setup ansible were largely simple.  Only really needed to install ansible on the controller with the below command and setup the machines to be controlled with functional ssh.

sudo apt install ansible sshpass python3-paramiko

Additionally windows machines will need to be set to use PowerShell by default and for the controller to send PowerShell commands.


Wind: 
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force

Ctrl:
Add "ansible_shell_type=powershell" to windows inventory file settings.


# 3 Terms

1. Ansible: An open source IT automation engine for managing multiple machines.
2. Windows SSH: Windows uses OpenSSH for its SSH server.  It is a default feature on many modern versions. (Also open source)
3. Chocolatey: An open source package manager for windows.




Ref: https://github.com/tnugent371/SYS265/tree/main/ansible

