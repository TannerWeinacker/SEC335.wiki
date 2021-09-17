## Useful nmap commands
* [[ nmap commands ]]
## Enabling RDP in Windows 10 powershell
* The command to use will be Set-ItemProperty -Path ‘HKLM:\System\CurrentConrtolSet\Control\Terminal Server’ -name “fDenyTSConnections” -Value 0
* In this command, you are changing the rule fDenyTSConnections value from 1 to 0 which enables the system for RDP, although when you run this command, you will still need to enable Remote desktop through the firewall using the command below:
* Enable-NetFirewallRule -DisplayGroup “Remote Desktop”
### What is “High Performance mode”
* High performance mode is a setting that makes it so your system will not go to sleep. 
## Enabling "High Performance Mode" using powershell
* Powercfg -list
* Powercfg /setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
* Powercfg -list
### Enabling print and file sharing through powershell
* Netsh advfirewall firewall set rule group="File and Printer Sharing" new enable=Yes

