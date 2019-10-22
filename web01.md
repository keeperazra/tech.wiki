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
* yum install httpd
* firewall-cmd configuration:
    * firewall-cmd --add-service=http --permanent
    * firewall-cmd --add-service=https --permanent
    * firewall-cmd --reload
* systemctl start httpd
* Can edit /etc/httpd/conf.d/welcome.conf to disable the default welcome message.
* Files for the httpd are located at /var/www/html.

Adding to a windows domain
* Add the packages realmd, samba, samba-common, oddjob, oddjob-mkhomedir, sssd
* Then execute `realm join --user=alex.zimmerman-adm@alex.local alex.local`