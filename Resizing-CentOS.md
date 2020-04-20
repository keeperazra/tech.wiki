```bash
vi /etc/default/grub

#### /etc/default/grub ####
~~~ File contents ~~~
GRUB_CMDLINE_LINUX="existing contents vga=ask"

:wq

grub2-mkconfig -o /boot/grub2/grub.cfg

reboot
```
There should be an option to pick out what screen size you want. Choose something you like and then convert the HEX id to decimal and then enter the letter that represents it to use it temporarily. Then continue boot. My favorite is 834, which is a 32 channel slightly bigger than 1024x764.
```bash
vi /etc/default/grub

#### /etc/default/grub ####
~~~~ File contents ~~~~
GRUB_CMDLINE_LINUX="existing contents vga=834"

:wq

reboot
```
Congrats, it should now be in the size you selected.