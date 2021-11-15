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

**After all that is done you should be able to use your Windows 10 box to browse to SeaweedFS on port 9333!**

![](https://github.com/richiedennis/Tech-Journal-SYS-265-51/blob/master/54829781-13ff5880-4caf-11e9-83e5-915b139a4519.png)


## Pros & Cons
For me, the cons of SeaweedFS far outweigh the pros. For the newer versions of Ubuntu, it is extremely hard to set up. I scoured the web for hours as well as spent hours in the CNCS tutoring sessions trying to figure out how to properly install Seaweed. The only way I could find out how is by grabbing an executable file from the release repository but because it is an executable and not the actual command it doesn't allow you to create seaweed.service files that work properly. The only pros to me look like it is rather easy to set up if all the versions weren't as new and were similar to the ones found in the tutorials online and on the creator's page. However, because everything has been updated, it makes it difficult for someone nowadays to use SeaweedFS. 
Overall, this backend file storage application is more trouble than its worth. I would not recommend anyone try to suffer through setting this up properly. Even the CNCS tutors who had experience with this very same project were stumped as I was and I spent much more time than I should have just trying to get all the things I needed to be installed and configured. Use a different application. 
