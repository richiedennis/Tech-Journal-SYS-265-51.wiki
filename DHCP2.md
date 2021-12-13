## Build Guide
1. Run the `nmtui` command
2. Select the 'Edit a connection' option in the menu
3. Select the interface you want to configure
4. Enter the IP address **with the subnet mask**. Note: If the subnet mask isn't entered it will enter one by default.
5. Also enter a gateway and DNS servers as well as a search domain if applicable.
6. Go back to the main menu and click activate a connection and deactivate and reactive the interface.
7. At the menu again click on 'Set system hostname' and enter your hostname. 
8. Reboot your system after for all changes to take effect. 

## DHCP Configuration
1. `sudo yum install dhcp`
2. Use a text editor to edit the file /etc/dhcp/dhcpd.conf
3. Make the file mimic the screenshot below:
![](https://github.com/richiedennis/Tech-Journal-SYS-265-51/blob/master/dhcp2.PNG)
4. `systemctl restart dhcpd`
5. `systemctl enable dhcpd`
6. `firewall-cmd --add-service=dhcp --permanent`
7. `firewall-cmd --reload`