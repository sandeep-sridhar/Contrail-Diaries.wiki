OpenContrail supports seamless integration with bare-metal servers that sit outside the Contrail Cloud. This is supported through the Open vSwitch Database Management Protocol (in short ovsdb). The Juniper Networks Junos OS implementation of the Open vSwitch Database management protocol provides a means through which Juniper Switches (QFX in this case) that support OVSDB can communicate communicate with Contrail Controller. 

Through ovsdb management QFX exchanges control and statistical information with the SDN controllers, thereby enabling virtual machine (VM) traffic from the entities in a virtualized network to be forwarded to entities in a physical network and vice versa.

Basically, we support two modes here:

1. **Inter VN** : This involves communication between a bare-metal server in virtual-network red and a virtual-machine in virtual-network green. 
2. **Intra VN** : This involves communication between a bare-metal server in virtual-network red and a virtual-machine in virtual-network red. 

This article talks about Inter VN deployment. The topology used in this demo has the following:

## Contrail Cluster along with GWR

| Contrail Role | Hostanme | Mgmt IP | C/D IP |
| ------------- | ------------- | ------------- | ------------- |
| cfgm/control  | contrail60 | 10.204.74.60/24  | 10.219.31.153/26  |
| cfgm/control  | contrail64 | 10.204.74.64/24  | 10.219.31.154/26  |
| cfgm/control  | contrail65 | 10.204.74.65/24  | 10.219.31.155/26  |
| tsn  | contrail61 | 10.204.74.61/24  | 10.219.31.156/26  |
| tsn  | contrail66 | 10.204.74.66/24  | 10.219.31.157/26  |
| compute  | contrail77 | 10.204.74.77/24  | 10.219.31.158/26  |
| tsn  | contrail100 | 10.204.74.100/24  | 10.219.31.159/26  |
| MX80  | custmx | 10.204.74.6/24  | 10.219.31.160/26  |

## TOR Switch 

| Hostname  | Mgmt IP | C/D IP |
| ------------- | ------------- | ------------- |
| QFX5100-229  | 10.204.74.229/24  | 10.219.31.17/26  |
| QFX5100-230  | 10.204.74.230/24  | 10.219.31.18/26  |


## Bare Metal Servers

| Hostname  | eth0 | eth1 |
| ------------- | ------------- | ------------- |
| contrail-uxv  | 10.219.31.15/26  | 70.70.70.5/24  |
| contrail-X5A  | 10.219.31.16/26  | 60.60.60.5/24  |

 ## Loopback acting as VTEP

|Hostname  | lo0 | 
| ------------- | ------------- | 
| QFX5100-229  | 1.1.1.229  | 
| QFX5100-230  | 1.1.1.230  | 
| custmx | 1.1.1.6 |

