# Final Project
[[RVTM]]
## Final Project VMs

| VM Name  | LAN IP | Description |
| ---------| ------ | ----------- |
| [[FW1]]      | 172.16.1.2 WAN on 10.0.17.108 | PFSense Firewall |
| [[DockerVM]] | 172.16.1.5 | Ubuntu 20.04 Cloud Server, Docker |
| [[DHCP1]]    | 172.16.1.10 | Centos 7, Redundant DHCP, Controlled by Ansible |
| [[DHCP2]]    | 172.16.1.11 | Centos 7, Redundant DHCP, Controlled by Ansible |
| [[DC1]]      | 172.16.1.12 | Server 2019 Core, Redundant ADDS and DNS |
| [[DC2]]      | 172.16.1.13 | Server 2019 Core, Redundant ADDS and DNS |
| [[MGMT1]]    | 172.16.1.14 | Server 2019 GUI |
| [[W1]]       | 172.16.1.100-150 | Windows 10, DHCP Client, Domain Joined |
| [[W2]]       | 172.16.1.100-150 | Windows 10, DHCP Client, Domain Joined |
| [[MGMT2]]    | 172.16.1.18 | Ubuntu 20.04 Cloud Server, Ansible Management | 
| [[DFS1]]     | 172.16.1.16 | Server 2019 Core, Distributed File Services |
| [[DFS2]]     | 172.16.1.17 | Server 2019 Core, Distributed File Services |
| [[util]]     | 172.16.1.15 | CentOS 7, Domain Joined |