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

 ## Static Routes

### On BMS
Note: eth1 of each BMS is connected to the ovsdb interface of QFX and getting an IP address (through DHCP) from TSN. 

    root@contrail-uxv:~#route add -net 60.60.60.0 netmask 255.255.255.0 gw 70.70.70.1
    root@contrail-X5A:~# route add -net 70.70.70.0 netmask 255.255.255.0 gw 60.60.60.1

### On QFXs

    set routing-options static route 0.0.0.0/0 next-hop 10.204.74.254
    set routing-options static route 10.219.31.128/26 next-hop 10.219.31.1
    set routing-options static route 1.1.1.6/32 next-hop 10.219.31.1

### On all Contrail TSN

Note: For QFX VTEPs to reach TSN C/D

    route add -net 10.219.31.0/26 gw 10.219.31.129
    route add -net 1.1.1.0/24 gw 10.219.31.129

### On all Contrail Controllers/Compute

Note: For BGP 

    route add -net 1.1.1.6 netmask 255.255.255.255 gw 10.219.31.160
    route add -net 10.219.31.0/26 gw 10.219.31.129

### On Core Router

Note: Done for this entire topology to work

    set routing-options static route 1.1.1.229/32 next-hop 10.219.31.17
    set routing-options static route 1.1.1.230/32 next-hop 10.219.31.18
    set routing-options static route 1.1.1.6/32 next-hop 10.219.31.160

## Contrail Configuration 

1. Two Virtual Networks are created (60.60.60.0/24 and 70.70.70.0/24) and the same are extended to the GWR through contrail-device-manager.
2. An overlay policy is also created to allow traffic between the above two virtual networks.
3. The configuration pushed by Contrail is as follows:

```
set version 14.2R7.5
set groups __contrail__ interfaces irb gratuitous-arp-reply
set groups __contrail__ interfaces irb unit 4 family inet address 60.60.60.3/24 virtual-gateway-address 60.60.60.1
set groups __contrail__ interfaces irb unit 5 family inet address 70.70.70.3/24 virtual-gateway-address 70.70.70.1
set groups __contrail__ interfaces lo0 unit 0 family inet address 1.1.1.6/32 primary
set groups __contrail__ interfaces lo0 unit 0 family inet address 1.1.1.6/32 preferred
set groups __contrail__ forwarding-options family inet filter input redirect_to_public_vrf_filter_inet4
set groups __contrail__ routing-options static route 60.60.60.0/24 discard
set groups __contrail__ routing-options static route 70.70.70.0/24 discard
set groups __contrail__ routing-options router-id 1.1.1.6
set groups __contrail__ routing-options route-distinguisher-id 1.1.1.6
set groups __contrail__ routing-options autonomous-system 64512
set groups __contrail__ routing-options dynamic-tunnels __contrail__ source-address 1.1.1.6
set groups __contrail__ routing-options dynamic-tunnels __contrail__ gre
set groups __contrail__ routing-options dynamic-tunnels __contrail__ destination-networks 1.1.1.6/32
set groups __contrail__ routing-options dynamic-tunnels __contrail__ destination-networks 10.219.31.153/32
set groups __contrail__ routing-options dynamic-tunnels __contrail__ destination-networks 10.219.31.154/32
set groups __contrail__ routing-options dynamic-tunnels __contrail__ destination-networks 10.219.31.155/32
set groups __contrail__ routing-options dynamic-tunnels __contrail__ destination-networks 10.219.31.156/32
set groups __contrail__ routing-options dynamic-tunnels __contrail__ destination-networks 10.219.31.157/32
set groups __contrail__ routing-options dynamic-tunnels __contrail__ destination-networks 10.219.31.158/32
set groups __contrail__ routing-options dynamic-tunnels __contrail__ destination-networks 10.219.31.159/32
set groups __contrail__ protocols bgp group __contrail__ type internal
set groups __contrail__ protocols bgp group __contrail__ local-address 1.1.1.6
set groups __contrail__ protocols bgp group __contrail__ hold-time 90
set groups __contrail__ protocols bgp group __contrail__ family inet-vpn unicast
set groups __contrail__ protocols bgp group __contrail__ family inet6-vpn unicast
set groups __contrail__ protocols bgp group __contrail__ family evpn signaling
set groups __contrail__ protocols bgp group __contrail__ family route-target
set groups __contrail__ protocols bgp group __contrail__ neighbor 10.219.31.153 peer-as 64512
set groups __contrail__ protocols bgp group __contrail__ neighbor 10.219.31.154 peer-as 64512
set groups __contrail__ protocols bgp group __contrail__ neighbor 10.219.31.155 peer-as 64512
set groups __contrail__ protocols bgp group __contrail_external__ type external
set groups __contrail__ protocols bgp group __contrail_external__ multihop
set groups __contrail__ protocols bgp group __contrail_external__ local-address 1.1.1.6
set groups __contrail__ protocols bgp group __contrail_external__ hold-time 90
set groups __contrail__ protocols bgp group __contrail_external__ family inet-vpn unicast
set groups __contrail__ protocols bgp group __contrail_external__ family inet6-vpn unicast
set groups __contrail__ protocols bgp group __contrail_external__ family evpn signaling
set groups __contrail__ protocols bgp group __contrail_external__ family route-target
set groups __contrail__ policy-options policy-statement _contrail_l2_4_SixtyNetwork-export term t1 then community add target_64512_8000001
set groups __contrail__ policy-options policy-statement _contrail_l2_4_SixtyNetwork-export term t1 then community add target_64512_19006
set groups __contrail__ policy-options policy-statement _contrail_l2_4_SixtyNetwork-export term t1 then accept
set groups __contrail__ policy-options policy-statement _contrail_l2_4_SixtyNetwork-import term t1 from community target_64512_8000002
set groups __contrail__ policy-options policy-statement _contrail_l2_4_SixtyNetwork-import term t1 from community target_64512_8000001
set groups __contrail__ policy-options policy-statement _contrail_l2_4_SixtyNetwork-import term t1 from community target_64512_19007
set groups __contrail__ policy-options policy-statement _contrail_l2_4_SixtyNetwork-import term t1 from community target_64512_19006
set groups __contrail__ policy-options policy-statement _contrail_l2_4_SixtyNetwork-import term t1 then accept
set groups __contrail__ policy-options policy-statement _contrail_l2_4_SixtyNetwork-import then reject
set groups __contrail__ policy-options policy-statement _contrail_l3_4_SixtyNetwork-export term t1 then community add target_64512_8000001
set groups __contrail__ policy-options policy-statement _contrail_l3_4_SixtyNetwork-export term t1 then community add target_64512_19006
set groups __contrail__ policy-options policy-statement _contrail_l3_4_SixtyNetwork-export term t1 then accept
set groups __contrail__ policy-options policy-statement _contrail_l3_4_SixtyNetwork-import term t1 from community target_64512_8000002
set groups __contrail__ policy-options policy-statement _contrail_l3_4_SixtyNetwork-import term t1 from community target_64512_8000001
set groups __contrail__ policy-options policy-statement _contrail_l3_4_SixtyNetwork-import term t1 from community target_64512_19007
set groups __contrail__ policy-options policy-statement _contrail_l3_4_SixtyNetwork-import term t1 from community target_64512_19006
set groups __contrail__ policy-options policy-statement _contrail_l3_4_SixtyNetwork-import term t1 then accept
set groups __contrail__ policy-options policy-statement _contrail_l3_4_SixtyNetwork-import then reject
set groups __contrail__ policy-options policy-statement _contrail_l2_5_SeventyNetwork-export term t1 then community add target_64512_19007
set groups __contrail__ policy-options policy-statement _contrail_l2_5_SeventyNetwork-export term t1 then community add target_64512_8000002
set groups __contrail__ policy-options policy-statement _contrail_l2_5_SeventyNetwork-export term t1 then accept
set groups __contrail__ policy-options policy-statement _contrail_l2_5_SeventyNetwork-import term t1 from community target_64512_19006
set groups __contrail__ policy-options policy-statement _contrail_l2_5_SeventyNetwork-import term t1 from community target_64512_8000001
set groups __contrail__ policy-options policy-statement _contrail_l2_5_SeventyNetwork-import term t1 from community target_64512_19007
set groups __contrail__ policy-options policy-statement _contrail_l2_5_SeventyNetwork-import term t1 from community target_64512_8000002
set groups __contrail__ policy-options policy-statement _contrail_l2_5_SeventyNetwork-import term t1 then accept
set groups __contrail__ policy-options policy-statement _contrail_l2_5_SeventyNetwork-import then reject
set groups __contrail__ policy-options policy-statement _contrail_l3_5_SeventyNetwork-export term t1 then community add target_64512_19007
set groups __contrail__ policy-options policy-statement _contrail_l3_5_SeventyNetwork-export term t1 then community add target_64512_8000002
set groups __contrail__ policy-options policy-statement _contrail_l3_5_SeventyNetwork-export term t1 then accept
set groups __contrail__ policy-options policy-statement _contrail_l3_5_SeventyNetwork-import term t1 from community target_64512_19006
set groups __contrail__ policy-options policy-statement _contrail_l3_5_SeventyNetwork-import term t1 from community target_64512_8000001
set groups __contrail__ policy-options policy-statement _contrail_l3_5_SeventyNetwork-import term t1 from community target_64512_19007
set groups __contrail__ policy-options policy-statement _contrail_l3_5_SeventyNetwork-import term t1 from community target_64512_8000002
set groups __contrail__ policy-options policy-statement _contrail_l3_5_SeventyNetwork-import term t1 then accept
set groups __contrail__ policy-options policy-statement _contrail_l3_5_SeventyNetwork-import then reject
set groups __contrail__ policy-options community target_64512_19007 members target:64512:19007
set groups __contrail__ policy-options community target_64512_19006 members target:64512:19006
set groups __contrail__ policy-options community target_64512_8000001 members target:64512:8000001
set groups __contrail__ policy-options community target_64512_8000002 members target:64512:8000002
set groups __contrail__ firewall family inet filter redirect_to_public_vrf_filter_inet4 term term-_contrail_l3_5_SeventyNetwork from destination-address 70.70.70.0/24
set groups __contrail__ firewall family inet filter redirect_to_public_vrf_filter_inet4 term term-_contrail_l3_5_SeventyNetwork then routing-instance _contrail_l3_5_SeventyNetwork
set groups __contrail__ firewall family inet filter redirect_to_public_vrf_filter_inet4 term term-_contrail_l3_4_SixtyNetwork from destination-address 60.60.60.0/24
set groups __contrail__ firewall family inet filter redirect_to_public_vrf_filter_inet4 term term-_contrail_l3_4_SixtyNetwork then routing-instance _contrail_l3_4_SixtyNetwork
set groups __contrail__ firewall family inet filter redirect_to_public_vrf_filter_inet4 term default-term then accept
set groups __contrail__ routing-instances _contrail_l2_4_SixtyNetwork vtep-source-interface lo0.0
set groups __contrail__ routing-instances _contrail_l2_4_SixtyNetwork instance-type virtual-switch
set groups __contrail__ routing-instances _contrail_l2_4_SixtyNetwork vrf-import _contrail_l2_4_SixtyNetwork-import
set groups __contrail__ routing-instances _contrail_l2_4_SixtyNetwork vrf-export _contrail_l2_4_SixtyNetwork-export
set groups __contrail__ routing-instances _contrail_l2_4_SixtyNetwork protocols evpn encapsulation vxlan
set groups __contrail__ routing-instances _contrail_l2_4_SixtyNetwork protocols evpn extended-vni-list all
set groups __contrail__ routing-instances _contrail_l2_4_SixtyNetwork bridge-domains bd-4 vlan-id none
set groups __contrail__ routing-instances _contrail_l2_4_SixtyNetwork bridge-domains bd-4 routing-interface irb.4
set groups __contrail__ routing-instances _contrail_l2_4_SixtyNetwork bridge-domains bd-4 vxlan vni 4
set groups __contrail__ routing-instances _contrail_l3_4_SixtyNetwork instance-type vrf
set groups __contrail__ routing-instances _contrail_l3_4_SixtyNetwork interface irb.4
set groups __contrail__ routing-instances _contrail_l3_4_SixtyNetwork vrf-import _contrail_l3_4_SixtyNetwork-import
set groups __contrail__ routing-instances _contrail_l3_4_SixtyNetwork vrf-export _contrail_l3_4_SixtyNetwork-export
set groups __contrail__ routing-instances _contrail_l3_4_SixtyNetwork vrf-table-label
set groups __contrail__ routing-instances _contrail_l3_4_SixtyNetwork routing-options static route 0.0.0.0/0 next-table inet.0
set groups __contrail__ routing-instances _contrail_l3_4_SixtyNetwork routing-options static route 60.60.60.0/24 discard
set groups __contrail__ routing-instances _contrail_l3_4_SixtyNetwork routing-options auto-export family inet unicast
set groups __contrail__ routing-instances _contrail_l2_5_SeventyNetwork vtep-source-interface lo0.0
set groups __contrail__ routing-instances _contrail_l2_5_SeventyNetwork instance-type virtual-switch
set groups __contrail__ routing-instances _contrail_l2_5_SeventyNetwork vrf-import _contrail_l2_5_SeventyNetwork-import
set groups __contrail__ routing-instances _contrail_l2_5_SeventyNetwork vrf-export _contrail_l2_5_SeventyNetwork-export
set groups __contrail__ routing-instances _contrail_l2_5_SeventyNetwork protocols evpn encapsulation vxlan
set groups __contrail__ routing-instances _contrail_l2_5_SeventyNetwork protocols evpn extended-vni-list all
set groups __contrail__ routing-instances _contrail_l2_5_SeventyNetwork bridge-domains bd-5 vlan-id none
set groups __contrail__ routing-instances _contrail_l2_5_SeventyNetwork bridge-domains bd-5 routing-interface irb.5
set groups __contrail__ routing-instances _contrail_l2_5_SeventyNetwork bridge-domains bd-5 vxlan vni 5
set groups __contrail__ routing-instances _contrail_l3_5_SeventyNetwork instance-type vrf
set groups __contrail__ routing-instances _contrail_l3_5_SeventyNetwork interface irb.5
set groups __contrail__ routing-instances _contrail_l3_5_SeventyNetwork vrf-import _contrail_l3_5_SeventyNetwork-import
set groups __contrail__ routing-instances _contrail_l3_5_SeventyNetwork vrf-export _contrail_l3_5_SeventyNetwork-export
set groups __contrail__ routing-instances _contrail_l3_5_SeventyNetwork vrf-table-label
set groups __contrail__ routing-instances _contrail_l3_5_SeventyNetwork routing-options static route 0.0.0.0/0 next-table inet.0
set groups __contrail__ routing-instances _contrail_l3_5_SeventyNetwork routing-options static route 70.70.70.0/24 discard
set groups __contrail__ routing-instances _contrail_l3_5_SeventyNetwork routing-options auto-export family inet unicast
set apply-groups __contrail__
set system host-name custmx
set system root-authentication encrypted-password "$1$xtwhnqV9$0jOGRwZIcL//kIBN0DlHT."
set system login user lab uid 2005
set system login user lab class super-user
set system login user lab authentication encrypted-password "$1$c27w1IOW$wlUPSN5HSX5jRALGmLk7V/"
set system services ssh protocol-version v2
set system services ssh max-sessions-per-connection 32
set system services netconf ssh
set system services netconf traceoptions file nc
set system services netconf traceoptions flag all
set system ntp server 131.107.13.100
set chassis fpc 0 pic 0 tunnel-services
set chassis fpc 0 pic 0 inline-services bandwidth 1g
set chassis fpc 1 pic 0 tunnel-services
set chassis fpc 1 pic 1 tunnel-services
set interfaces ge-1/0/0 unit 0 family inet address 10.219.31.160/26
set interfaces ge-1/0/1 description "connected to contrail compute"
set interfaces ge-1/0/2 unit 0 family inet
set interfaces ge-1/0/3 unit 0 family bridge interface-mode access
set interfaces ge-1/0/3 unit 0 family bridge vlan-id 100
set interfaces ge-1/0/6 disable
set interfaces ge-1/0/9 unit 0 family inet address 10.204.74.6/24
set interfaces ge-1/1/9 unit 0 family inet address 10.209.107.90/23
set interfaces lo0 unit 0 family inet address 1.1.1.6/32
deactivate interfaces lo0
set interfaces tap unit 0
set snmp community public authorization read-write
set snmp trap-group wandl targets 10.219.61.96
set snmp trap-group wandl targets 10.204.74.171
set forwarding-options port-mirroring input rate 1000
set forwarding-options port-mirroring input run-length 1
set forwarding-options port-mirroring family inet output interface ge-1/0/8.0 next-hop 10.0.0.2
set forwarding-options port-mirroring family inet output no-filter-check
set routing-options static route 0.0.0.0/0 next-hop 10.204.74.254
set routing-options route-distinguisher-id 10.204.74.6
set routing-options autonomous-system 64512
set routing-options dynamic-tunnels traceoptions file dynTunn.log
set routing-options dynamic-tunnels traceoptions flag all
set protocols lldp interface ge-1/0/1
set routing-instances contrail-controller instance-type vrf
set routing-instances contrail-controller interface ge-1/1/9.0
set routing-instances contrail-controller vrf-target target:64512:19110
set routing-instances contrail-controller vrf-table-label
set routing-instances contrail-controller routing-options static route 0.0.0.0/0 next-hop 10.209.107.254
deactivate routing-instances contrail-controller
```

## Traffic Flow

BMS with IP 70.70.70.5 sends ICMP packets to BMS with IP 60.60.60.5. This is the ICMP echo req captured on BMS interface.

```
07:06:48.912607 00:1a:a0:0a:b4:87 > 00:00:5e:00:01:01, ethertype IPv4 (0x0800), length 98: 70.70.70.5 > 60.60.60.5: ICMP echo request, id 6623, seq 1, length 64
```

Notice the dst mac is VRRP MAC which reaches the connected QFX's ovsdb interface. In this case, it would be ge-0/0/46 of QFX5100-229. On QFX5100-229, this is how the ovsdb table looks like:

```
root@QFX5100-229> show ovsdb mac 
Logical Switch Name: Contrail-17a744c3-bb56-4b6b-8461-e40d434ecbd5
  Mac                    IP                 Encapsulation      Vtep    
  Address                Address                               Address        
  ff:ff:ff:ff:ff:ff      0.0.0.0            Vxlan over Ipv4    1.1.1.229      
  00:1a:a0:0a:b4:87      0.0.0.0            Vxlan over Ipv4    1.1.1.229      
  00:00:5e:00:01:01      0.0.0.0            Vxlan over Ipv4    1.1.1.6        
  02:96:be:87:95:77      0.0.0.0            Vxlan over Ipv4    10.219.31.159  
  64:87:88:5a:ea:e8      0.0.0.0            Vxlan over Ipv4    1.1.1.6        
  ff:ff:ff:ff:ff:ff      0.0.0.0            Vxlan over Ipv4    10.219.31.156  
```
As you can notice above, for the VRRP MAC, we have a mac route pointing to vtep 1.1.1.6 which is the loopback of GWR. On the GWR, the packet is forwarded through the IRB. 

```
root@custmx> show route 60.60.60.5 

inet.0: 10 destinations, 10 routes (10 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

60.60.60.0/24      *[Static/5] 23:51:32
                      Discard

_contrail_l3_4_SixtyNetwork.inet.0: 7 destinations, 11 routes (7 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

60.60.60.0/24      *[Direct/0] 23:51:32
                    > via irb.4
                    [Static/5] 23:51:32
                      Discard

_contrail_l3_5_SeventyNetwork.inet.0: 7 destinations, 11 routes (7 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

60.60.60.0/24      *[Direct/0] 23:51:32
                    > via irb.4
```

Please see the IRB MAC below:

```
root@custmx> show interfaces irb detail | match Hardware 
  Current address: 64:87:88:5a:ea:e8, Hardware address: 64:87:88:5a:ea:e8
```

Here is the packet captured on BMS2 with the IP address 60.60.60.5. It shows the ICMP echo request from BMS1 is coming through the IRB interface.

```
14:07:01.770864 64:87:88:5a:ea:e8 > 00:1a:a0:0e:30:26, ethertype IPv4 (0x0800), length 98: 70.70.70.5 > 60.60.60.5: ICMP echo request, id 6625, seq 19, length 64
```

Also, the packet below captured on BMS2 shows the ICMP echo reply going out back with dst mac as VRRP MAC.

```
14:07:01.770894 00:1a:a0:0e:30:26 > 00:00:5e:00:01:01, ethertype IPv4 (0x0800), length 98: 60.60.60.5 > 70.70.70.5: ICMP echo reply, id 6625, seq 19, length 64
```

This again goes back to the connected QFX which is QFX-230 in the topology. Per the output below, the QFX has a mac route pointing to the loopback of MX again (1.1.1.6)

```
root@QFX5100-230> show ovsdb mac
Logical Switch Name: Contrail-26551b98-3c37-4815-b0d7-9dea089fd01b
  Mac                    IP                 Encapsulation      Vtep
  Address                Address                               Address
  ff:ff:ff:ff:ff:ff      0.0.0.0            Vxlan over Ipv4    1.1.1.230
  00:1a:a0:0e:30:26      0.0.0.0            Vxlan over Ipv4    1.1.1.230
  00:00:5e:00:01:01      0.0.0.0            Vxlan over Ipv4    1.1.1.6
  02:07:a2:15:b1:b4      0.0.0.0            Vxlan over Ipv4    10.219.31.158
  64:87:88:5a:ea:e8      0.0.0.0            Vxlan over Ipv4    1.1.1.6
  ff:ff:ff:ff:ff:ff      0.0.0.0            Vxlan over Ipv4    10.219.31.156

{master:0}
```

Therefore, the ICMP echo reply packet reaches the loopback of MX with DIP as 70.70.70.5 and it is sent to BMS1 through IRB.

```
root@custmx> show route 70.70.70.5

inet.0: 10 destinations, 10 routes (10 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

70.70.70.0/24      *[Static/5] 1d 00:13:58
                      Discard

_contrail_l3_4_SixtyNetwork.inet.0: 7 destinations, 11 routes (7 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

70.70.70.0/24      *[Direct/0] 1d 00:13:58
                    > via irb.5

_contrail_l3_5_SeventyNetwork.inet.0: 7 destinations, 11 routes (7 active, 0 holddown, 0 hidden)
+ = Active Route, - = Last Active, * = Both

70.70.70.0/24      *[Direct/0] 1d 00:13:58
                    > via irb.5
                    [Static/5] 1d 00:13:58
                      Discard
```
 

