# Metasploit Guide
* To run Metasploit use the following command: _msfconsole_
### Using a particular exploit
* _use exploit/multi/http/phpmyadmin_lfi_rce_
* For this example I used a http phpmyadmin exploit
### Checking the options for the exploit
* _options_
* Here is a preview of what the options menu would look like for the exploit above
![Exploit Options](https://github.com/TannerWeinacker/SEC335/blob/41529a29e2cfab8e02df3493e0d1076e199b0f0c/exploit_options.PNG)
### Setting options for the exploit
* Use the _set *OPTION*_
* Example for setting options below
![Exploit_Settings](https://github.com/TannerWeinacker/SEC335/blob/e2956b617755ca1ecff7f17f35cf2ec88431fe6d/exploit_set_options.PNG)
### To run an exploit
* Use the command _exploit_ or _run_
### To open a shell
* _shell_
#### To get a more interactive shell
* _python -c 'import pty; pty.spawn("/bin/bash")'_

