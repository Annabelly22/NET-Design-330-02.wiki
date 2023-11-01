##  Steps and explanation of configuring OSPFConfigure OSPF Authentication
Configuration required to setup ospf authentication required on R1 through R4
Enter the OSPF configuration mode on router:
Router(config)# router ospf <process-ID>
Specify the authentication method as "message-digest":
Router(config-router)# area <area-ID> authentication message-digest
Set the authentication key (the key is stored as an MD5 hash):
Router(config-router)# area <area-ID> authentication-key <password>
Enable the MD5 authentication on the interface(s) participating in OSPF:
Router(config-router)# interface <interface-type> <interface-number>
Router(config-if)# ip ospf message-digest-key <key-id> md5 <password>
Now, enable OSPF authentication for the interface:
Router(config-if)# ip ospf authentication message-digest