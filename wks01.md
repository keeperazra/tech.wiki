[Private mirror](https://github.com/keeperazra/tech-priv/wiki/wks01)

# Vsphere config
* Network Adapter 1: SYS255-02-LAN-alexander.zimmerman

# Windows config
* Assign password to Administrator account
* Network and sharing center > Change adapter settings > Ethernet0 2 > Internet Protocol Version 4 > Properties
    * IP: 10.0.5.100
    * Subnet: 255.255.255.0
    * DNS: 10.0.5.5 [1]
* Settings > About > Info > Rename this PC
    * wks01-alex
* Run lusrmgr.msc
    * Create new user
        * User name: azimmerman-loc [2]
        * Full name: azimmerman
        * Description: azimmerman local account
        * Set password, leave options unchecked
    * Set properties on azimmerman
        * Add to group `WKS01-ALEX\Administrators`
    * Ideally never use Administrator account again

# Notes
[1]: Originally 10.0.5.2. Changed per [[ad01#Host configuration]].    
[2]: In future, should be alex.zimmerman-loc / Alex Zimmerman LOC / Alex Zimmerman local account