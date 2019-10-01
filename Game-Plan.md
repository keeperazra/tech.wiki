Welcome to the Game Plan, also known as "How to do everything really quick." Let's get started.

Anything in code block is assumed to be default, but may be changed upon quick notice.

[Master Auth](https://github.com/keeperazra/tech-priv/wiki/Master)

# Phase one
Cabling
* fw01:
    * Network Adapter 1: SYS255-A-WAN
    * Network Adapter 2: SYS255-02-LAN-alexander.zimmerman
* wks01:
    * Network Adapter 1: SYS255-02-LAN-alexander.zimmerman
* ad01:
    * Network Adapter 1: SYS255-02-LAN-alexander.zimmerman
* dhcp01:
    * Network Adapter 1: SYS255-02-LAN-alexander.zimmerman

# Phase two
Firewall
* Start login on fw01, wks01, and ad01.
* For any install:
    * Use default settings
    * Skip product keys
    * Assign passwords
* fw01:
    * Assign Interfaces:
        * WAN: em0
        * LAN: em1
    * Interface IP:
        * WAN:
            * DHCP: no
            * IP: `10.0.17.113`
            * Subnet: 24
            * Gateway: `10.0.17.2`
            * Gateway as nameserver: yes
            * IPv6: no and leave blank
            * Decline HTTP for HTTPS
        * LAN:
            * DHCP: no
            * IP: `10.0.5.2`
            * Subnet: 24
            * Decline or leave blank all else
* ad01:
    * Network settings:
        * IP: `10.0.5.5/24`
        * Gateway & DNS: `10.0.5.2`
        * Discoverable: yes
    * Computer name:
        * `ad01-alex`
    * Reboot
* wks01:
    * Secure admin account
    * Network and sharing center > Change adapter settings > Ethernet0 2 > Internet Protocol Version 4 > Properties
        * IP: `10.0.5.100/24`
        * DNS: `10.0.5.2` (we'll be back for you)
    * Create `alex.zimmerman-loc`
    * Set properties on alex.zimmerman-loc and add to Administrators.
    * Navigate to https://`10.0.5.2` in browser
        * Hostname: `fw01-alex`
        * Domain: `alex.local`
        * WAN interface: Allow private networks to enter through WAN
    * Settings > About > Info > Rename this PC
        * `wks01-alex`
    * Switch to `alex.zimmerman-loc` after reboot

# Phase three
Downloads and stuff
* ad01:
    * Server Manager > Manage > Add Roles and Features
        * Server Roles > Active Directory Domain Services
        * Confirmation > Restart server automatically > Confirm yes
        * Install
* dhcp01:
    * Network config is likely located under /etc/sysconfig/network-script/ifcfg-eth192 but use ifconfig to verify
    * Ensure the net config looks like:
```
BOOTPROTO=none
ONBOOT=yes
IPADDR=10.0.5.3
PREFIX=24
GATEWAY=10.0.5.2
DNS1=10.0.5.5
DOMAIN=alex.local
```
* Verify above before continuing.
    * hostnamectl set-hostname `dhcp01-alex`
    * adduser -G wheel `alex` && passwd `alex`
    * systemctl restart network
        * Pray there is no issue with there not yet being a DNS server
    * yum install dhcp
* ad01:
    * Notifications > Promote to domain controller
        * Add new forest `alex.local`
        * Add DSRM password
        * Install and reboot
* dhcp01:
    * modify /etc/dhcp/dhcpd.conf
```
subnet 10.0.5.0 netmask 255.255.255.0 {
    option routers 10.0.5.2;
    option subnet-mask 255.255.255.0;
    option domain-name "alex.local";
    option domain-name-servers 10.0.5.5;
    range 10.0.5.100 10.0.5.150;
}
```
* I'm not yet restarting dhcpd because I have no idea what will happen as there is no DNS server yet. Probably will have warnings, and I assume I'd have to restart it anyway.

# Phase four
DNS and ADDS
* In ad01 DNS manager:
    * Ensure forward lookup zone for `alex.local` exists.
    * Create `10.0.5` reverse lookup zone.
    * Add PTR records for `fw01-alex` and `dhcp01-alex`.
* dhcp01:
    * If any issues occur: systemctl restart network may help
    * systemctl restart dhcpd
    * firewall-cmd --add-service=dhcp --permanent
    * firewall-cmd reload
* In ad01 Computers and Users manager:
    * Create `alex.zimmerman-adm` and promote to Domain Admin
    * Create `alex.zimmerman`
* wks01:
    * Network and sharing center > Change adapter settings > Ethernet0 2 > Internet Protocol Version 4 > Properties
        * DNS: `10.0.5.5`
    * Control Panel > System and Security > System > Change Name/Domain Settings
        * Domain: `alex.local` set with alex.zimmerman-adm credentials
* In ad01 DNS manager, verify that the proper DNS records exist (one for each host, and that the reverse lookup records match the forward lookup).
* Change wks01 to use DHCP and verify that it is functional (also check DNS here).
