## Ping Sweep Script
* First things first, you cannot forget the bang
* #/bin/bash
* for ip in $(seq 2 50); do
* ''' ping -c 1 10.0.5.$ip | grep "bytes from"
* done
* All we are doing here is creating a for loop that will use the sequence 2-50 for the last octet and will ping the specified IP address once 
* When running the script you can do "bash range_scan.sh > sweep.txt
* using the > (learn name for this) allows you to dump the output into a txt file or any file of your choosing
## Reflection
* [[ Reflection for ping sweep activity ]]