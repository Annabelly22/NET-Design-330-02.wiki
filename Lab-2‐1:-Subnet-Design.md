Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in
Commands to create VLANS on switch
Setting access and trunk ports on switch
Configure interfaces in "ranges"

## Accessing Privileged EXEC Mode (Enable Mode):<br>
**Enter privileged exec mode:** 
enable<br>
You will know you are in enable mode when the prompt changes from ">" to "#" (e.g., Switch> to Switch#).<br>
**Accessing Global Configuration Mode:**<br>


**Enter global configuration mode:**<br>
configure terminal or config t
You will know you are in global configuration mode when the prompt changes to (config)#.<br>
**Creating VLANs:**


## To create a VLAN, you can use the following command in global configuration mode:
vlan <vlan_id>
name <vlan_name>
For example:
vlan 10
name Sales

## Setting Access and Trunk Ports:
## To set an access port:<br>
interface <interface_type> <interface_number><br>
switchport mode access<br>
switchport access vlan <vlan_id><br>
**To set a trunk port:**<br>
interface <interface_type> <interface_number><br>
switchport mode trunk<br>
Replace <interface_type> with the appropriate interface type (e.g., GigabitEthernet, FastEthernet, etc.), <interface_number> with the interface number (e.g., 0/1), and <vlan_id> with the VLAN ID.<br>
**Configuring Interfaces in Ranges:**<br>


**To configure a range of interfaces simultaneously, use the following syntax:**<br>
interface range <interface_type> <range><br>
For example, to configure multiple GigabitEthernet interfaces in the range from 1 to 10:<br>
interface range GigabitEthernet1/0/1 - 10<br>
After entering this command, you will be in interface configuration mode for all specified interfaces. You can then configure settings specific to those interfaces.


