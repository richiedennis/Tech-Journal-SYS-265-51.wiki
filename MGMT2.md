## Build Guide:
1. Edit the Netplan configuration file in the following directory `/etc/netplan/`. The yaml file in there should be file you are looking for.
2. Once inside the file it should look something like this: 
![](https://github.com/richiedennis/Tech-Journal-SYS-265-51/blob/master/mgmt21.PNG)
3. Edit it to look something like this (NOTE: With your addresses):
![](https://github.com/richiedennis/Tech-Journal-SYS-265-51/blob/master/mgmt22.PNG)
4. Run the command `sudo netplan apply` to make sure everything is set.
5. To set the hostname with the following command: `sudo hostnamectl set-hostname newNameHere`
6. Reboot the system and everything should be set!

