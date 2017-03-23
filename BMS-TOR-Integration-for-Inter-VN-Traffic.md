OpenContrail supports seamless integration with bare-metal servers that sit outside the Contrail Cloud. This is supported through the Open vSwitch Database Management Protocol (in short ovsdb). The Juniper Networks Junos OS implementation of the Open vSwitch Database management protocol provides a means through which Juniper Switches (QFX in this case) that support OVSDB can communicate communicate with Contrail Controller. 

Through ovsdb management QFX exchanges control and statistical information with the SDN controllers, thereby enabling virtual machine (VM) traffic from the entities in a virtualized network to be forwarded to entities in a physical network and vice versa.

Basically, we support two modes here:

1. **Inter VN** : This involves communication between a bare-metal server in virtual-network red and a virtual-machine in virtual-network green. 
2. **Intra VN** : This involves communication between a bare-metal server in virtual-network red and a virtual-machine in virtual-network red. 

This article talks about Inter VN deployment. The topology used in this demo has the following:

##Contrail Cluster along with GWR

| Contrail Role  | Mgmt IP | C/D IP |
| ------------- | ------------- | ------------- |
| cfgm/control  | 10.204.74.60/24  | 10.219.31.153/26  |
| cfgm/control  | 10.204.74.64/24  | 10.219.31.154/26  |
| cfgm/control  | 10.204.74.65/24  | 10.219.31.155/26  |
| tsn  | 10.204.74.61/24  | 10.219.31.156/26  |
| tsn  | 10.204.74.66/24  | 10.219.31.157/26  |
| compute  | 10.204.74.77/24  | 10.219.31.158/26  |
| tsn  | 10.204.74.100/24  | 10.219.31.159/26  |
| MX80  | 10.204.74.6/24  | 10.219.31.160/26  |

## TOR Switch 

| Contrail Role  | Mgmt IP | C/D IP |
| ------------- | ------------- | ------------- |
| cfgm/control  | 10.204.74.60/24  | 10.219.31.153/26  |
| cfgm/control  | 10.204.74.64/24  | 10.219.31.154/26  |

## Bare Metal Servers

| Hostname  | Mgmt IP | C/D IP |
| ------------- | ------------- | ------------- |
| QFX5100-229  | 10.204.74.229/24  | 10.219.31.17/26  |
| QFX5100-230  | 10.204.74.230/24  | 10.219.31.18/26  |

 