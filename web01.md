* Do the cabling, as usual
* login as root, `adduser -G wheel alex && passwd alex`
* `hostnamectl set-hostname web01-alex`
* Disable remote ssh login.
* configure /etc/sysconfig/network-scripts/ifcfg-ens192
```
BOOTPROTO=none
ONBOOT=yes
IPADDR=10.0.5.4
PREFIX=24
GATEWAY=10.0.5.2
DNS1=10.0.5.6
DOMAIN=alex.local
```
* restart network daemon
* Don't forget to do DNS.
* Install httpd.
* firewall-cmd add http and https, permanent, and reload.
