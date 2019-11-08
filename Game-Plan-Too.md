[[web01]] will be replaced with blog01. This is how it will be configured, and some "blogging" software will be installed. This has been tested and rehearsed on a CentOS box in the [[DIY VMs]] setup.

* Login as root
* hostnamectl set-hostname blog01-alex
* adduser -G wheel alex && passwd alex
* Login as alex
* sudo -i
* Edit /etc/sysconfig/network-scripts/ifcfg-ens192:
```
BOOTPROTO=none
ONBOOT=yes
IPADDR=10.0.6.9
PREFIX=24
GATEWAY=10.0.6.2
DNS1=10.0.6.6
DOMAIN=alex.local
```
* systemctl restart network
* IN ADDS: add DNS entry
* Edit /etc/ssh/sshd_config and set PermitRootLogin no
* yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd
* ream join --user=alex.zimmerman-adm@alex.local alex.local
* yum install epel-release yum-utils
* yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm
* yum-config-manager --enable remi-php73
* yum install php php-apcu php-intl php-mbstring php-xml php-mysql mariadb-server
* cd /var/www/html
* wget https://releases.wikimedia.org/mediawiki/1.33/mediawiki-1.33.1.tar.gz
* gunzip mediawiki-1.33.1.tar.gz
* tar -xf mediawiki-1.33.1.tar
* rm mediawiki-1.33.1.tar
* mv mediawiki-1.33.1 mediawiki
* firewall-cmd --add-service=http --permanent
* firewall-cmd --add-service=https --permanent
* firewall-cmd --reload
* Edit /etc/httpd/conf.d/welcome.conf and comment out all the lines
* systemctl start httpd
* systemctl start mariadb
* From wks, login as an admin and navigate to http://blog01-alex/mediawiki/
* Use default settings until you get to the name of the wiki.
* Name of wiki: SYS255
* Your username: Alex
* User rights profile: Authorized editors only
* Disable outbound mail
* Only use vector
* Use both editors
* Skip everything else and finish the install.
* Move the downloaded LocalSettings.php file to C:\TempShare
* Share the TempShare folder on the network, but only make it accessible to the owner.
* On blog01, yum install samba-client
* smbclient -W ALEX -U alex.zimmerman-adm //wks02-alex/TempShare
* get LocalSettings.php
* exit
* restorecon -r LocalSettings.php && chmod 644 LocalSettings.php
* Make sure LocalSettings.php is inside the mediawiki directory.
* MediaWiki should now be functional, but be sure to remove C:\TempShare from wks.
