## How to install Cockpit on CentOS8:

* `sudo yum install cockpit -y`
* `sudo systemctl enable cockpit`
* `sudo systemctl start cockpit`
* `sudo firewall-cmd --permanent --add-service=cockpit`
* `sudo firewall-cmd --add-port=9090/tcp --permanent`
* `sudo firewall-cmd --reload`

## Join Ansible2 to the domain:

* On the homepage of the cockpit web browser gui, go to the right side in the configuration box and click join domain. Type in the address as well as Admin info and it should show that the domain has been joined. 