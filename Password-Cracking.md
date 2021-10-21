### Where to find Password Hashes
* You can locate password hashes in /etc/shadow  
## Understanding the shadow file 
* [Hash Algorithms](https://linuxize.com/post/etc-shadow-file/)
* The format consists of the Username:$_algorithm identifier_:$salt: Hash Value
### unshadow
* The format to follow is unshadow _Password file_ _Shadow File_ > output file
### cracking with john
* The format to follow is john --wordlist=_Cracked Password File Location_ --rules _unshadow location_
* [Useful Link for jtr](https://www.kali.org/tools/john/)
### cracking with hashcat
* Format to use hashcat -m _Hashing algorithm_ -a 0 -o _Output file_ _hash file_ _Dictionary_
# Reflection
* [[ Password Cracking Reflection ]]

