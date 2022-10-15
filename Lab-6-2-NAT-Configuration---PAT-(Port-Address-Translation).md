In Dynamic Nat, translations are made IP to IP. So you need as many global IP addresses as you have inside local addresses. That's an issue if you have few global IP addresses and hundreds of inside local addresses to translate. In such situations, you need to use PAT.

For this lab,  we are going to configure the topology below so that the private address PCs (on the 192.168.0.0/24 network) will all use 30.0.0.120 as their (shared) Public IP address

### Configure Router Interfaces: 
Router1 (R1): 
- Router>enable
- Router#configure terminal
- Router(config)#hostname R1
- R1(config)#interface fastethernet 0/0
- R1(config-if)#ip address 192.168.0.1 255.255.255.0
- R1(config-if)#no shutdown
- R1(config-if)#exit
- R1(config)#interface serial 0/0/0
- R1(config-if)#ip address 30.0.0.1 255.0.0.0
- R1(config-if)#no shutdown
- R1(config-if)#exit

Router2 (R2): 
- Router>enable
- Router#configure terminal
- Router(config)#hostname R0
- R0(config)#interface fastethernet 0/0
- R0(config-if)#ip address 20.0.0.1 255.0.0.0
- R0(config-if)#no shutdown
- R0(config-if)#exit
- R0(config)#interface serial 0/0/0
- R0(config-if)#ip address 30.0.0.2 255.0.0.0
- R0(config-if)#no shutdown
- R0(config-if)#exit

### Configure Routing
On Router 1: Set the Default Route (or Gateway of Last Resort) to Router 2

- ip route 0.0.0.0 0.0.0.0 30.0.0.2
At this point, there should be no connectivity between the PCs and the external networks/server. Ping will fail to 20.0.0.2

### Configure Port Address Translation (PAT) on R1: 
First, define the 'inside' & 'outside' interfaces: 
- R1(config)#interface fastEthernet 0/0
- R1(config-if)#ip nat inside
- R1(config-if)#exit
- R1(config)#interface serial 0/0/0
- R1(config-if)#ip nat outside
- R1(config-if)#exit
(Don't forget to do this, I had to troubleshoot the lab and this was my solution)

Next, we need to configure our NAT pool. In this case, we only have 1 address so there will be the same IP twice in the command when defining the range. IF you had a range of IP addresses you would insert the first and then the last IP in this command:
- R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0

Now we need to define an access list to allow our internal network to use our NAT pool:
- R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255

Lastly, we need to assign that access list to the NAT pool and set it to overload this allows 64,000 ips to use the pool: 
FROM THE LAB ITSELF JUST TO UNDERSTAND THIS BETTER: 
Assign pool and access rule to interface with nat statement - basically saying that access-list 1 (192.168 addresses) can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside". Overload states that the IP can be used by many (up to 64,000) clients.
- R1(config)#ip nat inside source list 1 pool test overload

To ensure that the changes made were applied & PAT is working we can utilize one of the many PCs in our environment. Navigate to web browser and try to get to the web service on the server (20.0.0.2) http://20.0.0.2

To verify PAT, go to R1 and use this
- show ip nat translations command.  
It show how TCP ports are used to track connections in the  NAT Table :
- R1#show ip nat translations

Pro    |Inside global     |Inside local      |Outside local     |Outside global
- icmp |30.0.0.120:1      |192.168.0.7:1     |20.0.0.2:1        |20.0.0.2:1
- icmp |30.0.0.120:2      |192.168.0.7:2     |20.0.0.2:2        |20.0.0.2:2
- icmp |30.0.0.120:3      |192.168.0.7:3     |20.0.0.2:3        |20.0.0.2:3
- icmp |30.0.0.120:4      |192.168.0.7:4     |20.0.0.2:4        |20.0.0.2:4