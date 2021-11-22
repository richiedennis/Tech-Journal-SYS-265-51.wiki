# Final Project

## Final Project VMs

| Requirement  | Description | Test |
| -------------| ------------| -----|
| 1   | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.| [[1]], [[2]], [[3]],[[4]]|
| 2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.| [[1]] |
| DHCP1    | 172.16.1.10 | Centos 7
| DHCP2    | 172.16.1.11 | Centos 7
| DC1      | 172.16.1.12 | Server 2019 Core
| DC2      | 172.16.1.13 | Server 2019 Core
| MGMT1    | 172.16.1.14 | Server 2019 GUI
| W1       | 172.16.1.100 | Windows 10
| W2       | 17 | Windows 10
| MGMT2    | 
| DFS1     |
| DFS2     |
| util     |  |
