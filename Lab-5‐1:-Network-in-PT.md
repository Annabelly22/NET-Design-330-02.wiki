### IP Address/Subnet Scheme:

I used the 10.2.0.0/8 IP address scheme, where X represents my workstation number.<br>
Created a subnet table detailing Network Address, Subnet Mask, VLAN ID, Host Ranges, Default Gateway, and DHCP pool ranges for different subnets.<br>

### Network Design in Packet Tracer:<br>
* Designed the network structure with Border/Distribution, Core, and Edge boundaries.
* Used 2960 switches for Edge and Core switches.
* Added two servers to the core for DNS and DHCP.
* Utilized a 3560 Multilayer Switch as the Hospital Router, which also acted as the Border Router.


### 1. Hospital Router Configuration:

* Enabled routing on the Hospital Router.
* Added VLANs to the router and configured IP addresses for VLAN interfaces.
* Configured trunk ports to connect to core switches.
### 2. North-Core Switch Configuration:

* Added VLANs on the North-Core Switch.
* Configured trunk ports to connect the router and edge switch.
### 3. North Wing Edge Switch Configuration:

* Assigned ports to different VLANs (Clinic, Visitor, Office).
* Configured trunk ports to connect to the core switch.
### 4. Data-Center-Core Switch Configuration:

* Since it only used VLAN 1, minimal configuration was required.
* Connected the Data-Center-Core to the router without trunking.
### 5. DHCP Server Configuration:

* Assigned the DHCP server a proper address.
* Created DHCP pools for client VLANs.
* Enabled DHCP service in the Packet Tracer services window.
* Connected the server to the Data-Center-Core switch.
* Implemented the DHCP Helper feature for DHCP to work correctly.
### 6. Client Configuration on North Wing Edge:

* Utilized DHCP for client configuration.
* Ensured clients were connected to the correct VLAN ports.
* Verified network connectivity by having North PC ping South PC.
### 7. DNS Configuration:

* Assigned an appropriate IP address to the DNS server.
* Connected the DNS server to the Data-Center-Core switch.
* Enabled DNS services on the server.
* Created A Records for the two servers: ns.station-number-word.com and dhcp.station-number-word.com.
* Updated the DHCP server to assign the DNS server to clients.
* Verified that clients could resolve server IP addresses.
