### Setting NAT interfaces
First Configure the router interfaces: 

Router1 (R1): 
- Router>enable
- Router#configure terminal
- Router(config)#hostname R1
- R1(config)#interface fastethernet 0/0
- R1(config-if)#ip address 10.0.0.1 255.0.0.0
- R1(config-if)#no shutdown
- R1(config-if)#exit
- R1(config)#interface serial 0/0/0
- R1(config-if)#ip address 20.0.0.2 255.0.0.0
- R1(config-if)#no shutdown
- R1(config-if)#exit

Router0 (R0): 
- Router>enable
- Router#configure terminal
- Router(config)#hostname R0
- R0(config)#interface fastethernet 0/0
- R0(config-if)#ip address 30.0.0.1 255.0.0.0
- R0(config-if)#no shutdown
- R0(config-if)#exit
- R0(config)#interface serial 0/0/0
- R0(config-if)#ip address 20.0.0.1 255.0.0.0
- R0(config-if)#clock rate 64000
- R0(config-if)#bandwidth 64
- R0(config-if)#no shutdown
- R0(config-if)#exit

Next, configure routing:

Router1 (R1): 

- R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1

Router0 (R0): 

- R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2

From the PCs, test connectivity by pinging the router address of 20.0.0.1 and 30.0.0.1

As you have seen in the configuration, there is no direct route to 10.0.0.2 from the 30.0.0.0/8 network. So the PCs cannot reach it - test with ping and it should fail.

### Configure Static NAT on Router1

1. Define "Inside" and "Outside" on your NAT interfaces:
- R1(config)#interface fastEthernet 0/0
- R1(config-if)#ip nat inside
- R1(config-if)#exit
- R1(config)#interface serial 0/0/0
- R1(config-if)#ip nat outside
- R1(config-if)#exit

2. Create the Static Rule:
- R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1

To ensure these changes took effect, ping the web server utilizing the NAT address (50.0.0.1)

Navigate to one of the three PCs and open up the web page of 50.0.0.1
