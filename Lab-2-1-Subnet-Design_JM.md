# Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in: 

Mode User Execution is to begin a session with a router. The prompt that should be seen is Router>. This mode can be used to change terminal settings. Perform basic tests on the router itself and display system information. 

Privileged Execution is accessed by typing in enable after accessing user execution. The prompt that should be seen is 'Router#'. This mode can configure a routers operating parameters. Prevent unauthorized changes to a routers configurations. This mode can/should be protected with a user set password. 

Global Configuration mode can be  accessed after entering the configure terminal mode (Router# needs to be accessed first to get to Global Conf mode). The prompt that should be seen to know that this mode is accessed is, 'Router 
(config)#'.
This mode is used to configure parameters that will apply to the entirety of the router being utilized. This mode can also provide higher privilege escalation such as; Interface Config, Router Config, and Line Config. 

The last mode to be discussed is: Interface Configuration. This can mode can only be accessed from Global Configuration mode. To utilize this mode, the user must type in a specific interface that is active on the router at the time (For Example: interface ethernet 3). The prompt to know you are properly in this mode is as follows:
'Router
(config-if)#'
This mode provides the user ability to config parameters for the routers ethernet and serial interfaces if applicable. 

# Commands to create VLANS on switch:
First the switch's VLAN database must be populated with the appropriate VLAN #'s and names. The commands to create a VLAN on a switch are below: 

# Setting access and trunk ports on switch: 

# Configure interfaces in "ranges": 
To configure an multiple interfaces efficiently/effectively a user can utilize: 
(config)interface range FastEthernet 0/x-y (x-y being the desired ports to be set to VLANs)(let's you configure multiple ports at one time)
Followed by: 
(config-if-range)switchport access vlan x (x being the desired VLAN target) (defines the vlan for all ports in the range)


