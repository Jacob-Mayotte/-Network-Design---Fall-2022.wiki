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
- I designated port 18 as a trunk port
