# Reflection for Gloin
## What gave you trouble with this Target? 
* I had trouble with finding the initial exploit, I used tools such as sqlmap and attempted to run exploits on the rdp port 3389 and could not find anything. I then attempted to execute sql injections into the login page on the browser and when I simply put _' or 1=1 --+_ I found entry
## What did you need assistance with? 
* I needed a little guidance when it came to determining what vulnerability to exploit. I was in the right direction every time, I just had a lack of confidence that brought me to asking a classmate for some guidance.
## How might the vulnerabilities be mitigated by the systems administrator and developer?
* The vulnerabilities can be mitigated by setting up proper error handling so that these commands cannot be run in the web browser.