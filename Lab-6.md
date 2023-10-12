## LAB 6-1
<br>
1. We set the NAT interfacews with the following commands:<br>
On router 1:<br>
Router>enable<br>
Router#configure terminal<br>
Router(config)#hostname R1<br>
R1(config)#interface fastethernet 0/0<br>
R1(config-if)#ip address 10.0.0.1 255.0.0.0<br>
R1(config-if)#no shutdown<br>
R1(config-if)#exit<br>
R1(config)#interface serial 0/0/0<br>
R1(config-if)#ip address 20.0.0.2 255.0.0.0<br>
R1(config-if)#no shutdown<br>
R1(config-if)#exit<br>

<br><br>
On router 0:<br>
Router>enable<br>
Router#configure terminal<br>
Router(config)#hostname R0<br>
R0(config)#interface fastethernet 0/0<br>
R0(config-if)#ip address 30.0.0.1 255.0.0.0<br>
R0(config-if)#no shutdown<br>
R0(config-if)#exit<br>
R0(config)#interface serial 0/0/0<br>
R0(config-if)#ip address 20.0.0.1 255.0.0.0<br>R0(config-if)#clock rate 64000<br>R0(config-if)#bandwidth 64<br>R0(config-if)#no shutdown<br>R0(config-if)#exit<br>
<br><br>

2. We configure the static NAT with the following commands:
<br>On router 1:<br>
R1(config)#interface fastEthernet 0/0<br>R1(config-if)#ip nat inside<br>R1(config-if)#exit<br>R1(config)#interface serial 0/0/0<br>R1(config-if)#ip nat outside<br>R1(config-if)#exit<br>
Finally, we create the static rule:<br>
R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1<br>

## LAB 6-2

We configure PAT with the following commands:

On router 1:

R1(config)#interface fastEthernet 0/0
R1(config-if)#ip nat inside
R1(config-if)#exit
R1(config)#interface serial 0/0/0
R1(config-if)#ip nat outside
R1(config-if)#exit

R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0

R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255

R1(config)#ip nat inside source list 1 pool test overload

We can track connections in the NAT Table:

R1#show ip nat translations