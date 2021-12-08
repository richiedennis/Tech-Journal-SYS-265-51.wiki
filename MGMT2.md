## Build Guide:
1. Edit the Netplan configuration file in the following directory `/etc/netplan/`. The yaml file in there should be file you are looking for.
2. Once inside the file it should look something like this: 

`network:
  version: 2
  renderer: networkd
  ethernets:
    ens3:
      dhcp4: yes`
