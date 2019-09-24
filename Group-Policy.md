# Active Directory Users and Computers
* Under alex.local, create organizational unit (OU) "SYS255" with Accounts, Computers, and Groups.
* Create accounts "alice", "bob", and "charlie" ([priv](https://github.com/keeperazra/tech-priv/wiki/misc)).
* Move WKS01 from alex.local\Computers to SYS255\Computers.
* Create "custom-desktop" global security group and add members "alice" and "bob".

# Group Policy Management
## User policy
* Create a group policy for SYS255 called "sys255-desktop"
    * To edit simply select the new policy, don't right click
* Add "custom-desktop" to the Security Filter
    * Remove "Authenticated Users"
    * Add "Domain Computers"
        * Deny "Apply group policy" from "Domain Computers" using Advanced Delegation settings.
* Setting wallpaper
    * Download Wallpaper to C:\Wallpapers
    * Share C:\Wallpapers so all can read
    * Under User Configuration modify Desktop Wallpaper to \\AD01-ALEX\Wallpapers\wallpaper.jpg

## Computer Policy
* Create new policy under SYS255\Computers called "DisableLastLogin"
    * Only apply to Domain Computers
* Edit policy and enable "Interactive logon: Do not display last signed-in"
