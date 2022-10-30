## OSPF:
First, configure all of the devices in the network with addresses.

Once addressing is completed OSPF can be configured: 
Create the OSPF instance on all of the routers. 
#(Config) router OSPF 1 (1 being the OSPF instance #)

Now add the connected networks that are routing to the router: 
#(config-router) network {network_address} {wildcard_mask} area 0 (area = what OSPF is advertising on)

With this lab I did the following on the data center router: 
#(config-router) network 10.23.1.0 0.0.0.7 area 0

#(config-router) network 10.23.1.20 0.0.0.3 area 0

#(config-router) network 10.23.1.32 0.0.0.3 area 0

Important to note that typical subnets are not compatible with the config of OSPF, which is why wildcard masks are being used. 

## MD5 OSPF Auth:
Perform these steps on all routers in the environment: 

First, create the authentication mode for the router by running: 
Mayotte-DataCenter-Router3(config)#router ospf 1
Mayotte-DataCenter-Router3(config-router)#area 0 authentication message-digest

Now configure each interface with the MD5 key that is being used on the router: 
config# interface gig0/0
ip ospf message-digest-key 1 md5 {password}
exit
Move to the next interface, and make sure to do this for each one OR IT WONT WORK. 

Example configuration: 
***
Mayotte-DataCenter-Router3>en
***
Mayotte-DataCenter-Router3#conf t
***
Enter configuration commands, one per line. End with CNTL/Z.
***
Mayotte-DataCenter-Router3(config)#router ospf 1
***
Mayotte-DataCenter-Router3(config-router)#area 0 authentication message-digest
***
Mayotte-DataCenter-Router3(config-router)#exit
00:14:10: %OSPF-5-ADJCHG: Process 1, Nbr 10.23.40.1 on GigabitEthernet0/1 from FULL to DOWN, Neighbor Down: Dead timer expired
00:14:10: %OSPF-5-ADJCHG: Process 1, Nbr 10.23.40.1 on GigabitEthernet0/1 from FULL to DOWN, Neighbor Down: Interface down or detached
00:14:10: %OSPF-5-ADJCHG: Process 1, Nbr 10.23.20.1 on GigabitEthernet0/0 from FULL to DOWN, Neighbor Down: Dead timer expired
00:14:10: %OSPF-5-ADJCHG: Process 1, Nbr 10.23.20.1 on GigabitEthernet0/0 from FULL to DOWN, Neighbor Down: Interface down or detached
***
Mayotte-DataCenter-Router3(config)#int gig0/2
***
Mayotte-DataCenter-Router3(config-if)#ip ospf message-digest-key 1 md5 {password}
***
Mayotte-DataCenter-Router3(config-if)#
00:15:10: %OSPF-5-ADJCHG: Process 1, Nbr 10.23.1.1 on GigabitEthernet0/2 from LOADING to FULL, Loading Done
exit
***
Mayotte-DataCenter-Router3(config)#int gig0/0
***
Mayotte-DataCenter-Router3(config-if)#ip ospf message-digest-key 1 md5 {password}
***
Mayotte-DataCenter-Router3(config-if)#exit
***
Mayotte-DataCenter-Router3(config)#int gig0/1
***
Mayotte-DataCenter-Router3(config-if)#ip ospf message-digest-key 1 md5 {password}
***
Mayotte-DataCenter-Router3(config-if)#exit
***
Mayotte-DataCenter-Router3(config)#
