# Lab 4-2 Small Enterprise Set Up
1. Design: 
First thing I did for this lab was create a subnet table that fulfilled the requirements: 
Default Subnet (VLAN 1) used for networking services such as DHCP and DNS (150 IP's)

"Clinic" VLAN used for Dr.'s and Nurses (300 IP's)

"Visitor" VLAN used by patients and guests (300 IP's)

"Office" VLAN used for administrative staff (300 IP's)

"Counseling" VLAN used by mental health practice (150 IPs)

My subnet table that was given the go ahead from the Professor: 
![image](https://user-images.githubusercontent.com/71035380/192307898-dd623b72-fc3e-43d5-b570-95e7d1c796f7.png)

I then created different boundaries using text fields and lines. Followed by populating the workspace with the needed devices to complete the lab. It looked something like this: 
![image](https://user-images.githubusercontent.com/71035380/192307244-7f34ee4c-6487-4b90-ad82-7556fbf264b6.png)

2. Build the network: 
1. Configure the hospital router; in this case it was the multilayer switch: 
- Enable Routing (run ip routing in the CLI)
- Add VLANs to Router (Navigate to the VLAN database and add the VLAN Id's and names)
- Add IP addresses to VLAN interfaces: 
- ip routing 
- enable 
- int vlan 100 (number changes each time for the different VLAN's)
- ip address 10.23.0.1 255.255.255.0 (IP and subnet changes each time)
- no shutdown (DO not forget this as it activates the subnet.)'
I then configured the Fast Ethernet ports 1 & 2 as trunk ports. This allowed for VLAN communicate between the core switches. 

2. Configure North-Core Switch: 
- Add the VLANs to the database. Navigate to the appropriate tab in PT and add the VLAN names and ID's (Same as you did for the Hospital Router). Go to the CLI and add the ip addresses and subnets for the different VLAN's. I used port 1 as a trunk port to be able to communicate with the router, then I connected the switch to the router with a copper crossover cable. I used port 0/2 as a trunk port to connect to the edge switch. 

3. Configure North Wing Edge Switch: 
- I designated port 18 as a trunk port so it could communicate with the core switch
- I assigned the different ports to the different subnets: 6 to Clinic, 4 to Visitor & 6 to Office: 
Run these commands to assign multiple ports to a VLAN @ once: 
- (config)interface range FastEthernet 0/x-y (x-y being the desired ports to be set to VLANs)
- (config-if-range)switchport access vlan x (x being the desired VLAN target) (defines the vlan for all ports in the range) 

4. Configure Data-Center-Core switch: 
- Since this switch is connected to the router and the DHCP server, we do not need to assign any ports as trunk ports. 
- This switch will only need vlan 1 being set up so run the commands: 
- int vlan 1 (number changes each time for the different VLAN's)
- ip address 10.23.7.1 255.255.255.0 (IP and subnet changes each time)
- no shutdown (DO not forget this as it activates the subnet.)'

5. Configure DHCP Server: 
- Assign the DHCP server with a default gateway, and IP + subnet. From the subnet DHCP/DNS. 
- Configure the different server pools for each subnet and make sure to utilize 'serverPool' for the DNS/DHCP: 
![image](https://user-images.githubusercontent.com/71035380/192322737-f3a788f0-4400-44d8-8770-4f1aee91ad0e.png)
- The DHCP service needs to turned on. 
- Connect the DHCP server to the Data Center Core Switch. Neither ports have to be trunk, leave them as access. 
- To get DHCP working on the network navigate to the Hospital Router and run the 'Helper' commands: 
- Interface vlan 100 (Change the VLAN number and make sure to run these commands for each VLAN): 
- ip helper-address 10.23.7.2 (Does not change, keep this command the same for each different VLAN. (Use the DHCP server IP Address)): 

6. Configure Clients in the North Wing Edge Switch: 
- Since the DHCP server is configured and DHCP services are functioning we can now add three PC's that will connect directly to the switch. Once these PC's are connected (Connect one PC to the different VLAN ranges we set earlier in the lab on the North Wing Core Switch) we can simply navigate to each PC's interface and select DHCP. There should be addresses assigned to each PC from each Subnet range. 
Ping a PC on a different Vlan to make sure that the network configurations have worked. 

7. Configure DNS: 
- Open the DNS server and assign it the same default gateway as the DHCP server, then assign the IP address: '10.23.7.3' to the DNS server. Connect this server to the Data-Center-Core switch. 
- Open the DHCP server and go to the DHCP server pools and add the ip address: 10.23.7.3 to each server pools DNS server address field. 
- Now go to the DNS server and add the appropriate A records. It should look something like this: 
![image](https://user-images.githubusercontent.com/71035380/192326831-9888ef69-27d3-4bed-905e-549af6ac5c01.png)

- Go to each PC on the network and open command prompt. Run the command ipconfig /renew so the PC's have DHCP addresses and DNS is incorporated into these network configurations. Ping one of the DNS names from a PC. This ping  should work. We are done:)