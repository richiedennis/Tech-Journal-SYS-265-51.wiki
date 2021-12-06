## Build guide:
1. Ensure that the domain controller is set on the correct network adapter. This will likely be the LAN but ensure this is correct or else the VM will not work with the rest of the systems.
2. Once logged into the box run the command `sconfig` and you should be brought to a server configuration page.
3. Select 8 on the menu and then the Index# (probably number 1) of the network adapter we are configuring to edit the network information.
4. Select 1 on the new menu and then select static and then input the proper IP address, netmask, and gateway.
4. After that is done, select 2 to enter the DNS for the server. 
5. Return back to the main `sconfig` menu and select 2 to change the computers name to the correct hostname.
6. It would also be beneficial to enter 5 in the menu and set windows updates to manual.
7. Reboot the system after all of this is completed. 
## Configure Domain Services
1. Invoke powershell by typing in `powershell` in the command line.
2. Install a domain services with the following command: `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
3. After this, install the forest with the following command: `Install-ADDSForest -DomainName _domain name here_`
4. After following the install prompts type in the `whoami` command and you should see the domain name in front of the user you are logged into. 