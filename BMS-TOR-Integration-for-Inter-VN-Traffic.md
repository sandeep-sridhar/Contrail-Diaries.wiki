OpenContrail supports seamless integration with bare-metal servers that sit outside the Contrail Cloud. This is supported through the Open vSwitch Database Management Protocol (in short ovsdb). The Juniper Networks Junos OS implementation of the Open vSwitch Database management protocol provides a means through which Juniper Switches (QFX in this case) that support OVSDB can communicate communicate with Contrail Controller. 

Through ovsdb management QFX exchanges control and statistical information with the SDN controllers, thereby enabling virtual machine (VM) traffic from the entities in a virtualized network to be forwarded to entities in a physical network and vice versa.

Basically, we support two modes here:

1. Inter VN : This involves communication between a bare-metal server in virtual-network red and a virtual-machine in virtual-network green. 
2. Intra VN : This involves communication between a bare-metal server in virtual-network red and a virtual-machine in virtual-network red. 

This article talks about Inter VN deployment and topology. 