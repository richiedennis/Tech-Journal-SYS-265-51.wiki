* configure networking and netplan on your ubuntu system.

1. Figure out active networks with : `ip a`
2. Figure out the default netplan file by running `ls /etc/netplan/`
3. Edit this file to match step 5 on the following link: https://vitux.com/how-to-configure-networking-with-netplan-on-ubuntu/
4. Run the command: `sudo netplan apply`
* The differences in adding a sudo user

1. `adduser richard`
2. `usermod -aG sudo richard`
* some of the frequently used docker commands you have been exposed to.  

* `docker ps`: lists all of the active containers
* `docker images`: list all of the downloaded images on the system
* `docker run`: starts a container
* `docker stop`: stops a container


