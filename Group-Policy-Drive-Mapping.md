# Group policy creation
* Create GPO: Sales Drive under SYS-255
* Security Filtering
    * Remove Authenticated Users
    * Add Sales Users
    * Add Domain Computers but deny them from applying the policy
* Edit policy
    * Under User Configuration > Preferences > Windows Settings > Drive Maps
    * Add drive map
        * Location: \\\fs01-alex\Sales
        * Drive Letter Use: S
