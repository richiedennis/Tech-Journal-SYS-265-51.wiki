## Build Guide:
1. Edit the Netplan configuration file in the following directory `/etc/netplan/`. The yaml file in there should be file you are looking for.
2. Once inside the file it should look something like this: 
![](https://github.com/richiedennis/Tech-Journal-SYS-265-51/blob/master/mgmt21.PNG)
3. Edit it to look something like this (NOTE: With your addresses):
![](https://github.com/richiedennis/Tech-Journal-SYS-265-51/blob/master/mgmt22.PNG)
4. Run the command `sudo netplan apply` to make sure everything is set.
5. To set the hostname with the following command: `sudo hostnamectl set-hostname newNameHere`
6. Reboot the system and everything should be set!

## Docker (run the following commands):
1. `sudo apt update`
2. `sudo apt install apt-transport-https ca-certificates curl software-properties-common`
3. `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
4. `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`
5. `sudo apt update`
6. Run the command `apt-cache policy docker-ce` to ensure the repositories are in place.
7. `sudo apt install docker-ce`
8. Run `sudo systemctl restart docker` and then `sudo systemctl status docker` to ensure docker is installed and running. 

## OwnCloud (run the following commands to get OwnCloud up and running):
1. `sudo apt update && sudo apt upgrade`
2. `sudo docker run -e OWNCLOUD_DOMAIN=localhost:8080 -p8080:8080 owncloud/server1`
3. Navigate to docker01 on port 8080 and OwnCloud should be running on the domain. 
