## High-Level Architecture:
![](https://github.com/richiedennis/Tech-Journal-SYS-265-51/blob/master/Capture.PNG)
## Components of Storage System
| Hostname | Network Address | Info |
| --- | --- | -- |
| vyos1 | 10.0.17.109 | firewall |
| wks01 | 10.0.5.150 | windows client |
| ubuntu01 | 10.0.5.30 | master server |
| ubuntu02 | 10.0.5.31 | volume server 1 |
| ubuntu03 | 10.0.5.32 | volume server 2 |
## Build Documentation
### Installation
To begin, you have to update on the packages on your ubuntu systems to make sure they are the recent version.

* `sudo apt update`
* `sudo apt install vim curl wget zip git -y`
* `sudo apt install build-essential autoconf automake gdb git libffi-dev zlib1g-dev libssl-dev -y`

Because of the version of Ubuntu we are using, we will wget the newest seaweed repository and extract it.

* `wget https://github.com/chrislusf/seaweedfs/releases/download/2.77/linux_amd64.tar.gz`
* `tar xf linux_amd64.tar.gz`

You can verify it works by running the following command:

* `./weed version`

![](https://github.com/richiedennis/Tech-Journal-SYS-265-51/blob/master/Capture1.PNG)

### Setting up the master and volume server

Run the following command to start the master server:
* `./weed master &`

![](https://github.com/richiedennis/Tech-Journal-SYS-265-51/blob/master/Capture2.PNG)
Run the command below to set up a volume server:
* `./weed volume -dir="/home/champuser/seaweedshare" -max=10 -mserver="10.0.5.30:9333" -port=8081`




## Pros & Cons
