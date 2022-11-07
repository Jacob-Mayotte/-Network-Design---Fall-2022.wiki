### Journal Entry for lab 9-2 BGP 

 I utilized Lab 9-1 as my starting file to complete the BGP configurations. Once 9-1 is complete BGP is able to be configured. 

For the lab, I started with BTV's router. I added the following configurations:
- default route 0.0.0.0 0.0.0.0 to 192.168.2.1 (ISP Router) 
- Use "default-information originate" in the OSPF config to send the default route to other routers in the area
- router bgp 3033 (AS for BTV is 3033)
- neighbor 192.168.2.1 remote-as 1010 (1010 is the peer's AS.)
- Use "redistribute OSPF 1" in BGP config (to advertise all of the Foster 202 Co routes)


I then moved to the Vermont router and did the following: 
- router bgp 1010 (1010 is the AS)
- neighbor 192.168.2.2 remote-as 3033
- neighbor 192.168.1.2 remote-as 2054 (the 2054 is Pacific's AS, and the ip is its ip)
- network 192.168.1.0 mask 255.255.255.252
 
I repeated the previous commands on the remaining routers but made sure to change the addresses. 
- Pacific has neighbors 1.1, 3.2, and 4.2. They advertise 3.0 and 4.0 (because their ips for those ports are 3.1 and 4.1 - they are the gateway).
- Partner (AS 34908) has neighbor 3.1. They advertise 10.15.6.0.
- Customer (AS 1532) has neighbor 4.1. They advertise 10.200.24.0.

Useful Commands: 
- sh ip route (Commonly used but sometimes I completely blank on this cmd, shows active configurations on the machine)
- sh ip bgp summary ( summary of the bgp neighbors )
- sh ip bgp neighbors (see the neighbors) 
- (config)# no router bgp {instance #} (Delete the bgp instance to start over on the configuration.)
