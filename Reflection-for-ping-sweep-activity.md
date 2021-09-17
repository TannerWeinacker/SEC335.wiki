## Ping Sweep Script
* First things first, you cannot forget the bang
* #/bin/bash
* for ip in $(seq 2 50); do
* ''' ping -c 1 10.0.5.$ip | grep "bytes from"
* done
