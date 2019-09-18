# Get users
`who` is a command that displays currently logged in users, along with their terminal interface (tty1, pts/0, etc), and a timestamp as to when their session began.

`last` is a command that behaves similarly to `who`, except it displays recently logged in users as well. It also provides additional information, such as where they are connecting from if they are connecting remotely, as well as when their session ended, and how long it was open for.

# sudo vs su
Using `su` changes the session to be that of the specified user, but requires logging in as that user. Using `sudo -i` acts similarly, but requires you to use your own sudo password instead of the target user’s password.

# firewall-cmd
TODO

# Misc
* `man hier` - displays file system hierarchy information.
* `pwd` - current working directory.