# ssh single port forwarding
* In the nancurunir lab we saw that ssh was not enabled for our host on the 10.0.99.0 network. We cannot see ssh because it is not recognized as a trusted network for the machine.
* However, we have access to machines that are on the same network 10.0.5.0
* For this we will log into an old account samwise using ssh to create an open port
* The command you will want to use is _ssh -N -L 9000:10.0.5.32:22 samwise@10.0.5.23_
* -N is used to specify not to remote execute the code
* -L is used to bind the port 
![Single Port Forwarding](https://github.com/TannerWeinacker/SEC335/blob/5353d672cf81d08643be9c74bdc307878b835606/single_port_forwarding.PNG)
## Configuring Foxy Proxy
* First install foxy proxy by looking for a firefox extension
* Once installed, click on fireproxy and go to the option
* Create a new proxy by clicking "Add"
* In here you will want to change the Proxy Type to SOCKS5 for this example
* Your rule should look like the one below
![FoxyProxy](https://github.com/TannerWeinacker/SEC335/blob/f539c480dab4fc68492b340cd24f79a20a825933/foxy_proxy.PNG)

