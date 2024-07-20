# OSPF Configuration:
* Configured OSPF routing protocol on the network devices, which included routers and switches.
* Defined OSPF areas and assigned interfaces to the appropriate OSPF areas.
* Advertised network subnets into OSPF, ensuring proper subnet mask configuration.
* Fine-tuned OSPF parameters, such as the router ID, network types, and authentication if needed.

## BGP Configuration
* Set up BGP peering between routers in the network. This involved defining neighbor relationships using the neighbor IP addresses.
* Advertised BGP routes and configured route maps or prefix lists to control route advertisements.
* Established BGP policies, such as AS-path manipulation, route filtering, and prefix aggregation.

## Redistribution
* Implemented redistribution between OSPF and BGP. This involved sharing routing information between the two protocols.
* Carefully designed and applied route redistribution filters to control which routes are redistributed and to prevent routing loops.
* Addressed potential issues like route summarization and metric adjustments during the redistribution process.

## IP Configuration
* Ensured that IP addressing was correctly configured on all network interfaces.
* Checked for IP address overlaps and made necessary adjustments to avoid conflicts.
* Verified that the IP routing table was correctly populated with OSPF and BGP routes, ensuring that traffic could flow between different parts of the network.

## Verification and Testing
* Conducted extensive testing to confirm the proper functioning of OSPF and BGP routing.
* Used troubleshooting tools like ping and traceroute to verify connectivity and path selection.
* Reviewed routing tables, BGP neighbor status, and OSPF database information to identify any issues and resolve them as needed.

## Documentation
* Created documentation detailing the OSPF and BGP configurations, including the redistribution setup.
* Documented any issues encountered and the solutions implemented during the lab.

I focused on the setup and configuration of OSPF and BGP routing protocols to make sure they worked together effectively through redistribution. This enabled IP routing within the network, and I documented the entire process for future reference and troubleshooting.
