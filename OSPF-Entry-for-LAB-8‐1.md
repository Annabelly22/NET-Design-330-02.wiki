# OSPF
![image](https://github.com/user-attachments/assets/351ccc8f-2248-4373-b94a-d5fcb822cf67)

OSPF (Open Shortest Path First) is a routing protocol commonly used in computer networks to determine the best path for data packets to reach their destination. It is an Interior Gateway Protocol (IGP) that is designed to work within a single autonomous system (AS), which is a collection of connected networks under a single administrative control.

Concepts related to OSPF:

1. **Link-State Routing**: OSPF is based on the link-state routing algorithm, which means that routers exchange information about the state of their links with neighboring routers. This information includes details about network topology, link cost, and other relevant metrics.

2. **Areas**: OSPF divides large networks into smaller areas to reduce the amount of routing information that needs to be exchanged. Each area has its own OSPF database and maintains a separate link-state database. This hierarchical structure improves scalability and reduces network traffic.

3. **Hello Protocol**: OSPF routers use the Hello protocol to establish and maintain neighbor relationships. Hello packets are periodically exchanged between neighboring routers to ensure that they are still reachable and operational.

4. **Dijkstra's Shortest Path First Algorithm**: OSPF uses Dijkstra's algorithm to calculate the shortest path to each destination network within an area. The algorithm considers the link costs and builds a shortest path tree, which is used to determine the best path for routing packets.

5. **Metric and Cost**: OSPF uses a metric called cost to determine the best path. The cost is calculated based on the bandwidth of the link. Lower cost links are preferred over higher cost links. By default, the cost is inversely proportional to the bandwidth.

6. **Routing Information Base (RIB)**: OSPF routers maintain a database called the Routing Information Base (RIB) that contains information about all known routes within the OSPF domain. The RIB is used to make forwarding decisions and determine the next-hop router for each destination network.

7. **Authentication**: OSPF supports authentication mechanisms to ensure the security and integrity of routing information exchanged between routers. This helps prevent unauthorized routers from participating in OSPF routing.

OSPF is widely used in enterprise networks and Internet Service Provider (ISP) networks due to its scalability, fast convergence, and support for complex network topologies. It is an important protocol for efficient and reliable routing in large networks.

##  Steps and explanation of configuring OSPFConfigure OSPF Authentication
Configuration required to setup ospf authentication required on R1 through R4<br>
- Enter the OSPF configuration mode on router:
```
Router(config)# router ospf <process-ID>
```

- Specify the authentication method as "message-digest":
```
Router(config-router)# area <area-ID> authentication message-digest
```

- Set the authentication key (the key is stored as an MD5 hash):
```
Router(config-router)# area <area-ID> authentication-key <password>
```

- Enable the MD5 authentication on the interface(s) participating in OSPF:
```
Router(config-router)# interface <interface-type> <interface-number>
Router(config-if)# ip ospf message-digest-key <key-id> md5 <password>
```

- Now, enable OSPF authentication for the interface:
```
Router(config-if)# ip ospf authentication message-digest
```
