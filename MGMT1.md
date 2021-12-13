## Build guide:
1. Ensure that the domain controller is set on the correct network adapter. This will likely be the LAN but ensure this is correct or else the VM will not work with the rest of the systems.
2. Once logged into the box run the command `sconfig` and you should be brought to a server configuration page.
3. Select 8 on the menu and then the Index# (probably number 1) of the network adapter we are configuring to edit the network information.
4. Select 1 on the new menu and then select static and then input the proper IP address, netmask, and gateway.
4. After that is done, select 2 to enter the DNS for the server. 
5. Return back to the main `sconfig` menu and select 2 to change the computers name to the correct hostname.
6. It would also be beneficial to enter 5 in the menu and set windows updates to manual.
7. Reboot the system after all of this is completed. 
8. Within the server manager, install AD DS and AD LDS Tools, DHCP Server Tools, DNS Server Tools, and File Services Tools.
9. In Active Directory Users and Computers, create two new users, first.lastname and first.lastname-adm. Add the -adm account to the Domain Admins group.
10. Invoke the DNS Manager and create a reverse lookup zone.
11. Create A and PTR records for all all the systems within the domain.

## Domain Wallpapers
1. Create a GPO in the Domain for this task
2. Edit the GPO and expand **User Configuration, Policies, Administrative Templates, Desktop** and then click on Desktop
3. Enable Desktop Wallpaper and add a directory of a picture you want as the wallpaper with the file directory name formatted like: \\MGMT1-FINAL\Folder\Picutre.jpg