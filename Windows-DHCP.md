For a windows server to function as a DHCP server, you need to install DHCP Server on that box, as well as the DHCP Server Tools on the AD server.

Once installed, then you need to configure the DHCP settings. In the DHCP manager, under the IPv4, add a new scope.
* Name: Workstations, Description: General computers
* IP range: 10.0.5.150-10.0.5.200
* Subnet mask: 255.255.255.0
* Router: 10.0.5.2
* Remaining settings should be fine as default, but it doesn't hurt to verify (including Domain and DNS settings).

Once the settings are in place, then simply do an ipconfig /release /renew on the workstations in order to update their DHCP settings.