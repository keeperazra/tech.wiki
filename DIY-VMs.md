Beginning with a set of virtual machines.
* FW03 - opensense firewall
* WKS03 - Windows workstation
* AD03 - Windows AD server
* DHCP03 - CentOS

# FW03
The first network adapter must be set to bridged. The second must be set to a custom VMnet (VMnet6) which is the 10.0.6.0/24 network.  
The WAN interface is then going to be em0, and the LAN is em1. It is possible that there will be traffic causing problems when you try to configure further than this point. From there configure only the LAN interface to be 10.0.6.2/24 and leave everything else as default/answer no.  
From the web console configure:
* Hostname: fw03-alex
* Domain: alex.local
* Allow private networks to enter through WAN
* Other settings may be managed as necessary.
Once setup is done, check for updates and install them.

# AD03
Make sure there is only one network adapter set to be on the custom VMnet6. For this box, it might be a good idea to make sure it has 4GB of RAM, and 2 processors with 2 cores.
* IP: 10.0.6.6/24
* Gateway & DNS: 10.0.6.2
* Hostname: ad03-alex
* Install ADDS and DNS
* Promote to Domain Controller and create the alex.local domain.
* Create named users (alex.zimmerman-adm and alex.zimmerman), and promote as necessary.
* Add a reverse lookup zone for 10.0.6.x and then update DNS records as necessary.

# DHCP03
These CentOS boxes have an odd issue with VMWare. You need to go into the settings, in options, under advanced, change Firmware type to BIOS. If this change is not made, the box will not boot.
* Ensure one network adapter using VMnet6.
* hostnamectl set-hostname dhcp03-alex
* adduser -G wheel alex && passwd alex
* Login and sudo -i
* Edit /etc/sysconfig/network-scripts/ifcfg-ens192:
```
BOOTPROTO=none
ONBOOT=yes
IPADDR=10.0.6.66
PREFIX=24
GATEWAY=10.0.6.2
DNS1=10.0.6.6
DOMAIN=alex.local
```
* systemctl restart network
* yum install dhcp
* Edit /etc/dhcp/dhcpd.conf:
```
subnet 10.0.6.0 netmask 255.255.255.0 {
    option routers 10.0.6.2;
    option subnet-mask 255.255.255.0;
    option domain-name "alex.local";
    option domain-name-servers 10.0.6.6;
    range 10.0.6.200 10.0.6.225;
}
```
* systemctl start dhcpd
* systemctl enable dhcpd

# WKS03
* One network adapter, VMnet6
* Configure password for Administrator
* Configure IP to use DHCP
* Hostname: wks03-alex
* Join to alex.local
