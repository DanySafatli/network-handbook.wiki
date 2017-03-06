`# show mac address-table`  
* List the MAC addresse(s) associated to switch  
`# show mac address-table dynamic`  
List the dynamic MAC addresse(s) associated to switch. These include all that have the Dynamic type variable  
`# show interface VLAN 10`  
* List the VLAN associated to switch  
`# show interface f0/12`  
* View state and status of interface  
* Top line will provide state "up (connected or not)" Two checks, first if cable is connected properly, then if cable possibility of sending traffic
* Speed and duplex type 
* Many other details 
`# show spanning-tree`  
* List all ports that are currently active on the switch and the spanning tree status  
`# show run interface g0/2`  
* Displays the running configuration of the port  
`switch(config)# interface range fa0/1-15`  
`switch(config)# shutdown`  
* Indicates range of 1-15 ports then shuts the range of ports down  
`switch(config)# ip dhcp snooping`  
`switch(config)# show run dhcp`  
`switch(config)# copy run start`  
* DHCP snooping Cisco commands  
`switch(config)# ip arp inspection vlan 1`  
`switch(config)# interface gigabitethernet 0/1`  
`switch(config-if)# ip arp inspection trust`  
* ARP inspection Cisco commands  
