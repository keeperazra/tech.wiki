# Get users
`who` is a command that displays currently logged in users, along with their terminal interface (tty1, pts/0, etc), and a timestamp as to when their session began.

`last` is a command that behaves similarly to `who`, except it displays recently logged in users as well. It also provides additional information, such as where they are connecting from if they are connecting remotely, as well as when their session ended, and how long it was open for.

# sudo vs su
Using `su` changes the session to be that of the specified user, but requires logging in as that user. Using `sudo -i` acts similarly, but requires you to use your own sudo password instead of the target user’s password.

# User management
* `useradd <opts> <name>` adds the user with the specified name.
    * `-g <group>` to add them to a group upon creation.
    * `-p <password>` to set password
* `passwd <user>` sets the password of the specified user.
* `usermod <opts> <user>` modifies the existing user.
    * `-aG <group>` adds to the specified group.
* `id` prints current user id information.

# Group management
* `groupadd <group>` creates a group with the specified name.

# File management
* `chgrp <group> <file>` changes the group of a file to the one specified.
* `chmod <perms> <file>` changes the permissions of the file.
    * Can be in octal (777) or u+rwx,g+rwx,o+rwx formats.
* `chown <user>:<group> <file>` changes the ownership and/or group of the file. Leave either <user> or <group> blank to not be changed.


# firewall-cmd
TODO

# Misc
* `man hier` - displays file system hierarchy information.
* `pwd` - current working directory.