1. We create pools by picking our server and enabling DHCP service then we use the GUI to add pools.
2. We work with server pool by making sure we don't touch the default pool, it cannot be removed, we can just add pools.
3. We assign the ip helper-address with the following commands:
- config t
- interface vlan X
- ip helper-address 'IP OF DHCP SERVER'

4. In this lab I didn't have any major issues.
