# Topology

<img width="1596" alt="IP_CLOS_Topology" src="https://user-images.githubusercontent.com/16658725/61864741-957e2600-aeef-11e9-9955-5004e0f29f30.png">

The topology is self explanatory. Once Contrail is provisioned, the following has been done:

* Two VNs have been created - Red (40.40.40.0/24) and Blue (30.30.30.0/24)
* A LR has been created. Red and Blue networks are tagged to the LR. 
* A VM is created in Red VN - 40.40.40.3
* A VM is created in Blue VN - 30.30.30.5
* As described in the topology, there is a BMS hanging from the LEAF with the IP 40.40.40.100.

This article explains how communication between 40.40.40.3 (VM) and 40.40.40.100 (BMS) is possible through Contrail 5.1's automation capabilities. 

Once the devices are discovered in Contrail 5.1 as a part of fabric discovery, the configuration needed for the spine and leaf switches for the routing to take place is automatically pushed by ansible. 

## Configuration on QFX10002-241

```
set version 18.1R3-S1
set groups __contrail_basic__ snmp community public authorization read-only
set groups __contrail_basic__ protocols l2-learning global-mac-table-aging-time 1800
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 from family evpn
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 from nlri-route-type 2
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 from nlri-route-type 1
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 from nlri-route-type 3
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 from nlri-route-type 4
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 from nlri-route-type 5
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 from nlri-route-type 6
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 then community add COM-MAINTENANCE
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 then accept
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term100 then accept
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from family evpn
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from community COM-MAINTENANCE
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from nlri-route-type 2
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from nlri-route-type 1
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from nlri-route-type 3
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from nlri-route-type 4
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from nlri-route-type 5
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from nlri-route-type 6
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 then reject
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE-underlay then as-path-prepend "9999 9999 9999"
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE-underlay then accept
set groups __contrail_basic__ policy-options community COM-MAINTENANCE members 9999:9999
set groups __contrail_overlay_bgp__ routing-options router-id 2.2.2.241
set groups __contrail_overlay_bgp__ routing-options route-distinguisher-id 2.2.2.241
set groups __contrail_overlay_bgp__ routing-options autonomous-system 64512
set groups __contrail_overlay_bgp__ routing-options resolution rib bgp.rtarget.0 resolution-ribs inet.0
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 type internal
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 local-address 2.2.2.241
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 hold-time 90
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 import REJECT-MAINTENANCE-MODE
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 family evpn signaling
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 family route-target
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 export _contrail_ibgp_export_policy
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 vpn-apply-export
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 cluster 0.0.0.100
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 local-as 64512
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 multipath
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 neighbor 192.168.40.85 peer-as 64512
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 neighbor 2.2.2.243 peer-as 64512
set groups __contrail_overlay_bgp__ policy-options policy-statement _contrail_ibgp_export_policy term inet-vpn from family inet-vpn
set groups __contrail_overlay_bgp__ policy-options policy-statement _contrail_ibgp_export_policy term inet-vpn then next-hop self
set groups __contrail_overlay_bgp__ policy-options policy-statement _contrail_ibgp_export_policy term inet6-vpn from family inet6-vpn
set groups __contrail_overlay_bgp__ policy-options policy-statement _contrail_ibgp_export_policy term inet6-vpn then next-hop self
set groups __contrail_overlay_evpn__ routing-options forwarding-table export EVPN-LB
set groups __contrail_overlay_evpn__ protocols evpn vni-options vni 5 vrf-target target:64512:8000004
set groups __contrail_overlay_evpn__ protocols evpn vni-options vni 7 vrf-target target:64512:8000006
set groups __contrail_overlay_evpn__ protocols evpn encapsulation vxlan
set groups __contrail_overlay_evpn__ protocols evpn extended-vni-list all
set groups __contrail_overlay_evpn__ policy-options policy-statement EVPN-LB term term1 from protocol evpn
set groups __contrail_overlay_evpn__ policy-options policy-statement EVPN-LB term term1 then load-balance per-packet
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9-import term t1 from community target_64512_8000009
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9-import term t1 then accept
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9-export term t1 then community add target_64512_8000009
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9-export term t1 then accept
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail_blue-l2-5-import term t1 from community target_64512_8000004
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail_blue-l2-5-import term t1 then accept
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail_blue-l2-5-export term t1 then community add target_64512_8000004
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail_blue-l2-5-export term t1 then accept
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail_red-l2-7-import term t1 from community target_64512_8000006
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail_red-l2-7-import term t1 then accept
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail_red-l2-7-export term t1 then community add target_64512_8000006
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail_red-l2-7-export term t1 then accept
set groups __contrail_overlay_evpn__ policy-options policy-statement import-evpn term esi-in from community community-esi-in
set groups __contrail_overlay_evpn__ policy-options policy-statement import-evpn term esi-in then accept
set groups __contrail_overlay_evpn__ policy-options policy-statement import-evpn term default-term then reject
set groups __contrail_overlay_evpn__ policy-options community target_64512_8000009 members target:64512:8000009
set groups __contrail_overlay_evpn__ policy-options community target_64512_8000004 members target:64512:8000004
set groups __contrail_overlay_evpn__ policy-options community target_64512_8000006 members target:64512:8000006
set groups __contrail_overlay_evpn__ policy-options community community-esi-in members target:64512:7999999
set groups __contrail_overlay_evpn__ switch-options vtep-source-interface lo0.0
set groups __contrail_overlay_evpn__ switch-options route-distinguisher 2.2.2.241:7999
set groups __contrail_overlay_evpn__ switch-options vrf-import _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9-import
set groups __contrail_overlay_evpn__ switch-options vrf-import _contrail_blue-l2-5-import
set groups __contrail_overlay_evpn__ switch-options vrf-import _contrail_red-l2-7-import
set groups __contrail_overlay_evpn__ switch-options vrf-import import-evpn
set groups __contrail_overlay_evpn__ switch-options vrf-target target:64512:7999999
set groups __contrail_overlay_evpn_gateway__ interfaces irb gratuitous-arp-reply
set groups __contrail_overlay_evpn_gateway__ interfaces irb unit 5 proxy-macip-advertisement
set groups __contrail_overlay_evpn_gateway__ interfaces irb unit 5 virtual-gateway-accept-data
set groups __contrail_overlay_evpn_gateway__ interfaces irb unit 5 family inet address 30.30.30.7/24 preferred
set groups __contrail_overlay_evpn_gateway__ interfaces irb unit 5 family inet address 30.30.30.7/24 virtual-gateway-address 30.30.30.1
set groups __contrail_overlay_evpn_gateway__ interfaces irb unit 5 virtual-gateway-v4-mac 00:00:5e:01:00:01
set groups __contrail_overlay_evpn_gateway__ interfaces irb unit 7 proxy-macip-advertisement
set groups __contrail_overlay_evpn_gateway__ interfaces irb unit 7 virtual-gateway-accept-data
set groups __contrail_overlay_evpn_gateway__ interfaces irb unit 7 family inet address 40.40.40.5/24 preferred
set groups __contrail_overlay_evpn_gateway__ interfaces irb unit 7 family inet address 40.40.40.5/24 virtual-gateway-address 40.40.40.1
set groups __contrail_overlay_evpn_gateway__ interfaces irb unit 7 virtual-gateway-v4-mac 00:00:5e:01:00:01
set groups __contrail_overlay_evpn_gateway__ vlans bd-5 vlan-id none
set groups __contrail_overlay_evpn_gateway__ vlans bd-5 l3-interface irb.5
set groups __contrail_overlay_evpn_gateway__ vlans bd-5 vxlan vni 5
set groups __contrail_overlay_evpn_gateway__ vlans bd-7 vlan-id none
set groups __contrail_overlay_evpn_gateway__ vlans bd-7 l3-interface irb.7
set groups __contrail_overlay_evpn_gateway__ vlans bd-7 vxlan vni 7
set groups __contrail_overlay_evpn_type5__ interfaces lo0 unit 1009 family inet address 127.0.0.1/32
set groups __contrail_overlay_evpn_type5__ routing-options forwarding-table chained-composite-next-hop ingress evpn
set groups __contrail_overlay_evpn_type5__ protocols evpn default-gateway no-gateway-community
set groups __contrail_overlay_evpn_type5__ policy-options policy-statement dummy_type5 term 1 from protocol direct
set groups __contrail_overlay_evpn_type5__ policy-options policy-statement dummy_type5 term 1 then accept
set groups __contrail_overlay_evpn_type5__ policy-options policy-statement dummy_type5 term 2 from protocol static
set groups __contrail_overlay_evpn_type5__ policy-options policy-statement dummy_type5 term 2 then accept
set groups __contrail_overlay_evpn_type5__ routing-instances _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9 instance-type vrf
set groups __contrail_overlay_evpn_type5__ routing-instances _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9 interface lo0.1009
set groups __contrail_overlay_evpn_type5__ routing-instances _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9 interface irb.5
set groups __contrail_overlay_evpn_type5__ routing-instances _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9 interface irb.7
set groups __contrail_overlay_evpn_type5__ routing-instances _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9 vrf-import _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9-import
set groups __contrail_overlay_evpn_type5__ routing-instances _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9 vrf-export _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9-export
set groups __contrail_overlay_evpn_type5__ routing-instances _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9 routing-options rib _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9.inet6.0 multipath
set groups __contrail_overlay_evpn_type5__ routing-instances _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9 routing-options static route 172.16.0.1/32 discard
set groups __contrail_overlay_evpn_type5__ routing-instances _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9 routing-options multipath
set groups __contrail_overlay_evpn_type5__ routing-instances _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9 protocols evpn ip-prefix-routes advertise direct-nexthop
set groups __contrail_overlay_evpn_type5__ routing-instances _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9 protocols evpn ip-prefix-routes encapsulation vxlan
set groups __contrail_overlay_evpn_type5__ routing-instances _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9 protocols evpn ip-prefix-routes vni 9
set groups __contrail_overlay_evpn_type5__ routing-instances _contrail___contrail_lr_internal_vn_2970cacf-69ae-4dea-a404-ed2b0ee374e2__-l3-9 protocols evpn ip-prefix-routes export dummy_type5
set apply-groups __contrail_basic__
set apply-groups __contrail_overlay_bgp__
set apply-groups __contrail_overlay_evpn__
set apply-groups __contrail_overlay_evpn_gateway__
set apply-groups __contrail_overlay_evpn_type5__
set system host-name QFX10002-241
set system ports console log-out-on-disconnect
set system root-authentication encrypted-password "$6$RBpB7F92$5w7quAQYP83gUKj3DCm9xH5diNwAOrLhG8JGRbdd/386USiDLnJHew03ytmoIRnexQsa61yzfggLwZ0mIQDmu0"
set system name-server 10.219.2.101
set system name-server 10.219.2.102
set system services ftp
set system services ssh root-login allow
set system services telnet
set system services netconf ssh
set system ntp server 10.219.0.35
set chassis fpc 0 pic 0 port 6 channel-speed 10g
set interfaces xe-0/0/6:0 unit 0 family inet address 10.204.74.241/24
set interfaces xe-0/0/7 unit 0 family inet
set interfaces xe-0/0/7:0 unit 0 family inet address 192.168.80.2/30
set interfaces em0 disable
set interfaces lo0 unit 0 family inet address 2.2.2.241/32
set routing-options static route 0.0.0.0/0 next-hop 10.204.74.254
set routing-options static route 192.168.40.0/24 next-hop 192.168.80.1
set routing-options static route 2.2.2.243/32 next-hop 192.168.80.1

```

## Configuration on QFX5200-243 

```
set version 18.1R3-S1
set groups __contrail_overlay_security_group__
set groups __contrail_basic__ snmp community public authorization read-only
set groups __contrail_basic__ protocols l2-learning global-mac-table-aging-time 1800
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 from family evpn
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 from nlri-route-type 2
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 from nlri-route-type 1
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 from nlri-route-type 3
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 from nlri-route-type 4
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 from nlri-route-type 5
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 from nlri-route-type 6
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 then community add COM-MAINTENANCE
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term1 then accept
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE term term100 then accept
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from family evpn
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from community COM-MAINTENANCE
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from nlri-route-type 2
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from nlri-route-type 1
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from nlri-route-type 3
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from nlri-route-type 4
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from nlri-route-type 5
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 from nlri-route-type 6
set groups __contrail_basic__ policy-options policy-statement REJECT-MAINTENANCE-MODE term term1 then reject
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE-underlay then as-path-prepend "9999 9999 9999"
set groups __contrail_basic__ policy-options policy-statement MAINTENANCE-MODE-underlay then accept
set groups __contrail_basic__ policy-options community COM-MAINTENANCE members 9999:9999
set groups __contrail_overlay_bgp__ routing-options router-id 2.2.2.243
set groups __contrail_overlay_bgp__ routing-options route-distinguisher-id 2.2.2.243
set groups __contrail_overlay_bgp__ routing-options autonomous-system 64512
set groups __contrail_overlay_bgp__ routing-options resolution rib bgp.rtarget.0 resolution-ribs inet.0
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 type internal
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 local-address 2.2.2.243
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 hold-time 90
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 import REJECT-MAINTENANCE-MODE
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 family evpn signaling
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 family route-target
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 export _contrail_ibgp_export_policy
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 vpn-apply-export
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 local-as 64512
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 multipath
set groups __contrail_overlay_bgp__ protocols bgp group _contrail_asn-64512 neighbor 2.2.2.241 peer-as 64512
set groups __contrail_overlay_bgp__ policy-options policy-statement _contrail_ibgp_export_policy term inet-vpn from family inet-vpn
set groups __contrail_overlay_bgp__ policy-options policy-statement _contrail_ibgp_export_policy term inet-vpn then next-hop self
set groups __contrail_overlay_bgp__ policy-options policy-statement _contrail_ibgp_export_policy term inet6-vpn from family inet6-vpn
set groups __contrail_overlay_bgp__ policy-options policy-statement _contrail_ibgp_export_policy term inet6-vpn then next-hop self
set groups __contrail_overlay_evpn__ routing-options forwarding-table export EVPN-LB
set groups __contrail_overlay_evpn__ protocols evpn vni-options vni 7 vrf-target target:64512:8000006
set groups __contrail_overlay_evpn__ protocols evpn encapsulation vxlan
set groups __contrail_overlay_evpn__ protocols evpn extended-vni-list all
set groups __contrail_overlay_evpn__ policy-options policy-statement EVPN-LB term term1 from protocol evpn
set groups __contrail_overlay_evpn__ policy-options policy-statement EVPN-LB term term1 then load-balance per-packet
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail_red-l2-7-import term t1 from community target_64512_8000006
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail_red-l2-7-import term t1 then accept
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail_red-l2-7-export term t1 then community add target_64512_8000006
set groups __contrail_overlay_evpn__ policy-options policy-statement _contrail_red-l2-7-export term t1 then accept
set groups __contrail_overlay_evpn__ policy-options policy-statement import-evpn term esi-in from community community-esi-in
set groups __contrail_overlay_evpn__ policy-options policy-statement import-evpn term esi-in then accept
set groups __contrail_overlay_evpn__ policy-options policy-statement import-evpn term default-term then reject
set groups __contrail_overlay_evpn__ policy-options community target_64512_8000006 members target:64512:8000006
set groups __contrail_overlay_evpn__ policy-options community community-esi-in members target:64512:7999999
set groups __contrail_overlay_evpn__ switch-options vtep-source-interface lo0.0
set groups __contrail_overlay_evpn__ switch-options route-distinguisher 2.2.2.243:7999
set groups __contrail_overlay_evpn__ switch-options vrf-import _contrail_red-l2-7-import
set groups __contrail_overlay_evpn__ switch-options vrf-import import-evpn
set groups __contrail_overlay_evpn__ switch-options vrf-target target:64512:7999999
set groups __contrail_overlay_evpn_access__ interfaces xe-0/0/4:0 flexible-vlan-tagging
set groups __contrail_overlay_evpn_access__ interfaces xe-0/0/4:0 native-vlan-id 4094
set groups __contrail_overlay_evpn_access__ interfaces xe-0/0/4:0 mtu 9192
set groups __contrail_overlay_evpn_access__ interfaces xe-0/0/4:0 encapsulation extended-vlan-bridge
set groups __contrail_overlay_evpn_access__ interfaces xe-0/0/4:0 unit 0 vlan-id 4094
set groups __contrail_overlay_evpn_access__ protocols evpn multicast-mode ingress-replication
set groups __contrail_overlay_evpn_access__ switch-options vrf-target auto
set groups __contrail_overlay_evpn_access__ vlans bd-7 interface xe-0/0/4:0.0
set groups __contrail_overlay_evpn_access__ vlans bd-7 vxlan vni 7
set groups __contrail_overlay_lag__
set groups __contrail_overlay_multi_homing__
set groups __contrail_overlay_security_group_qfx5200-32c-32q__ interfaces xe-0/0/4:0 unit 0 family ethernet-switching filter input-list sg-filter-default-c275ac33-9095-447f-8f88-d8686c8b3f9c
set groups __contrail_overlay_security_group_qfx5200-32c-32q__ firewall family ethernet-switching filter sg-filter-default-c275ac33-9095-447f-8f88-d8686c8b3f9c term ether-type from ether-type arp
set groups __contrail_overlay_security_group_qfx5200-32c-32q__ firewall family ethernet-switching filter sg-filter-default-c275ac33-9095-447f-8f88-d8686c8b3f9c term ether-type then accept
set groups __contrail_overlay_security_group_qfx5200-32c-32q__ firewall family ethernet-switching filter sg-filter-default-c275ac33-9095-447f-8f88-d8686c8b3f9c term allow-dns-dhcp from source-port 67
set groups __contrail_overlay_security_group_qfx5200-32c-32q__ firewall family ethernet-switching filter sg-filter-default-c275ac33-9095-447f-8f88-d8686c8b3f9c term allow-dns-dhcp from source-port 68
set groups __contrail_overlay_security_group_qfx5200-32c-32q__ firewall family ethernet-switching filter sg-filter-default-c275ac33-9095-447f-8f88-d8686c8b3f9c term allow-dns-dhcp from source-port 53
set groups __contrail_overlay_security_group_qfx5200-32c-32q__ firewall family ethernet-switching filter sg-filter-default-c275ac33-9095-447f-8f88-d8686c8b3f9c term allow-dns-dhcp from ip-protocol udp
set groups __contrail_overlay_security_group_qfx5200-32c-32q__ firewall family ethernet-switching filter sg-filter-default-c275ac33-9095-447f-8f88-d8686c8b3f9c term allow-dns-dhcp then accept
set groups __contrail_overlay_security_group_qfx5200-32c-32q__ firewall family ethernet-switching filter sg-filter-default-c275ac33-9095-447f-8f88-d8686c8b3f9c term 4fa7472d-13cd-4ebb-9b26-68747003ba3f from ip-protocol 1
set groups __contrail_overlay_security_group_qfx5200-32c-32q__ firewall family ethernet-switching filter sg-filter-default-c275ac33-9095-447f-8f88-d8686c8b3f9c term 4fa7472d-13cd-4ebb-9b26-68747003ba3f then accept
set apply-groups __contrail_overlay_security_group__
set apply-groups __contrail_basic__
set apply-groups __contrail_overlay_bgp__
set apply-groups __contrail_overlay_evpn__
set apply-groups __contrail_overlay_evpn_access__
set apply-groups __contrail_overlay_lag__
set apply-groups __contrail_overlay_multi_homing__
set apply-groups __contrail_overlay_security_group_qfx5200-32c-32q__
set system host-name QFX5200-243
set system root-authentication encrypted-password "$1$GmtCemQE$q.yUnHz9Q/vCK4bgNsNVW."
set system name-server 10.219.2.101
set system name-server 10.219.2.102
set system services ftp
set system services ssh root-login allow
set system services telnet
set system services netconf ssh
set system services netconf traceoptions file netconf-ops.log
set system services netconf traceoptions file size 3m
set system services netconf traceoptions file files 20
set system services netconf traceoptions file world-readable
set system services netconf traceoptions flag all
set system ntp server 10.219.0.35
set chassis fpc 0 pic 0 port 2 channel-speed 10g
set chassis fpc 0 pic 0 port 4 channel-speed 10g
set interfaces xe-0/0/6:0 unit 0 family inet address 10.204.74.243/24
set interfaces et-0/0/7 unit 0 family inet address 192.168.90.2/30
set interfaces em0 disable
set interfaces lo0 unit 0 family inet address 2.2.2.243/32
set routing-options static route 0.0.0.0/0 next-hop 10.204.74.254
set routing-options static route 192.168.40.0/24 next-hop 192.168.90.1
set routing-options static route 2.2.2.241/32 next-hop 192.168.90.1

```

## MAC Learning on VM 40.40.40.3 when the BMS 40.40.40.100 is pinged.

From the topology, 40.40.40.3 is hosted on compute 192.168.40.94. Let us examine the l2index of Red VRF on the agent introspect for ff:ff:ff:ff:ff:ff

<img width="1661" alt="ff_route" src="https://user-images.githubusercontent.com/16658725/61868073-3ec81a80-aef6-11e9-8436-ee27d2f8ab6d.png">

As you see, the VNI programmed for this is 7 and we have composite NH programmed by the agent and the recipients of this broadcast will be 

* 2.2.2.241
* 2.2.2.243
* 192.168.40.87

### On 2.2.2.241

Contrail on discovery has automatically created bd-7 and has tagged VNI 7 to it. 

```
set groups __contrail_overlay_evpn_gateway__ vlans bd-7 vlan-id none
set groups __contrail_overlay_evpn_gateway__ vlans bd-7 l3-interface irb.7
set groups __contrail_overlay_evpn_gateway__ vlans bd-7 vxlan vni 7

{master:0}
root@QFX10002-241> show vlans bd-7  

Routing instance        VLAN name             Tag          Interfaces
default-switch          bd-7                  none     
                                                           vtep.32769*
                                                           vtep.32770*
                                                           vtep.32771*

```

### On 2.2.2.243

```
set groups __contrail_overlay_evpn_access__ vlans bd-7 interface xe-0/0/4:0.0
set groups __contrail_overlay_evpn_access__ vlans bd-7 vxlan vni 7

root@QFX5200-243> show vlans bd-7 

Routing instance        VLAN name             Tag          Interfaces
default-switch          bd-7                  NA       
                                                           esi.1750*
                                                           vtep.32769*
                                                           vtep.32770*
                                                           vtep.32771*
                                                           xe-0/0/4:0.0*
```

It should be noted that BMS 40.40.40.100 is hanging from xe-0/0/4:0.0 of the Leaf switch and hence it gets the ARP request from the VM and it answers the ARP request with its own MAC address. 

```
root@emcendpoint:~# tcpdump -nnei p2p1 arp
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on p2p1, link-type EN10MB (Ethernet), capture size 65535 bytes

12:59:20.976220 02:28:9c:44:bf:85 > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 60: Request who-has 40.40.40.100 tell 40.40.40.3, length 46
12:59:20.976236 3c:fd:fe:ce:e8:18 > 02:28:9c:44:bf:85, ethertype ARP (0x0806), length 42: Reply 40.40.40.100 is-at 3c:fd:fe:ce:e8:18, length 28
```

### On 192.168.40.87

```
(vrouter-agent)[root@contrail87 /]$ vxlan --get 7
VXLAN Table

 VNID    NextHop
----------------
      7    41
(vrouter-agent)[root@contrail87 /]$ nh --get 41
Id:41         Type:Vrf_Translate  Fmly:AF_BRIDGE  Rid:0  Ref_cnt:3          Vrf:4
              Flags:Valid, Etree Root, 
              Vrf:4

(vrouter-agent)[root@contrail87 /]$ rt --dump 4 --family bridge
Flags: L=Label Valid, Df=DHCP flood, Mm=Mac Moved, L2c=L2 Evpn Control Word, N=New Entry, Ec=EvpnControlProcessing
vRouter bridge table 0/4
Index       DestMac                  Flags           Label/VNID      Nexthop           Stats
61424       0:0:5e:1:0:1               LDf                    7           40               0
71300       2:0:0:0:0:2                 Df                    -           12               0
100024      2:0:0:0:0:1                 Df                    -           12               0
120444      3c:fd:fe:ce:e8:18          LDf                    7           39               0
163564      2:28:9c:44:bf:85           LDf                    7           43               0
190392      e4:fc:82:94:4d:14          LDf                    7           40               0
196364      0:0:5e:0:1:0                Df                    -            3               0
202232      14:2:ec:32:47:d9            Df                    -            3               0
206596      ff:ff:ff:ff:ff:ff          LDf                    7           53              55

(vrouter-agent)[root@contrail87 /]$ nh --get 55
Id:55         Type:Tunnel         Fmly: AF_INET  Rid:0  Ref_cnt:1          Vrf:0
              Flags:Valid, MPLSoMPLSoGRE, Etree Root, 
              Oif:0 Len:14 Data:14 02 ec 31 66 2d 14 02 ec 32 47 d9 08 00 
              Sip:192.168.40.87 Dip:192.168.40.94 Transport Label:3
```

VM now has the MAC address of 40.40.40.100 which is 3c:fd:fe:ce:e8:18.

## Once we know the dmac, we will do a look-up on the l2index of Red VRF table on agent introspect. 

<img width="1671" alt="dmac_learnt" src="https://user-images.githubusercontent.com/16658725/61869420-36251380-aef9-11e9-8536-b91d421105de.png">

As seen from the above, DIP is 2.2.2.243 which is the leaf connected to the bare-metal server. 

```
root@QFX5200-243> show ethernet-switching table 

MAC flags (S - static MAC, D - dynamic MAC, L - locally learned, P - Persistent static
           SE - statistics enabled, NM - non configured MAC, R - remote PE MAC, O - ovsdb MAC)


Ethernet switching table : 4 entries, 4 learned
Routing instance : default-switch
   Vlan                MAC                 MAC      Logical                Active
   name                address             flags    interface              source
   bd-7                00:00:5e:01:00:01   DR       esi.1750               05:00:00:fc:00:00:00:00:07:00 
   bd-7                02:28:9c:44:bf:85   D        vtep.32769             192.168.40.94                 
   bd-7                3c:fd:fe:ce:e8:18   D        xe-0/0/4:0.0         
   bd-7                e4:fc:82:94:4d:14   D        vtep.32771             2.2.2.241                     

```

With this the ICMP echo request is sent out of xe-0/0/4:0.0 to the bare-metal server. 


