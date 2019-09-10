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
