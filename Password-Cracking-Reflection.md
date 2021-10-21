# Relfection for Password Cracking
* Some important items to note are the use of salt, hashing algorithms, hashcat, and John the Ripper 
## Salt
### What is salt
* Salt is a unique string of characters added to a hash when created so that the hash that is produced is unique. 
### Where to find salt
* The salt string is found after the second $ in /etc/shadow, the first $ shows the hashing algorithm used for the password
![Salt](https://github.com/TannerWeinacker/SEC335/blob/9867d3bb91842530c8e6e55944662f97a6d83ec6/Salt_and_hash.PNG)
## Hashing Algorithms
[Hash Cheatsheet](https://linuxize.com/post/etc-shadow-file/)
## Hashcat
* Hashcat can be used to decrypt hashed passwords by using the hashed file and comparing it to a dictionary to find a common ground
## John the Ripper
* John the Ripper is very similar to Hashcat, it also references a dictionary to locate any similar hashes. It will do this against multiple hashing algorithms also
# Notes on the lab
* After completing the lab, I feel much more confident in my understanding of salt and hashing algorithms, I have also learned to pay attention to the address that we are attacking from the week previous. 