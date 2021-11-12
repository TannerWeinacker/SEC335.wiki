# Linux File permissions
* --- (User) --- (Group) ---(Other)
* This is set up 4,2,1
* Example: if a file permission is set to 640 that means the User can read, write, and execute | The group can read | and others can do nothing
## How to change ownership
* chown (new owner) filename
## How to change group
* chgrp (new owner) filename
## Using Find
* find / -perm -4000 -maxdepth 5 2>/dev/null
## Using find to search for a specific type
* find /etc/ -perm -o+w -type f 2>/dev/null