[Private mirror](https://github.com/keeperazra/tech-priv/wiki/dhcp01)

# VSphere config
* Network adapter 1: SYS255-02-LAN-alexander.zimmerman

# Config
* Use ifconfig to identify the interface name
* Config files are located under /etc/sysconfig/network-script/ifcfg-`<interface>`
* Use nano and ensure:
```
BOOTPROTO=none
ONBOOT=yes
IPADDR=10.0.5.3
PREFIX=24
GATEWAY=10.0.5.2
DNS1=10.0.5.5
DOMAIN=alex.local
```
* `systemctl restart network`
* `hostnamectl set-hostname dhcp01-alex`
* Relog to view changes.
* `adduser -G wheel alex`
* `passwd alex`

# DHCP install and config
* `sudo yum install dhcp`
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
* `sudo systemctl (re)start dhcpd`
* `sudo systemctl enable dhcpd` to run at startup
* [[firewall-cmd|Commands#firewall-cmd]] `--add-service=dhcp --permanent` then reload

## Changing max lease
* Target: 1 hour default, 4 hour max
* modify /etc/dhcp/dhcpd.conf
```
subnet 10.0.5.0 netmask 255.255.255.0 {
    option routers 10.0.5.2;
    option subnet-mask 255.255.255.0;
    option domain-name "alex.local";
    option domain-name-servers 10.0.5.5;
    range 10.0.5.100 10.0.5.150;
    max-lease-time 14400;
    default-lease-time 3600;
}
```

# Disable remote root
* `sudo nano /etc/ssh/sshd_config`
* Find the line `#PermitRootLogin yes`
* Change it to `PermitRootLogin no`
