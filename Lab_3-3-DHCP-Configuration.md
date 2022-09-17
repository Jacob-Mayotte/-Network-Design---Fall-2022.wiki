First we must integrate a server into the network. The server can be found under: End Devices - Third over in the panel named; 'Server.' Once placed into the network you must assign network addresses to the server. Then 
navigate to the, 'services,' tab and select, 'DHCP.' Activate the DHCP service. 

## How to create pools:
TO create pools in DHCP, open the DHCP server and select the DHCP services itself. You will be greeted by the default pool (Which cannot be utilized so edit the settings to be applicable to your network). To create other pools you can populate the different fields that serverPool is using but configure it to a subnet that is being used on your network. When you are finished typing in the accurate information for a pool, make to rename the pool to something not generic and click: 'ADD' not save. This will add the Pool to the existing pools. 

## Working with serverPool: 
Create a pool for different VLANS. The default gateway would be the router address for the specific VLAN at hand. Leave DNS at the default address unless otherwise specified. Set the starting IP and ending IP to something applicable for the subnet. In this case I typically did the last octet as '20.' Ensure that the max users are accurate and that the subnet mask is correlated to the CIDR notation of the network address for the specific VLAN. 
Leave other things as default unless instructed to change. 

## Assigning ip helper addresses: 
To get DHCP broadcast from user VLANs to the DHCP server: 
On the router that is controlling/home to the VLAN database navigate to CLI. With the prompt; 'config t' type in the interface vlan x (x being the specific VLAN desired to be edited). 
Use the command: "ip helper-address" followed by the DHCP server's address. 
Repeat this until each vlan is configured to the DHCP server. 