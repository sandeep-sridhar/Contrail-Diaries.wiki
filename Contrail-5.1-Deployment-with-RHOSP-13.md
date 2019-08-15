## RHOSP13 with Contrail 5.1 Deployment Guide

### Topology used in this deployment

<img width="1350" alt="Topology" src="https://user-images.githubusercontent.com/16658725/61346259-a1c20d80-a875-11e9-95b5-59ef108a6516.png">

In total, 5 bare-metal servers are used. 

1. BMS1 - Undercloud VM 
2. BMS2 - Openstack Controller comprising of 3 Openstack Virtual Machines for HA purposes.
3. BMS3 - Contrail Controller comprising of 3 Contrail Control Virtual Machines for HA purposes.
4. BMS4 - DPDK Compute 1
5. BMS5 - DPDK Compute 2

The intent of this article is to help people to have step-by-step instructions to deploy RHOS13 with Contrail 5.1. I took several weeks to get this setup up and running :) I hope this article will act as a reference article that will save time when others deploy Contrail 5.1 with RHOSP13.

NOTE: It is important to note that BMS1, BMS2 and BMS3 in this topology should be reimaged manually with Red Hat Enterprise Linux Server release 7.5 (Maipo).

We would also need iDRAC/iLO/BMC like out-of-band access to the DPDK compute nodes for ironic. In our topology, we are using Intel servers for DPDK Compute 1 and DPDK Compute 2. The BMC IP details are :

10.219.106.135
10.219.106.136

If you examine the topology, we have categorised interfaces into 3 different VLANs.

*  VLAN 74 - This is JTAC Uplink for management purposes. This means, using the IPs in this VLAN, you can ssh to the bare-metal servers from corporate network. 
*  VLAN 700,710,720,730,740,750 - These are Redhat TripleO recommended VLANs for provisioning, internal_api, external_api, management, storage and storage_management respectively. For DPDK computes alone, VLAN 700 should be native in nature. 
*  VLAN 1 - This is the Tenant VLAN carrying Tenant traffic.

The complete configuration of L2 Switch in the topology is as below:

```
root> show configuration | display set | no-more 
set version 17.4R2.4
set system arp aging-timer 5
set system root-authentication encrypted-password "$6$6CfDyCNF$E906zLBNqRdGoyXLBKHtFUrVtoy3RBsvX13KpCE7NobwwGkDVqSIfEsqoFnDuF5bBVgVCCoxNNUOpbytH8roK1"
set system syslog user * any emergency
set system syslog file messages any notice
set system syslog file messages authorization info
set system syslog file interactive-commands interactive-commands any
set system processes dhcp-service traceoptions file dhcp_logfile
set system processes dhcp-service traceoptions file size 10m
set system processes dhcp-service traceoptions level all
set system processes dhcp-service traceoptions flag all
set chassis aggregated-devices ethernet device-count 2
set interfaces ge-0/0/0 unit 0 family ethernet-switching vlan members ssandeep
set interfaces ge-0/0/0 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/0 disable
set interfaces xe-0/0/0 unit 0 family ethernet-switching vlan members 1
set interfaces xe-0/0/0 unit 0 family ethernet-switching storm-control default
deactivate interfaces xe-0/0/0
set interfaces ge-0/0/1 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/1 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/2 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/2 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/3 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/3 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/4 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/4 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/5 unit 0 family ethernet-switching vlan members ssandeep
set interfaces ge-0/0/5 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/5 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/6 unit 0 family ethernet-switching interface-mode trunk
set interfaces ge-0/0/6 unit 0 family ethernet-switching vlan members provisioning
set interfaces ge-0/0/6 unit 0 family ethernet-switching vlan members internal_api
set interfaces ge-0/0/6 unit 0 family ethernet-switching vlan members external_api
set interfaces ge-0/0/6 unit 0 family ethernet-switching vlan members management
set interfaces ge-0/0/6 unit 0 family ethernet-switching vlan members storage
set interfaces ge-0/0/6 unit 0 family ethernet-switching vlan members storage_mgmt
set interfaces ge-0/0/6 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/6 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/7 unit 0 family ethernet-switching vlan members ssandeep
set interfaces ge-0/0/7 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/7 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/8 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/8 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/9 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/9 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/10 unit 0 family ethernet-switching interface-mode trunk
set interfaces ge-0/0/10 unit 0 family ethernet-switching vlan members provisioning
set interfaces ge-0/0/10 unit 0 family ethernet-switching vlan members internal_api
set interfaces ge-0/0/10 unit 0 family ethernet-switching vlan members external_api
set interfaces ge-0/0/10 unit 0 family ethernet-switching vlan members management
set interfaces ge-0/0/10 unit 0 family ethernet-switching vlan members storage
set interfaces ge-0/0/10 unit 0 family ethernet-switching vlan members storage_mgmt
set interfaces ge-0/0/10 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/10 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/11 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/11 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/12 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/12 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/13 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/13 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/14 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/14 unit 0 family ethernet-switching vlan members 1
set interfaces xe-0/0/14 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/15 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/15 ether-options 802.3ad ae1
set interfaces ge-0/0/16 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/16 ether-options 802.3ad ae0
set interfaces ge-0/0/17 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/17 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/18 unit 0 family ethernet-switching vlan members ssandeep
set interfaces ge-0/0/18 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/18 unit 0 family ethernet-switching vlan members ssandeep
set interfaces xe-0/0/18 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/19 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/19 ether-options 802.3ad ae1
set interfaces ge-0/0/20 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/20 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/21 unit 0 family ethernet-switching vlan members ssandeep
set interfaces ge-0/0/21 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/21 unit 0 family ethernet-switching vlan members 1
set interfaces xe-0/0/21 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/22 unit 0 family ethernet-switching vlan members ssandeep
set interfaces ge-0/0/22 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/22 ether-options 802.3ad ae0
set interfaces ge-0/0/23 unit 0 family ethernet-switching interface-mode trunk
set interfaces ge-0/0/23 unit 0 family ethernet-switching vlan members provisioning
set interfaces ge-0/0/23 unit 0 family ethernet-switching vlan members internal_api
set interfaces ge-0/0/23 unit 0 family ethernet-switching vlan members external_api
set interfaces ge-0/0/23 unit 0 family ethernet-switching vlan members management
set interfaces ge-0/0/23 unit 0 family ethernet-switching vlan members storage
set interfaces ge-0/0/23 unit 0 family ethernet-switching vlan members storage_mgmt
set interfaces ge-0/0/23 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/23 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/24 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/24 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/25 flexible-vlan-tagging
set interfaces ge-0/0/25 native-vlan-id 700
set interfaces ge-0/0/25 unit 0 family ethernet-switching interface-mode trunk
set interfaces ge-0/0/25 unit 0 family ethernet-switching vlan members ssandeep
set interfaces ge-0/0/25 unit 0 family ethernet-switching vlan members provisioning
set interfaces ge-0/0/25 unit 0 family ethernet-switching vlan members internal_api
set interfaces ge-0/0/25 unit 0 family ethernet-switching vlan members external_api
set interfaces ge-0/0/25 unit 0 family ethernet-switching vlan members management
set interfaces ge-0/0/25 unit 0 family ethernet-switching vlan members storage
set interfaces ge-0/0/25 unit 0 family ethernet-switching vlan members storage_mgmt
set interfaces ge-0/0/25 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/25 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/26 unit 0 family ethernet-switching vlan members ssandeep
set interfaces ge-0/0/26 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/26 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/27 unit 0 family ethernet-switching vlan members ssandeep
set interfaces ge-0/0/27 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/27 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/28 unit 0 family ethernet-switching vlan members ssandeep
set interfaces ge-0/0/28 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/28 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/29 unit 0 family ethernet-switching vlan members ssandeep
set interfaces ge-0/0/29 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/29 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/30 native-vlan-id 700
set interfaces ge-0/0/30 unit 0 family ethernet-switching interface-mode trunk
set interfaces ge-0/0/30 unit 0 family ethernet-switching vlan members provisioning
set interfaces ge-0/0/30 unit 0 family ethernet-switching vlan members internal_api
set interfaces ge-0/0/30 unit 0 family ethernet-switching vlan members external_api
set interfaces ge-0/0/30 unit 0 family ethernet-switching vlan members management
set interfaces ge-0/0/30 unit 0 family ethernet-switching vlan members storage
set interfaces ge-0/0/30 unit 0 family ethernet-switching vlan members storage_mgmt
set interfaces ge-0/0/30 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/30 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/31 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/31 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/32 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/32 unit 0 family inet address 192.168.140.1/30
set interfaces ge-0/0/33 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/33 unit 0 family ethernet-switching vlan members kam_contrail_nodes
set interfaces xe-0/0/33 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/34 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/34 unit 0 family ethernet-switching vlan members kam_contrail_nodes
set interfaces xe-0/0/34 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/35 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/35 unit 0 family ethernet-switching vlan members kam_contrail_nodes
set interfaces xe-0/0/35 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/36 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/36 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/37 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/37 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/38 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/38 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/39 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/39 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/40 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/40 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/41 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/41 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/42 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/42 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/43 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/43 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/44 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/44 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/45 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/45 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/46 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/46 unit 0 family ethernet-switching storm-control default
set interfaces ge-0/0/47 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/47 unit 0 family ethernet-switching storm-control default
set interfaces et-0/0/48 unit 0 family ethernet-switching vlan members ssandeep
set interfaces et-0/0/48 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/48:0 unit 0 family inet address 192.168.80.1/30
set interfaces xe-0/0/48:1 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/48:2 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/48:3 unit 0 family ethernet-switching storm-control default
set interfaces et-0/0/49 unit 0 family inet address 192.168.90.1/30
set interfaces xe-0/0/49:0 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/49:1 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/49:2 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/49:3 unit 0 family ethernet-switching storm-control default
set interfaces et-0/0/50 unit 0 family inet address 192.168.130.1/30
set interfaces xe-0/0/50:0 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/50:1 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/50:2 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/50:3 unit 0 family ethernet-switching storm-control default
set interfaces et-0/0/51 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/51:0 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/51:1 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/51:2 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/51:3 unit 0 family ethernet-switching storm-control default
set interfaces et-0/0/52 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/52:0 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/52:1 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/52:2 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/52:3 unit 0 family ethernet-switching storm-control default
set interfaces et-0/0/53 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/53:0 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/53:1 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/53:2 unit 0 family ethernet-switching storm-control default
set interfaces xe-0/0/53:3 unit 0 family ethernet-switching storm-control default
set interfaces ae0 mtu 9100
set interfaces ae0 aggregated-ether-options link-speed 10g
set interfaces ae0 aggregated-ether-options lacp active
set interfaces ae0 aggregated-ether-options lacp periodic slow
set interfaces ae0 unit 0 family ethernet-switching vlan members 1
set interfaces ae1 mtu 9100
set interfaces ae1 aggregated-ether-options link-speed 10g
set interfaces ae1 aggregated-ether-options lacp active
set interfaces ae1 aggregated-ether-options lacp periodic slow
set interfaces ae1 unit 0 family ethernet-switching vlan members 1
set interfaces em1 unit 0 family inet dhcp vendor-id Juniper-qfx5100-48s-6q-
set interfaces irb unit 0 family inet dhcp vendor-id Juniper-qfx5100-48s-6q-
set interfaces irb unit 100 family inet address 192.168.40.100/24
set interfaces irb unit 900 family inet address 192.168.50.100/24
set interfaces vme unit 0 family inet dhcp vendor-id Juniper-qfx5100-48s-6q-
set forwarding-options storm-control-profiles default all
set routing-options static route 2.2.2.241/32 next-hop 192.168.80.2
set routing-options static route 2.2.2.243/32 next-hop 192.168.90.2
set routing-options static route 3.3.3.3/32 next-hop 192.168.130.2
set routing-options static route 4.4.4.4/32 next-hop 192.168.140.2
set protocols lldp interface all
set protocols lldp-med interface all
set protocols igmp-snooping vlan default
set protocols rstp interface all
set vlans default vlan-id 1
set vlans default l3-interface irb.0
set vlans external_api vlan-id 720
set vlans internal_api vlan-id 710
set vlans kam_QFX10K vlan-id 36
set vlans kam_QFX5K vlan-id 39
set vlans kam_contrail_nodes vlan-id 33
set vlans management vlan-id 730
set vlans provisioning vlan-id 700
set vlans ssandeep vlan-id 100
set vlans ssandeep l3-interface irb.100
set vlans ssandeep_l3_fabric_emc vlan-id 900
set vlans ssandeep_l3_fabric_emc l3-interface irb.900
set vlans storage vlan-id 740
set vlans storage_mgmt vlan-id 750
```

## Two important BIOS settings before you start any deployment. This may vary from vendor to vendor. For Intel, make sure the following parameters are enabled in BIOS:


### Processor Configuration - Intel (R) Virtualization 

![Processor_Configuration_BIOS_Intel](https://user-images.githubusercontent.com/16658725/61347103-46921a00-a879-11e9-9f04-2c63fe96e54d.png)

### Integrated IO Configuration - Intel (R) VT for Direct I/O (IOMMU settings)

<img width="804" alt="Integrated_IO_Configuration" src="https://user-images.githubusercontent.com/16658725/61347048-0df24080-a879-11e9-9817-57860b828c0c.png">

### Login to BMS1 that is supposed to host undercloud-VM and follow the below steps:

```

[root@contrail132 ~]# sed -i "s/PasswordAuthentication no/PasswordAuthentication yes/g" /etc/ssh/sshd_config

[root@contrail132 ~]# subscription-manager register --username ABCD --password EFGH
Registering to: subscription.rhsm.redhat.com:443/subscription
The system has been registered with ID: 3dc24029-0fe3-450b-8169-d3a6a52e09c5
The registered system name is: contrail132.juniper.net
 
 
[root@contrail132 ~]# sed -i "s/PasswordAuthentication no/PasswordAuthentication yes/g" /etc/ssh/sshd_config
 
[root@contrail132 ~]# subscription-manager list --available | egrep "Subscription Name|Pool" | grep Linux -A1
Subscription Name:   Red Hat Enterprise Linux, Self-Support (128 Sockets, NFR, Partner Only)
Pool ID:             8a85f99368b9397d01690f03a3ac5fbd
--
Subscription Name:   Red Hat Enterprise Linux, Self-Support (128 Sockets, NFR, Partner Only)
Pool ID:             8a85f99368b9397d01690f038b335f9b
 
[root@contrail132 ~]# subscription-manager attach --pool=8a85f99368b9397d01690f03a3ac5fbd
Successfully attached a subscription for: Red Hat Enterprise Linux, Self-Support (128 Sockets, NFR, Partner Only)

[root@contrail132 ~]# subscription-manager attach --pool=8a85f99368b9397d01690f03af335fdf

[root@contrail132 ~]# sudo subscription-manager repos --enable=rhel-7-fast-datapath-rpms

[root@contrail132 ~]# yum install -y libguestfs libguestfs-tools openvswitch virt-install kvm libvirt libvirt-python python-virtualbmc python-virtinst

[root@contrail132 ~]# systemctl start libvirtd    

```

#### Note: Once the command completes, you will see virbr0 and virbr0-nic interfaces in BMS1. For ref, here is the output of ifconfig -a after installing libvirtd

```
[root@contrail132 ~]# ifconfig -a
eno1: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether a4:bf:01:64:8e:e5  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device memory 0x93920000-9393ffff  

eno2: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether a4:bf:01:64:8e:e6  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device memory 0x93900000-9391ffff  

eno3: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether a4:bf:01:5c:49:ae  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device memory 0x93a60000-93a7ffff  

eno4: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether a4:bf:01:5c:49:af  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device memory 0x93a40000-93a5ffff  

ens513f2: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether a4:bf:01:5c:49:b0  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device memory 0x93a20000-93a3ffff  

ens513f3: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether a4:bf:01:5c:49:b1  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device memory 0x93a00000-93a1ffff  

ens785f0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::3d6b:74ad:eb2b:1bc0  prefixlen 64  scopeid 0x20<link>
        ether 3c:fd:fe:dc:0f:6c  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 123  bytes 9570 (9.3 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

ens785f1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.204.74.132  netmask 255.255.255.0  broadcast 10.204.74.255
        inet6 fe80::833e:1292:1d02:8469  prefixlen 64  scopeid 0x20<link>
        ether 3c:fd:fe:dc:0f:6d  txqueuelen 1000  (Ethernet)
        RX packets 109805  bytes 136698087 (130.3 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 56471  bytes 6137383 (5.8 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 192  bytes 16320 (15.9 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 192  bytes 16320 (15.9 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

virbr0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 192.168.122.1  netmask 255.255.255.0  broadcast 192.168.122.255
        ether 52:54:00:48:a9:04  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

virbr0-nic: flags=4098<BROADCAST,MULTICAST>  mtu 1500
        ether 52:54:00:48:a9:04  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

```

#### Now create openvswitch bridges br0 and br1 and associate eno4 to br0. See the topology for vlan configuration etc. 

```
[root@contrail132 ~]# /usr/share/openvswitch/scripts/ovs-ctl start
/etc/openvswitch/conf.db does not exist ... (warning).
Creating empty database /etc/openvswitch/conf.db           [  OK  ]
Starting ovsdb-server                                      [  OK  ]
system ID not configured, please use --system-id ... failed!
Configuring Open vSwitch system IDs                        [  OK  ]
Inserting openvswitch module                               [  OK  ]
Starting ovs-vswitchd                                      [  OK  ]
Enabling remote OVSDB managers                             [  OK  ]


[root@contrail132 ~]# ovs-vsctl add-br br0
[root@contrail132 ~]#


[root@contrail132 ~]# ovs-vsctl add-br br0

[root@contrail132 ~]# ovs-vsctl add-br br1

[root@contrail132 ~]# ovs-vsctl add-port br0 eno4

cat << EOF > br0.xml
<network>
    <name>br0</name>
    <forward mode='bridge'/>
    <bridge name='br0'/>
    <virtualport type='openvswitch'/>
    <portgroup name='overcloud'>
        <vlan trunk='yes'>
            <tag id='700' nativeMode='untagged'/>
            <tag id='710'/>
            <tag id='720'/>
            <tag id='730'/>
            <tag id='740'/>
            <tag id='750'/>
        </vlan>
    </portgroup>
</network>
EOF

[root@contrail132 ~]# virsh net-define br0.xml 
Network br0 defined from br0.xml

[root@contrail132 ~]# virsh net-start br0
Network br0 started

[root@contrail132 ~]# virsh net-autostart br0
Network br0 marked as autostarted

```

```
[root@contrail132 ~]# mkdir /root/images
```

Download and scp rhel-server-7.5-update-1-x86_64-kvm.qcow2 to /root/images that was created above. 

```
[root@contrail132 images]# pwd
/root/images
[root@contrail132 images]# ls -lrt
total 672916
-rw-r--r--. 1 root root 689063936 Jun 17 22:57 rhel-server-7.5-update-1-x86_64-kvm.qcow2

[root@contrail132 images]# cloud_image=~/images/rhel-server-7.5-update-1-x86_64-kvm.qcow2 
[root@contrail132 images]# undercloud_name=queensa
[root@contrail132 images]# undercloud_suffix=local
[root@contrail132 images]# root_password=contrail
[root@contrail132 images]# stack_password=contrail
[root@contrail132 images]# export LIBGUESTFS_BACKEND=direct

[root@contrail132 images]# qemu-img create -f qcow2 /var/lib/libvirt/images/${undercloud_name}.qcow2 100G
Formatting '/var/lib/libvirt/images/queensa.qcow2', fmt=qcow2 size=107374182400 encryption=off cluster_size=65536 lazy_refcounts=off 

[root@contrail132 images]# ls -lrt /var/lib/libvirt/images/queensa.qcow2 
-rw-r--r--. 1 root root 198656 Jun 17 23:02 /var/lib/libvirt/images/queensa.qcow2

[root@contrail132 images]# virt-resize --expand /dev/sda1 ${cloud_image} /var/lib/libvirt/images/${undercloud_name}.qcow2

[   0.0] Examining rhel-server-7.5-update-1-x86_64-kvm.qcow2
◓ 25% ⟦▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════⟧ --:--
 100% ⟦▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒⟧ 00:00
**********

Summary of changes:

virt-resize: warning: unknown/unavailable method for expanding the xfs 
filesystem on /dev/sda1
/dev/sda1: This partition will be resized from 7.8G to 100.0G.

**********
[  28.5] Setting up initial partition table on /var/lib/libvirt/images/queensa.qcow2
[  30.9] Copying /dev/sda1
 100% ⟦▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒⟧ 00:00

Resize operation completed with no errors.  Before deleting the old disk, 
carefully check that the resized disk boots and works correctly.

[root@contrail132 images]# virt-customize  -a /var/lib/libvirt/images/${undercloud_name}.qcow2 \
  --run-command 'xfs_growfs /' \
  --root-password password:${root_password} \
  --hostname ${undercloud_name}.${undercloud_suffix} \
  --run-command 'useradd stack' \
  --password stack:password:${stack_password} \
  --run-command 'echo "stack ALL=(root) NOPASSWD:ALL" | tee -a /etc/sudoers.d/stack' \
  --chmod 0440:/etc/sudoers.d/stack \
  --run-command 'sed -i "s/PasswordAuthentication no/PasswordAuthentication yes/g" /etc/ssh/sshd_config' \
  --run-command 'systemctl enable sshd' \
  --run-command 'yum remove -y cloud-init' \
  --selinux-relabel
  
vcpus=8
vram=32000
virt-install --name ${undercloud_name} \
    --disk /var/lib/libvirt/images/${undercloud_name}.qcow2 \
    --vcpus=${vcpus} \
    --ram=${vram} \
    --network network=default,model=virtio \
    --network network=br0,model=virtio,portgroup=overcloud \
    --virt-type kvm \
    --import \
    --os-variant rhel7 \
    --graphics vnc \
    --serial pty \
    --noautoconsole \
    --console pty,target_type=virtio

```
    
#### Note: On running above command, I got the below error:

ERROR    Host does not support domain type kvm for virtualization type 'hvm' arch 'x86_64'. 

The reason is:

```
[root@contrail132 images]# dmesg | grep kvm
[    8.338613] kvm: disabled by bios
[    8.373034] kvm: disabled by bios
```

In case if you see this error as an output of virt-install command above, that means, you have not followed the BIOS settings that was suggested previously. Please follow the BIOS settings snapshot and re-run the virt-install command for successful completion. 

```
[root@contrail132 images]# virsh start queensa

[root@contrail132 images]# virsh list
 Id    Name                           State
----------------------------------------------------
 2     queensa                        running


[root@contrail132 images]# virsh domifaddr ${undercloud_name} | grep ipv4 | awk '{print $4}' | awk -F"/" '{print $1}'
192.168.122.171

[root@contrail132 images]# undercloud_ip=192.168.122.171

[root@contrail132 images]# ssh-copy-id ${undercloud_ip}

/usr/bin/ssh-copy-id: ERROR: failed to open ID file '/root/.pub': No such file or directory
        (to install the contents of '/root/.pub' anyway, look at the -f option)
```

Tip: There are certain environment variables that you will have to define each time you open a new ssh session to the BMS1 before getting into undrecloud VM. It is better to create a file under /root and copy-paste it before doing ssh to undercloud vm. 

```
[root@contrail132 ~]# pwd
/root

[root@contrail132 ~]# ls
anaconda-ks.cfg  br0.xml  env_variables  images

[root@contrail132 ~]# cat env_variables 
cloud_image=~/images/rhel-server-7.5-update-1-x86_64-kvm.qcow2
undercloud_name=queensa
undercloud_suffix=local
root_password=contrail
stack_password=contrail
export LIBGUESTFS_BACKEND=direct
undercloud_ip=`virsh domifaddr ${undercloud_name} | grep ipv4 | awk '{print $4}' | awk -F"/" '{print $1}'`
```

#### Now, get into undercloud VM

```
[root@contrail132 images]# ssh ${undercloud_ip}
password:contrail

[root@queensa ~]# undercloud_name=`hostname -s`
[root@queensa ~]# undercloud_suffix=`hostname -d`
[root@queensa ~]# hostnamectl set-hostname ${undercloud_name}.${undercloud_suffix}
[root@queensa ~]# hostnamectl set-hostname --transient ${undercloud_name}.${undercloud_suffix}

[root@queensa ~]# undercloud_ip=`ip addr sh dev eth0 | grep "inet " | awk '{print $2}' |awk -F"/" '{print $1}'`
[root@queensa ~]# echo $undercloud_ip
192.168.122.171
[root@queensa ~]# ifconfig
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.122.171  netmask 255.255.255.0  broadcast 192.168.122.255
        inet6 fe80::5054:ff:fe42:241c  prefixlen 64  scopeid 0x20<link>
        ether 52:54:00:42:24:1c  txqueuelen 1000  (Ethernet)
        RX packets 1702  bytes 131106 (128.0 KiB)
        RX errors 0  dropped 4  overruns 0  frame 0
        TX packets 736  bytes 88261 (86.1 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

eth1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        ether 52:54:00:e3:4e:9c  txqueuelen 1000  (Ethernet)
        RX packets 8  bytes 648 (648.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 6  bytes 416 (416.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 6  bytes 416 (416.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

[root@queensa ~]# echo ${undercloud_ip} ${undercloud_name}.${undercloud_suffix} ${undercloud_name} >> /etc/hosts
[root@queensa ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

192.168.122.171 queensa.local queensa
[root@queensa ~]# 

[root@queensa ~]# subscription-manager register --username ABCD --password EFGH
Registering to: subscription.rhsm.redhat.com:443/subscription
The system has been registered with ID: 29635d14-2f7d-4172-8b5f-d13f134b3d6a
The registered system name is: queensa.local

[root@queensa ~]# subscription-manager list --available --all --matches="*OpenStack*" | grep 8a85f99368b9397d01690f03af335fdf
Pool ID:             8a85f99368b9397d01690f03af335fdf

[root@queensa ~]# subscription-manager attach --pool=8a85f99368b9397d01690f03af335fdf
Successfully attached a subscription for: Red Hat OpenStack Platform, Self-Support (4 Sockets, NFR, Partner Only)
3 local certificates have been deleted.

[root@queensa ~]# subscription-manager repos --enable=rhel-7-server-rpms --enable=rhel-7-server-rh-common-rpms --enable=rhel-ha-for-rhel-7-server-rpms --enable=rhel-7-server-openstack-13-rpms --enable=rhel-7-server-extras-rpms

[root@queensa ~]# yum install -y python-tripleoclient tumx
<<<<Wait for the installation to finish>>>>

su - stack
cp /usr/share/instack-undercloud/undercloud.conf.sample ~/undercloud.conf

[stack@queensa ~]$ vi undercloud.conf

NOTE: Do not change anything in undercloud.conf if you do not intend to change the default network settings.
[stack@queensa ~]$
[stack@queensa ~]$
[stack@queensa ~]$ openstack undercloud install
2019-06-19 22:09:39,148 INFO: Logging to /home/stack/.instack/install-undercloud.log
2019-06-19 22:09:39,185 INFO: Checking for a FQDN hostname...
<<<<Long Messages>>>>



[stack@queensa ~]$ source stackrc

(undercloud) [stack@queensa ~]$ sudo iptables -A FORWARD -i br-ctlplane -o eth1 -j ACCEPT
(undercloud) [stack@queensa ~]$ sudo iptables -A FORWARD -i eth1 -o br-ctlplane -m state --state RELATED,ESTABLISHED -j ACCEPT
(undercloud) [stack@queensa ~]$ sudo iptables -t nat -A POSTROUTING -o eth1 -j MASQUERADE
(undercloud) [stack@queensa ~]$ undercloud_nameserver=8.8.8.8

(undercloud) [stack@queensa ~]$ openstack endpoint list
+----------------------------------+-----------+------------------+-------------------------+---------+-----------+-------------------------------------------------+
| ID                               | Region    | Service Name     | Service Type            | Enabled | Interface | URL                                             |
+----------------------------------+-----------+------------------+-------------------------+---------+-----------+-------------------------------------------------+
| 08e38660a75742749f76a16b8bd46583 | regionOne | keystone         | identity                | True    | public    | http://172.25.250.10:5000                       |
| 10d2d9f817164044aa56fc3d62541032 | regionOne | placement        | placement               | True    | public    | http://172.25.250.10:8778/placement             |
| 11011825b43341ca8cbfa285f95371cd | regionOne | zaqar            | messaging               | True    | internal  | http://172.25.250.10:8888                       |
| 11e66bd488f34db2b45189b35dddcf84 | regionOne | ironic           | baremetal               | True    | public    | http://172.25.250.10:6385                       |
| 1269a89cc9614a648956d8529447aebc | regionOne | heat-cfn         | cloudformation          | True    | public    | http://172.25.250.10:8000/v1/%(tenant_id)s      |
| 14c1dc41356f4ab5b4977fae8f3807db | regionOne | glance           | image                   | True    | admin     | http://172.25.250.10:9292                       |
| 23d1b92bec604f4f98f832f6e97f5198 | regionOne | zaqar            | messaging               | True    | public    | http://172.25.250.10:8888                       |
| 2403efe6810e4cc2bcf5d94de1ffbdb2 | regionOne | placement        | placement               | True    | admin     | http://172.25.250.10:8778/placement             |
| 2ca1e6d2237347b9b8887b09d8a6516d | regionOne | glance           | image                   | True    | internal  | http://172.25.250.10:9292                       |
| 3545c9442940409dbfb21e9d69ee7c06 | regionOne | nova             | compute                 | True    | admin     | http://172.25.250.10:8774/v2.1                  |
| 43d6ea7d4b124756be957802cd196252 | regionOne | mistral          | workflowv2              | True    | admin     | http://172.25.250.10:8989/v2                    |
| 46099bdbcad64f9ea561833fc5f0539a | regionOne | neutron          | network                 | True    | public    | http://172.25.250.10:9696                       |
| 68e99bf39a3a4608b53047f418e2c872 | regionOne | neutron          | network                 | True    | admin     | http://172.25.250.10:9696                       |
| 8283db50368a43d2bc8459c0ae077add | regionOne | zaqar-websocket  | messaging-websocket     | True    | public    | ws://172.25.250.10:9000                         |
| 84b0ecce7cd34758b7970a9262e36ecc | regionOne | heat             | orchestration           | True    | internal  | http://172.25.250.10:8004/v1/%(tenant_id)s      |
| 8cd4b2409cf146818a276eedd6f83802 | regionOne | heat             | orchestration           | True    | admin     | http://172.25.250.10:8004/v1/%(tenant_id)s      |
| 8e7db7e8b2c943579ce2061760927a48 | regionOne | keystone         | identity                | True    | internal  | http://172.25.250.10:5000                       |
| 8e94157c8114420092c3cd7b7e412997 | regionOne | nova             | compute                 | True    | internal  | http://172.25.250.10:8774/v2.1                  |
| 95751149e1da450babef33dd2f9f4dcc | regionOne | zaqar            | messaging               | True    | admin     | http://172.25.250.10:8888                       |
| 97fc697d1c3042e19861b691baa3c7a7 | regionOne | zaqar-websocket  | messaging-websocket     | True    | admin     | ws://172.25.250.10:9000                         |
| a2585ab19c96440696537a90ca29ad26 | regionOne | swift            | object-store            | True    | internal  | http://172.25.250.10:8080/v1/AUTH_%(tenant_id)s |
| a4051c200a4941acaacddd083e22e1f1 | regionOne | neutron          | network                 | True    | internal  | http://172.25.250.10:9696                       |
| acfc85e960504cd2859b315265583e25 | regionOne | placement        | placement               | True    | internal  | http://172.25.250.10:8778/placement             |
| b00f9324496e4cfa85635034954f0b00 | regionOne | ironic-inspector | baremetal-introspection | True    | public    | http://172.25.250.10:5050                       |
| b2570c49b4774272ae3bae075864d5cc | regionOne | nova             | compute                 | True    | public    | http://172.25.250.10:8774/v2.1                  |
| b5a87c62b08e417b88801403288eb040 | regionOne | ironic           | baremetal               | True    | internal  | http://172.25.250.10:6385                       |
| bdb8a21daf9c4619af22bb40af0135d7 | regionOne | ironic           | baremetal               | True    | admin     | http://172.25.250.10:6385                       |
| c2382bfc16ed47d09996c4754e3dfe3d | regionOne | glance           | image                   | True    | public    | http://172.25.250.10:9292                       |
| cc30ffb8cb3c440dbf58fae9931b1732 | regionOne | heat-cfn         | cloudformation          | True    | internal  | http://172.25.250.10:8000/v1/%(tenant_id)s      |
| cc98c191324b48c99a09aa14c4166c97 | regionOne | heat             | orchestration           | True    | public    | http://172.25.250.10:8004/v1/%(tenant_id)s      |
| d0f5db89ac404dbea51698681a8d0ef9 | regionOne | mistral          | workflowv2              | True    | internal  | http://172.25.250.10:8989/v2                    |
| d4e7dc835eef445d9917d3a783e48486 | regionOne | zaqar-websocket  | messaging-websocket     | True    | internal  | ws://172.25.250.10:9000                         |
| d590b355a1954f6895dcef532976934d | regionOne | mistral          | workflowv2              | True    | public    | http://172.25.250.10:8989/v2                    |
| df9e678ab0b14fa4844325bf7eb4317f | regionOne | swift            | object-store            | True    | admin     | http://172.25.250.10:8080                       |
| e518b347046a4324a31546f2fb1413c2 | regionOne | ironic-inspector | baremetal-introspection | True    | admin     | http://172.25.250.10:5050                       |
| e5619cf1320943ae8649f6ac14f41710 | regionOne | heat-cfn         | cloudformation          | True    | admin     | http://172.25.250.10:8000/v1/%(tenant_id)s      |
| eb062d290e9649e9917992e82b0c5e87 | regionOne | swift            | object-store            | True    | public    | http://172.25.250.10:8080/v1/AUTH_%(tenant_id)s |
| f37898b9873a46dba4536a5b096fd7d4 | regionOne | ironic-inspector | baremetal-introspection | True    | internal  | http://172.25.250.10:5050                       |
| f5f15260339e496f9b14dbf9c606e1a7 | regionOne | keystone         | identity                | True    | admin     | http://172.25.250.10:35357                      |
+----------------------------------+-----------+------------------+-------------------------+---------+-----------+-------------------------------------------------+


(undercloud) [stack@queensa ~]$  openstack subnet set `openstack subnet show ctlplane-subnet -c id -f value` --dns-nameserver ${undercloud_nameserver}
(undercloud) [stack@queensa ~]$ sudo ip link add name vlan720 link br-ctlplane type vlan id 720
(undercloud) [stack@queensa ~]$ sudo ip addr add 10.2.0.254/24 dev vlan720
(undercloud) [stack@queensa ~]$ sudo ip link set dev vlan720 up

```

#### Note: ifconfig output should like this showing vlan720 interface which will have the same mac as br-ctlplane/eth1

```
(undercloud) [stack@queensa ~]$ ifconfig -a
br-ctlplane: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.24.1  netmask 255.255.255.0  broadcast 192.168.24.255
        inet6 fe80::5054:ff:fee4:5883  prefixlen 64  scopeid 0x20<link>
        ether 52:54:00:e4:58:83  txqueuelen 1000  (Ethernet)
        RX packets 2  bytes 152 (152.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 19  bytes 1318 (1.2 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

br-int: flags=4098<BROADCAST,MULTICAST>  mtu 1500
        ether c2:dc:ad:cf:47:41  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 5  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

docker0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 172.17.0.1  netmask 255.255.0.0  broadcast 0.0.0.0
        ether 02:42:00:dc:38:95  txqueuelen 0  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.122.174  netmask 255.255.255.0  broadcast 192.168.122.255
        inet6 fe80::5054:ff:feb2:aaf1  prefixlen 64  scopeid 0x20<link>
        ether 52:54:00:b2:aa:f1  txqueuelen 1000  (Ethernet)
        RX packets 281070  bytes 704066224 (671.4 MiB)
        RX errors 0  dropped 2  overruns 0  frame 0
        TX packets 233618  bytes 23765765 (22.6 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

eth1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet6 fe80::5054:ff:fee4:5883  prefixlen 64  scopeid 0x20<link>
        ether 52:54:00:e4:58:83  txqueuelen 1000  (Ethernet)
        RX packets 8  bytes 648 (648.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 17  bytes 1374 (1.3 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 220990  bytes 102560339 (97.8 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 220990  bytes 102560339 (97.8 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

ovs-system: flags=4098<BROADCAST,MULTICAST>  mtu 1500
        ether 3a:15:e6:d8:ff:26  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

vlan720: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.2.0.254  netmask 255.255.255.0  broadcast 0.0.0.0
        inet6 fe80::5054:ff:fee4:5883  prefixlen 64  scopeid 0x20<link>
        ether 52:54:00:e4:58:83  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 5  bytes 418 (418.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0


(undercloud) [stack@queensa ~]$ mkdir images
(undercloud) [stack@queensa ~]$ cd images/

(undercloud) [stack@queensa images]$ sudo yum install -y rhosp-director-images rhosp-director-images-ipa
Loaded plugins: product-id, search-disabled-repos, subscription-manager

<<<WAit for it to finish>>>

(undercloud) [stack@queensa images]$ for i in /usr/share/rhosp-director-images/overcloud-full-latest-13.0.tar /usr/share/rhosp-director-images/ironic-python-agent-latest-13.0.tar ; do tar -xvf $i; done
overcloud-full.qcow2
overcloud-full.initrd
overcloud-full.vmlinuz
overcloud-full-rpm.manifest
overcloud-full-signature.manifest
ironic-python-agent.initramfs
ironic-python-agent.kernel
(undercloud) [stack@queensa images]$ 

(undercloud) [stack@queensa ~]$ openstack overcloud image upload --image-path /home/stack/images/
Image "overcloud-full-vmlinuz" was uploaded.
+--------------------------------------+------------------------+-------------+---------+--------+
|                  ID                  |          Name          | Disk Format |   Size  | Status |
+--------------------------------------+------------------------+-------------+---------+--------+
| 1ab3631b-8667-40a5-9266-9130d1348f5e | overcloud-full-vmlinuz |     aki     | 6644016 | active |
+--------------------------------------+------------------------+-------------+---------+--------+
Image "overcloud-full-initrd" was uploaded.
+--------------------------------------+-----------------------+-------------+----------+--------+
|                  ID                  |          Name         | Disk Format |   Size   | Status |
+--------------------------------------+-----------------------+-------------+----------+--------+
| 167484d7-2700-485b-9e4c-b7eb8946e9b9 | overcloud-full-initrd |     ari     | 62512906 | active |
+--------------------------------------+-----------------------+-------------+----------+--------+
Image "overcloud-full" was uploaded.
+--------------------------------------+----------------+-------------+------------+--------+
|                  ID                  |      Name      | Disk Format |    Size    | Status |
+--------------------------------------+----------------+-------------+------------+--------+
| 9c8f1dcc-7687-458c-9194-374e78120fdb | overcloud-full |    qcow2    | 1357381632 | active |
+--------------------------------------+----------------+-------------+------------+--------+
Image "bm-deploy-kernel" was uploaded.
+--------------------------------------+------------------+-------------+---------+--------+
|                  ID                  |       Name       | Disk Format |   Size  | Status |
+--------------------------------------+------------------+-------------+---------+--------+
| 36921325-a9c1-4904-9f81-8dc0c2fa68cc | bm-deploy-kernel |     aki     | 6644016 | active |
+--------------------------------------+------------------+-------------+---------+--------+
Image "bm-deploy-ramdisk" was uploaded.
+--------------------------------------+-------------------+-------------+-----------+--------+
|                  ID                  |        Name       | Disk Format |    Size   | Status |
+--------------------------------------+-------------------+-------------+-----------+--------+
| ac4169af-6338-4595-b8be-e8621451e1eb | bm-deploy-ramdisk |     ari     | 420737911 | active |
+--------------------------------------+-------------------+-------------+-----------+--------+

(undercloud) [stack@queensa ~]$ openstack image list
+--------------------------------------+------------------------+--------+
| ID                                   | Name                   | Status |
+--------------------------------------+------------------------+--------+
| 36921325-a9c1-4904-9f81-8dc0c2fa68cc | bm-deploy-kernel       | active |
| ac4169af-6338-4595-b8be-e8621451e1eb | bm-deploy-ramdisk      | active |
| 9c8f1dcc-7687-458c-9194-374e78120fdb | overcloud-full         | active |
| 167484d7-2700-485b-9e4c-b7eb8946e9b9 | overcloud-full-initrd  | active |
| 1ab3631b-8667-40a5-9266-9130d1348f5e | overcloud-full-vmlinuz | active |
+--------------------------------------+------------------------+--------+

(undercloud) [stack@queensa ~]$ cd /httpboot/
<<<<< NOTE: Execute the commands from /home/stack >>>>

(undercloud) [stack@queensa httpboot]$ sudo cp -r /usr/share/openstack-tripleo-heat-templates/ ~/tripleo-heat-templates

(undercloud) [stack@queensa httpboot]$ sudo git clone https://github.com/juniper/contrail-tripleo-heat-templates -b stable/queens
Cloning into 'contrail-tripleo-heat-templates'...
remote: Enumerating objects: 26, done.
remote: Counting objects: 100% (26/26), done.
remote: Compressing objects: 100% (16/16), done.
remote: Total 5101 (delta 10), reused 16 (delta 7), pack-reused 5075
Receiving objects: 100% (5101/5101), 31.35 MiB | 1.86 MiB/s, done.
Resolving deltas: 100% (2852/2852), done.
(undercloud) [stack@queensa httpboot]$ ls -lrt
total 417388
-rw-r--r--.  1 ironic-inspector ironic-inspector       473 Jun 18 19:09 inspector.ipxe
-rw-r--r--.  1 ironic           ironic                 758 Jun 18 19:15 boot.ipxe
-rwxr-xr-x.  1 root             root               6644016 Jun 18 20:48 agent.kernel
-rw-r--r--.  1 root             root             420737911 Jun 18 20:48 agent.ramdisk
drwxr-xr-x. 17 root             root                  4096 Jun 18 20:49 tripleo-heat-templates
drwxr-xr-x. 11 root             root                  4096 Jun 18 20:50 contrail-tripleo-heat-templates
(undercloud) [stack@queensa httpboot]$ sudo cp -r contrail-tripleo-heat-templates/* ~/tripleo-heat-templates/

(undercloud) [stack@queensa httpboot]$ cd tripleo-heat-templates/
(undercloud) [stack@queensa tripleo-heat-templates]$ ls -lrt
total 360
-rw-r--r--.  1 root root 29116 Jun 19 22:48 capabilities-map.yaml
-rw-r--r--.  1 root root   579 Jun 19 22:48 bootstrap-config.yaml
-rw-r--r--.  1 root root  1715 Jun 19 22:48 all-nodes-validation.yaml
-rw-r--r--.  1 root root   677 Jun 19 22:48 default_passwords.yaml
-rw-r--r--.  1 root root  1525 Jun 19 22:48 config-download-structured.yaml
-rw-r--r--.  1 root root  1523 Jun 19 22:48 config-download-software.yaml
drwxr-xr-x.  2 root root   101 Jun 19 22:48 common
drwxr-xr-x.  6 root root    90 Jun 19 22:48 ci
drwxr-xr-x.  3 root root  4096 Jun 19 22:48 deployed-server
drwxr-xr-x.  3 root root   144 Jun 19 22:48 docker
drwxr-xr-x.  3 root root  4096 Jun 19 22:48 docker_config_scripts
drwxr-xr-x.  9 root root   129 Jun 19 22:48 extraconfig
-rw-r--r--.  1 root root  1935 Jun 19 22:48 net-config-undercloud.j2.yaml
-rw-r--r--.  1 root root  2141 Jun 19 22:48 net-config-static.j2.yaml
-rw-r--r--.  1 root root  2402 Jun 19 22:48 net-config-static-bridge-with-external-dhcp.j2.yaml
-rw-r--r--.  1 root root  2393 Jun 19 22:48 net-config-static-bridge.j2.yaml
-rw-r--r--.  1 root root   739 Jun 19 22:48 net-config-noop.j2.yaml
-rw-r--r--.  1 root root  1885 Jun 19 22:48 net-config-linux-bridge.j2.yaml
-rw-r--r--.  1 root root  1141 Jun 19 22:48 net-config-bridge.j2.yaml
-rw-r--r--.  1 root root  1772 Jun 19 22:48 net-config-bond.j2.yaml
-rw-r--r--.  1 root root   220 Jun 19 22:48 j2_excludes.yaml
-rw-r--r--.  1 root root   972 Jun 19 22:48 hosts-config.yaml
drwxr-xr-x.  2 root root    68 Jun 19 22:48 plan-samples
-rw-r--r--.  1 root root   233 Jun 19 22:48 plan-environment.yaml
-rw-r--r--.  1 root root 21344 Jun 19 22:48 overcloud-resource-registry-puppet.j2.yaml
-rw-r--r--.  1 root root 37993 Jun 19 22:48 overcloud.j2.yaml
-rw-r--r--.  1 root root  5148 Jun 19 22:48 network_data.yaml
-rw-r--r--.  1 root root  5233 Jun 19 22:48 network_data_ganesha.yaml
drwxr-xr-x.  6 root root   203 Jun 19 22:48 network
drwxr-xr-x.  5 root root   171 Jun 19 22:48 puppet
drwxr-xr-x.  2 root root    29 Jun 19 22:48 scripts
-rw-r--r--.  1 root root 15708 Jun 19 22:48 roles_data.yaml
-rw-r--r--.  1 root root  3494 Jun 19 22:48 roles_data_undercloud.yaml
drwxr-xr-x.  2 root root    26 Jun 19 22:48 validation-scripts
-rw-r--r--.  1 root root 25201 Jun 19 22:50 dev_notes.md
-rwxr-xr-x.  1 root root   531 Jun 19 22:50 create_stack_2.sh
-rw-r--r--.  1 root root  6922 Jun 19 22:50 blueprint_ospd.md
drwxr-xr-x. 15 root root  8192 Jun 19 22:50 environments
drwxr-xr-x.  2 root root  4096 Jun 19 22:50 docu
drwxr-xr-x.  3 root root   246 Jun 19 22:50 firstboot
-rw-r--r--.  1 root root 11358 Jun 19 22:50 LICENSE
drwxr-xr-x.  3 root root  4096 Jun 19 22:50 tools
-rw-r--r--.  1 root root 22032 Jun 19 22:50 roles_data_contrail_ffu.yaml
-rw-r--r--.  1 root root 18487 Jun 19 22:50 roles_data_contrail_aio.yaml
drwxr-xr-x.  2 root root  4096 Jun 19 22:50 roles
-rw-r--r--.  1 root root 30152 Jun 19 22:50 README.md
-rwxr-xr-x.  1 root root  3015 Jun 19 22:50 upload_containers.sh
(undercloud) [stack@queensa tripleo-heat-templates]$


(undercloud) [stack@queensa httpboot]$ exit
logout

[root@queensa ~]# newgrp docker

[root@queensa ~]# exit
exit

[root@queensa ~]# su - stack
Last login: Tue Jun 18 20:25:17 EDT 2019 on pts/1

[stack@queensa ~]$ source stackrc 
(undercloud) [stack@queensa ~]$ 


(undercloud) [stack@queensa ~]$ openstack overcloud container image prepare \
 --push-destination=192.168.24.1:8787  \
 --tag-from-label {version}-{release} \
 --output-images-file ~/local_registry_images.yaml  \
 --namespace=registry.access.redhat.com/rhosp13  \
 --prefix=openstack-  \
 --tag-from-label {version}-{release}  \
 --output-env-file ~/overcloud_images.yaml
container_images:
- imagename: registry.access.redhat.com/rhosp13/openstack-aodh-api:13.0-72.1557945120
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-aodh-evaluator:13.0-72.1557945147
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-aodh-listener:13.0-71.1557945109
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-aodh-notifier:13.0-72.1557945115
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-ceilometer-central:13.0-69.1560457048
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-ceilometer-compute:13.0-71.1560457048
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-ceilometer-notification:13.0-71.1557945132
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-cinder-api:13.0-74.1557945121
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-cinder-scheduler:13.0-76.1557945146
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-cinder-volume:13.0-74.1560457048
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-cron:13.0-78.1557945085
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-glance-api:13.0-74.1557945143
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-gnocchi-api:13.0-72.1557945124
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-gnocchi-metricd:13.0-73.1557945144
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-gnocchi-statsd:13.0-72.1557945126
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-haproxy:13.0-75.1557945081
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-heat-api-cfn:13.0-70.1557945148
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-heat-api:13.0-71.1557945130
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-heat-engine:13.0-69.1557945144
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-horizon:13.0-71.1557945103
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-iscsid:13.0-70.1557945066
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-keystone:13.0-70.1557945117
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-mariadb:13.0-73.1557945076
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-memcached:13.0-72.1557945065
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-neutron-dhcp-agent:13.0-81.1557945140
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-neutron-l3-agent:13.0-79.1557945152
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-neutron-metadata-agent:13.0-82.1557945123
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-neutron-openvswitch-agent:13.0-80.1557945131
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-neutron-server:13.0-79.1557945105
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-nova-api:13.0-80.1557945147
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-nova-compute:13.0-87.1560797438
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-nova-conductor:13.0-78.1557945135
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-nova-consoleauth:13.0-78.1557945113
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-nova-libvirt:13.0-90.1560798890
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-nova-novncproxy:13.0-81.1557945143
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-nova-placement-api:13.0-79.1557945116
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-nova-scheduler:13.0-80.1557945109
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-panko-api:13.0-72.1557945106
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-rabbitmq:13.0-74.1557945067
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-redis:13.0-75.1557945106
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-swift-account:13.0-70.1557945153
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-swift-container:13.0-73.1557945124
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-swift-object:13.0-70.1557945141
  push_destination: 192.168.24.1:8787
- imagename: registry.access.redhat.com/rhosp13/openstack-swift-proxy-server:13.0-72.1557945145
  push_destination: 192.168.24.1:8787
(undercloud) [stack@queensa ~]$

(undercloud) [stack@queensa ~]$ openstack overcloud container image upload --config-file ~/local_registry_images.yaml

```

Note: The completion of this command takes a long time as the images are getting uploaded to docker local registry. 
Run a watch on `docker images | wc -l` by ssh to the undercloud_vm and monitor the progress.
It takes 30-60 minutes for the above command to complete. 

```
[stack@queensa tripleo-heat-templates]$ cd ~/tripleo-heat-templates/tools/contrail/

[stack@queensa tmp]$ curl -s https://Username:Passwordf@hub.juniper.net/v2/contrail/contrail-external-zookeeper/tags/list | jq .tags
[
  "5.0.0-0.40-ocata",
  "5.0.0-0.40",
  "5.0.1-0.214-ocata",
  "5.0.1-0.214-queens",
  "5.0.1-0.214-rhel-queens",
  "5.0.1-0.214",
  "5.0.2-0.360-ocata",
  "5.0.2-0.360-queens",
  "5.0.2-0.360-rhel-queens",
  "5.0.2-0.360",
  "5.0.3-0.493-ocata",
  "5.0.3-0.493-queens",
  "5.0.3-0.493-rhel-queens",
  "5.0.3-0.493",
  "5.1.0-0.38-ocata",
  "5.1.0-0.38-queens",
  "5.1.0-0.38-rhel-queens",
  "5.1.0-0.38-rocky",
  "5.1.0-0.38"
]

```
Note: Use a tag from the above to generate /tmp/contrail_container

```
(undercloud) [stack@queensa ~]$ cd /home/stack/tripleo-heat-templates/tools/contrail
(undercloud) [stack@queensa contrail]$  ./import_contrail_container.sh -f /tmp/contrail_container -r hub.juniper.net/contrail -u username -p password -t 5.1.0-0.38-rhel-queens
Login Succeeded
Written /tmp/contrail_container
Upload with:
openstack overcloud container image upload --config-file /tmp/contrail_container

```

## Important Bug here

NOTE: THERE IS A BUG WHICH ADDS THE BELOW LINE (STUNNEL IMAGE) TO /tmp/contrail_container 
- imagename: hub.juniper.net/contrail/contrail-external-stunnel:5.1.0-0.38-rhel-queens
  push_destination: 192.168.24.1:8787

image upload used to fail with stunnel not found error. I was asked to remove the line from /tmp/contrail_container before running the following command:
openstack overcloud container image upload --config-file /tmp/contrail_container

```
(undercloud) [stack@queensa contrail]$ openstack overcloud container image upload --config-file /tmp/contrail_container

(undercloud) [stack@queensa contrail]$ curl 192.168.24.1:8787/v2/_catalog

{"repositories":["contrail/contrail-analytics-alarm-gen","contrail/contrail-analytics-api","contrail/contrail-analytics-collector","contrail/contrail-analytics-query-engine","contrail/contrail-analytics-snmp-collector","contrail/contrail-analytics-snmp-topology","contrail/contrail-controller-config-api","contrail/contrail-controller-config-devicemgr","contrail/contrail-controller-config-schema","contrail/contrail-controller-config-svcmonitor","contrail/contrail-controller-control-control","contrail/contrail-controller-control-dns","contrail/contrail-controller-control-named","contrail/contrail-controller-webui-job","contrail/contrail-controller-webui-web","contrail/contrail-external-cassandra","contrail/contrail-external-kafka","contrail/contrail-external-rabbitmq","contrail/contrail-external-redis","contrail/contrail-external-zookeeper","contrail/contrail-node-init","contrail/contrail-nodemgr","contrail/contrail-openstack-compute-init","contrail/contrail-openstack-heat-init","contrail/contrail-openstack-neutron-init","contrail/contrail-status","contrail/contrail-vrouter-agent","contrail/contrail-vrouter-agent-dpdk","contrail/contrail-vrouter-kernel-init","contrail/contrail-vrouter-kernel-init-dpdk","rhosp13/openstack-aodh-api","rhosp13/openstack-aodh-evaluator","rhosp13/openstack-aodh-listener","rhosp13/openstack-aodh-notifier","rhosp13/openstack-ceilometer-central","rhosp13/openstack-ceilometer-compute","rhosp13/openstack-ceilometer-notification","rhosp13/openstack-cinder-api","rhosp13/openstack-cinder-scheduler","rhosp13/openstack-cinder-volume","rhosp13/openstack-cron","rhosp13/openstack-glance-api","rhosp13/openstack-gnocchi-api","rhosp13/openstack-gnocchi-metricd","rhosp13/openstack-gnocchi-statsd","rhosp13/openstack-haproxy","rhosp13/openstack-heat-api","rhosp13/openstack-heat-api-cfn","rhosp13/openstack-heat-engine","rhosp13/openstack-horizon","rhosp13/openstack-iscsid","rhosp13/openstack-keystone","rhosp13/openstack-mariadb","rhosp13/openstack-memcached","rhosp13/openstack-neutron-dhcp-agent","rhosp13/openstack-neutron-l3-agent","rhosp13/openstack-neutron-metadata-agent","rhosp13/openstack-neutron-openvswitch-agent","rhosp13/openstack-neutron-server","rhosp13/openstack-nova-api","rhosp13/openstack-nova-compute","rhosp13/openstack-nova-conductor","rhosp13/openstack-nova-consoleauth","rhosp13/openstack-nova-libvirt","rhosp13/openstack-nova-novncproxy","rhosp13/openstack-nova-placement-api","rhosp13/openstack-nova-scheduler","rhosp13/openstack-panko-api","rhosp13/openstack-rabbitmq","rhosp13/openstack-redis","rhosp13/openstack-swift-account","rhosp13/openstack-swift-container","rhosp13/openstack-swift-object","rhosp13/openstack-swift-proxy-server"]}

(undercloud) [stack@queensa contrail]$ curl http://192.168.24.1:8787/v2/contrail-external-rabbitmq/tags/list

{"errors":[{"code":"NAME_UNKNOWN","message":"repository name not known to registry","detail":{"name":"contrail-external-rabbitmq"}}]}

```

### Now, it is time to configure the Openstack controller and contrail controllers. This is BMS2 (10.204.74.133) and BMS3 (10.204.74.134) in the topology.

ssh to 10.204.74.133 and 10.204.74.134 and install the packages

```
subscription-manager register --username ABCD --password EFGH
subscription-manager attach --pool=8a85f99368b9397d01690f03a3ac5fbd
subscription-manager attach --pool=8a85f99368b9397d01690f03af335fdf
sudo subscription-manager repos --enable=rhel-7-fast-datapath-rpms
yum install -y libguestfs libguestfs-tools openvswitch virt-install kvm libvirt libvirt-python python-virtualbmc python-virtinst
yum install -y opevswitch
yum install -y net-tools
yum install -y https://www.rdoproject.org/repos/rdo-release.rpm
yum install yum install python2-virtualbmc

```

### Start libvirtd & ovs on both BMS2 and BMS3
 
```
systemctl start libvirtd
systemctl start openvswitch

```
 
### Create virtual switches on each controller BMS
 
```
ovs-vsctl add-br br0
ovs-vsctl add-br br1
ovs-vsctl add-port br0 eno4
ovs-vsctl add-port br1 ens785f0
cat << EOF > br0.xml
<network>
  <name>br0</name>
  <forward mode='bridge'/>
  <bridge name='br0'/>
  <virtualport type='openvswitch'/>
  <portgroup name='overcloud'>
    <vlan trunk='yes'>
      <tag id='700' nativeMode='untagged'/>
      <tag id='710'/>
      <tag id='720'/>
      <tag id='730'/>
      <tag id='740'/>
      <tag id='750'/>
    </vlan>
  </portgroup>
</network>
EOF
cat << EOF > br1.xml
<network>
  <name>br1</name>
  <forward mode='bridge'/>
  <bridge name='br1'/>
  <virtualport type='openvswitch'/>
</network>
EOF
virsh net-define br0.xml
virsh net-start br0
virsh net-autostart br0
virsh net-define br1.xml
virsh net-start br1
virsh net-autostart br1

```

Note:
BMS2 in the topology 10.219.106.133/10.204.74.133 will host 3 openstack VMs for HA
BMS3 in the topology 10.219.106.134/10.204.74.134 will host 3 contrail-control/config VMs for HA

### On 10.204.74.133/BMS2 (openstack BMS), run the below shell script for creation of 3 VMs.

```

[root@contrail133 ~]# cat createOpenstackVM.sh 
#!/usr/bin/bash
num=1
ip=10.204.74.133
libvirt_images=/home/libvirt_images
mkdir ${libvirt_images}
root_password=contrail
ipmi_port_control=$((16250+2*$num))
rm -f ironic_list
for i in control
do
    qemu-img create -f qcow2 ${libvirt_images}/${i}_${num}.qcow2 120G
    virt-install --name ${i}_$num --disk ${libvirt_images}/${i}_${num}.qcow2 --vcpus=16 --ram=32768 --network network=br0,model=virtio,portgroup=overcloud --network network=br1,model=virtio --virt-type kvm --cpu host --import --os-variant rhel7 --serial pty --console pty,target_type=virtio --print-xml > ${i}_${num}.xml
    virsh define ${i}_${num}.xml
done
vbmc add control_${num} --port ${ipmi_port_control} --username ADMIN --password ADMIN
vbmc start control_${num} > /dev/null
for i in control
do
 prov_mac=`virsh domiflist ${i}_${num}|grep br0 |awk '{print $5}'`
 port=`vbmc show ${i}_${num}| grep port|awk '{print $4}'`
 echo ${prov_mac} ${i}_${num} ${ip} ${i} ${port} >> ironic_list
done
 
num=2
ipmi_port_control=$((16250+2*$num))
for i in control
do
    qemu-img create -f qcow2 ${libvirt_images}/${i}_${num}.qcow2 120G
    virt-install --name ${i}_$num --disk ${libvirt_images}/${i}_${num}.qcow2 --vcpus=16 --ram=32768 --network network=br0,model=virtio,portgroup=overcloud --network network=br1,model=virtio --virt-type kvm --cpu host --import --os-variant rhel7 --serial pty --console pty,target_type=virtio --print-xml > ${i}_${num}.xml
    virsh define ${i}_${num}.xml
done
vbmc add control_${num} --port ${ipmi_port_control} --username ADMIN --password ADMIN
vbmc start control_${num} > /dev/null
for i in control
do
 prov_mac=`virsh domiflist ${i}_${num}|grep br0 |awk '{print $5}'`
 port=`vbmc show ${i}_${num}| grep port|awk '{print $4}'`
 echo ${prov_mac} ${i}_${num} ${ip} ${i} ${port} >> ironic_list
done
 
num=3
ipmi_port_control=$((16250+2*$num))
for i in control
do
    qemu-img create -f qcow2 ${libvirt_images}/${i}_${num}.qcow2 120G
    virt-install --name ${i}_$num --disk ${libvirt_images}/${i}_${num}.qcow2 --vcpus=16 --ram=32768 --network network=br0,model=virtio,portgroup=overcloud --network network=br1,model=virtio --virt-type kvm --cpu host --import --os-variant rhel7 --serial pty --console pty,target_type=virtio --print-xml > ${i}_${num}.xml
    virsh define ${i}_${num}.xml
done
vbmc add control_${num} --port ${ipmi_port_control} --username ADMIN --password ADMIN
vbmc start control_${num} > /dev/null
for i in control
do
 prov_mac=`virsh domiflist ${i}_${num}|grep br0 |awk '{print $5}'`
 port=`vbmc show ${i}_${num}| grep port|awk '{print $4}'`
 echo ${prov_mac} ${i}_${num} ${ip} ${i} ${port} >> ironic_list
done

```

### On 10.204.74.134/BMS3 (contrail-controller BMS), run the below script for creation of 3 VMs.

```
[root@contrail134 ~]# cat createContrailControlVM.sh 
#!/usr/bin/bash
set -x
num=1
ip=10.204.74.134
libvirt_images=/home/libvirt_images
mkdir ${libvirt_images}
root_password=contrail
ipmi_port_controller=$((16240+2*$num))
rm -f ironic_list
for i in contrail-controller
do
    qemu-img create -f qcow2 ${libvirt_images}/${i}_${num}.qcow2 120G
    virt-install --name ${i}_$num --disk ${libvirt_images}/${i}_${num}.qcow2 --vcpus=16 --ram=32768 --network network=br0,model=virtio,portgroup=overcloud --network network=br1,model=virtio --virt-type kvm --cpu host --import --os-variant rhel7 --serial pty --console pty,target_type=virtio --print-xml > ${i}_${num}.xml
    virsh define ${i}_${num}.xml
done
vbmc add contrail-controller_${num} --port ${ipmi_port_controller} --username ADMIN --password ADMIN
vbmc start contrail-controller_${num} > /dev/null
for i in contrail-controller
do
 prov_mac=`virsh domiflist ${i}_${num}|grep br0 |awk '{print $5}'`
 port=`vbmc show ${i}_${num}| grep port|awk '{print $4}'`
 echo ${prov_mac} ${i}_${num} ${ip} ${i} ${port} >> ironic_list
done
 
num=2
ipmi_port_controller=$((16240+2*$num))
for i in contrail-controller
do
    qemu-img create -f qcow2 ${libvirt_images}/${i}_${num}.qcow2 120G
    virt-install --name ${i}_$num --disk ${libvirt_images}/${i}_${num}.qcow2 --vcpus=16 --ram=32768 --network network=br0,model=virtio,portgroup=overcloud --network network=br1,model=virtio --virt-type kvm --cpu host --import --os-variant rhel7 --serial pty --console pty,target_type=virtio --print-xml > ${i}_${num}.xml
    virsh define ${i}_${num}.xml
done
vbmc add contrail-controller_${num} --port ${ipmi_port_controller} --username ADMIN --password ADMIN
vbmc start contrail-controller_${num} > /dev/null
for i in contrail-controller
do
 prov_mac=`virsh domiflist ${i}_${num}|grep br0 |awk '{print $5}'`
 port=`vbmc show ${i}_${num}| grep port|awk '{print $4}'`
 echo ${prov_mac} ${i}_${num} ${ip} ${i} ${port} >> ironic_list
done
 
num=3
ipmi_port_controller=$((16240+2*$num))
for i in contrail-controller
do
    qemu-img create -f qcow2 ${libvirt_images}/${i}_${num}.qcow2 120G
    virt-install --name ${i}_$num --disk ${libvirt_images}/${i}_${num}.qcow2 --vcpus=16 --ram=32768 --network network=br0,model=virtio,portgroup=overcloud --network network=br1,model=virtio --virt-type kvm --cpu host --import --os-variant rhel7 --serial pty --console pty,target_type=virtio --print-xml > ${i}_${num}.xml
    virsh define ${i}_${num}.xml
done
vbmc add contrail-controller_${num} --port ${ipmi_port_controller} --username ADMIN --password ADMIN
vbmc start contrail-controller_${num} > /dev/null
for i in contrail-controller
do
 prov_mac=`virsh domiflist ${i}_${num}|grep br0 |awk '{print $5}'`
 port=`vbmc show ${i}_${num}| grep port|awk '{print $4}'`
 echo ${prov_mac} ${i}_${num} ${ip} ${i} ${port} >> ironic_list
done

```

### Once the above scripts are run, examine the ironic_list that is created.

### On 10.204.74.133/BMS2

```
[root@contrail133 ~]# cat ironic_list 
52:54:00:96:eb:1d control_1 10.204.74.133 control 16252
52:54:00:36:f4:e9 control_2 10.204.74.133 control 16254
52:54:00:b6:d1:45 control_3 10.204.74.133 control 16256
```

### On 10.204.74.134/BMS3

```
[root@contrail134 ~]# cat ironic_list 
52:54:00:32:8d:c1 contrail-controller_1 10.204.74.134 contrail-controller 16242
52:54:00:1f:45:dc contrail-controller_2 10.204.74.134 contrail-controller 16244
52:54:00:b8:cd:77 contrail-controller_3 10.204.74.134 contrail-controller 16246
```

### ironic_list for computes 10.219.106.135 and 10.219.106.136 should be manually populated like this:

```
a4:bf:01:5c:49:8a contrail135 10.219.106.135 compute-dpdk 623
a4:bf:01:5c:4b:2e contrail136 10.219.106.136 compute-dpdk 623

```

Note: The IP address is the BMC IP address above. The role should be compute for kernel-vrouter and compute-dpdk for dpdk-vrouters. Also, the Mac address are eno3 Mac address from both computes. It is important to remember that eno3 on both computes are used for provisioning (orange link in topology)

### Now, two ironic_list files need to be compiled in the undercloud_vm. One by name ironic_list_1 that will have details of all 6 VMs (3 openstack VMs and 3 contrail control VMs) and another one by name ironic_list that will have details of DPDK Compute nodes.

NOTE: IMPORTANT LESSON LEARNT HERE. THE USERNAME AND PASSWORD FOR CONTRAIL/OPENSTACK NODES ARE ADMIN/ADMIN. THESE ARE BASICALLY 3 OPENSTACK-CONTROLLER VMS AND 3 CONTRAIL CONTROLLER VMS SITTING ON 10.204.74.133 AND 10.204.74.134 RESPECTIVELY. 

ALSO FOR THE COMPUTE NODES IN THE TOPOLOGY - THE BMC USERNAME AND PASSWORD SHOULD BE USED. 

THEREFORE, have 2 files. i.e ironic_list and ironic_list_1.

MAKE SURE THAT VIRSH LIST ON BOTH SERVERS 10.204.74.133 AND 10.204.74.134 ARE REPORTING ALL VMS TO BE RUNNING. IF IT IS SHUT OFF, THIS WILL FAIL. 

Now, on the undercloud VM, this is how the file should look:

```

[stack@queensa ~]$ cat ironic_list
a4:bf:01:5c:49:8a contrail135 10.219.106.135 compute-dpdk 623
a4:bf:01:5c:4b:2e contrail136 10.219.106.136 compute-dpdk 623

[stack@queensa ~]$ cat ironic_list_1 
52:54:00:96:eb:1d control_1 10.204.74.133 control 16252
52:54:00:36:f4:e9 control_2 10.204.74.133 control 16254
52:54:00:b6:d1:45 control_3 10.204.74.133 control 16256
52:54:00:32:8d:c1 contrail-controller_1 10.204.74.134 contrail-controller 16242
52:54:00:1f:45:dc contrail-controller_2 10.204.74.134 contrail-controller 16244
52:54:00:b8:cd:77 contrail-controller_3 10.204.74.134 contrail-controller 16246

```

Note: The MAC address of dpdk-computes are eno3 MAC addresses which is orange link in the topology. 

### Now, start the below procedure for ironic_list_1 which covers openstack and contrail nodes. 

```

(undercloud) [stack@queensa ~]$ ipmi_password=ADMIN
(undercloud) [stack@queensa ~]$ ipmi_user=ADMIN
(undercloud) [stack@queensa ~]$

(undercloud) [stack@queensa ~]$ while IFS= read -r line; do
  mac=`echo $line|awk '{print $1}'`
  name=`echo $line|awk '{print $2}'`
  kvm_ip=`echo $line|awk '{print $3}'`
  profile=`echo $line|awk '{print $4}'`
  ipmi_port=`echo $line|awk '{print $5}'`
  uuid=`openstack baremetal node create --driver ipmi \
                                         --property cpus=4 \
                                         --property memory_mb=16348 \
                                         --property local_gb=100 \
                                         --property cpu_arch=x86_64 \
                                         --driver-info ipmi_username=${ipmi_user}  \
                                         --driver-info ipmi_address=${kvm_ip} \
                                         --driver-info ipmi_password=${ipmi_password} \
                                         --driver-info ipmi_port=${ipmi_port} \
                                         --name=${name} \
                                         --property capabilities=profile:${profile},boot_option:local \
                                         -c uuid -f value`
   openstack baremetal port create --node ${uuid} ${mac}
 done < <(cat ironic_list_1)
+-----------------------+--------------------------------------+
| Field                 | Value                                |
+-----------------------+--------------------------------------+
| address               | 52:54:00:96:eb:1d                    |
| created_at            | 2019-06-25T20:28:28+00:00            |
| extra                 | {}                                   |
| internal_info         | {}                                   |
| local_link_connection | {}                                   |
| node_uuid             | d5319829-72f0-4a57-bf24-9a446a2923e3 |
| physical_network      | None                                 |
| portgroup_uuid        | None                                 |
| pxe_enabled           | True                                 |
| updated_at            | None                                 |
| uuid                  | fab19c57-cc5c-4050-bc0e-d3a18644ddfc |
+-----------------------+--------------------------------------+
+-----------------------+--------------------------------------+
| Field                 | Value                                |
+-----------------------+--------------------------------------+
| address               | 52:54:00:36:f4:e9                    |
| created_at            | 2019-06-25T20:28:32+00:00            |
| extra                 | {}                                   |
| internal_info         | {}                                   |
| local_link_connection | {}                                   |
| node_uuid             | e7d6198c-3244-4168-8ee4-d8424f7dc9fa |
| physical_network      | None                                 |
| portgroup_uuid        | None                                 |
| pxe_enabled           | True                                 |
| updated_at            | None                                 |
| uuid                  | 847e0b87-7f5f-419e-8220-37d75ec7b2f4 |
+-----------------------+--------------------------------------+
+-----------------------+--------------------------------------+
| Field                 | Value                                |
+-----------------------+--------------------------------------+
| address               | 52:54:00:b6:d1:45                    |
| created_at            | 2019-06-25T20:28:35+00:00            |
| extra                 | {}                                   |
| internal_info         | {}                                   |
| local_link_connection | {}                                   |
| node_uuid             | d516b63b-bd01-40f2-ac0e-2c23fb3deaac |
| physical_network      | None                                 |
| portgroup_uuid        | None                                 |
| pxe_enabled           | True                                 |
| updated_at            | None                                 |
| uuid                  | e510a41a-963d-4469-a97e-2d8e9b66eb15 |
+-----------------------+--------------------------------------+
+-----------------------+--------------------------------------+
| Field                 | Value                                |
+-----------------------+--------------------------------------+
| address               | 52:54:00:32:8d:c1                    |
| created_at            | 2019-06-25T20:28:38+00:00            |
| extra                 | {}                                   |
| internal_info         | {}                                   |
| local_link_connection | {}                                   |
| node_uuid             | e50876e4-a53e-459d-8b71-52758ee403df |
| physical_network      | None                                 |
| portgroup_uuid        | None                                 |
| pxe_enabled           | True                                 |
| updated_at            | None                                 |
| uuid                  | 271feeca-405d-4be2-9d21-50d2d472b5e3 |
+-----------------------+--------------------------------------+
+-----------------------+--------------------------------------+
| Field                 | Value                                |
+-----------------------+--------------------------------------+
| address               | 52:54:00:1f:45:dc                    |
| created_at            | 2019-06-25T20:28:42+00:00            |
| extra                 | {}                                   |
| internal_info         | {}                                   |
| local_link_connection | {}                                   |
| node_uuid             | fdb178a8-9b31-48b4-afdd-bb654efaa83e |
| physical_network      | None                                 |
| portgroup_uuid        | None                                 |
| pxe_enabled           | True                                 |
| updated_at            | None                                 |
| uuid                  | 38d8d786-7f55-4e4c-a57f-a6adecb673cb |
+-----------------------+--------------------------------------+
+-----------------------+--------------------------------------+
| Field                 | Value                                |
+-----------------------+--------------------------------------+
| address               | 52:54:00:b8:cd:77                    |
| created_at            | 2019-06-25T20:28:45+00:00            |
| extra                 | {}                                   |
| internal_info         | {}                                   |
| local_link_connection | {}                                   |
| node_uuid             | 7934baee-98a2-493f-ba75-b1628594ec0e |
| physical_network      | None                                 |
| portgroup_uuid        | None                                 |
| pxe_enabled           | True                                 |
| updated_at            | None                                 |
| uuid                  | 61a0aeb2-d804-4d60-9413-06f856e073da |
+-----------------------+--------------------------------------+
+-----------------------+--------------------------------------+
| Field                 | Value                                |
+-----------------------+--------------------------------------+
| address               | a4:bf:01:5c:49:8a                    |
| created_at            | 2019-06-25T20:28:48+00:00            |
| extra                 | {}                                   |
| internal_info         | {}                                   |
| local_link_connection | {}                                   |
| node_uuid             | cdba69cb-5781-471a-8a45-f894eeae816d |
| physical_network      | None                                 |
| portgroup_uuid        | None                                 |
| pxe_enabled           | True                                 |
| updated_at            | None                                 |
| uuid                  | 75c6ff68-ab47-493c-baf0-e2ab2e0f0b34 |
+-----------------------+--------------------------------------+
+-----------------------+--------------------------------------+
| Field                 | Value                                |
+-----------------------+--------------------------------------+
| address               | a4:bf:01:5c:4b:2e                    |
| created_at            | 2019-06-25T20:28:52+00:00            |
| extra                 | {}                                   |
| internal_info         | {}                                   |
| local_link_connection | {}                                   |
| node_uuid             | 4118f98f-a71b-4fb8-bdb7-9527817470f8 |
| physical_network      | None                                 |
| portgroup_uuid        | None                                 |
| pxe_enabled           | True                                 |
| updated_at            | None                                 |
| uuid                  | a0839ab0-f820-4fa6-beb3-46c821614eb5 |
+-----------------------+--------------------------------------+
(undercloud) [stack@queensa ~]$


(undercloud) [stack@queensa ~]$ DEPLOY_KERNEL=$(openstack image show bm-deploy-kernel -f value -c id)
(undercloud) [stack@queensa ~]$ DEPLOY_RAMDISK=$(openstack image show bm-deploy-ramdisk -f value -c id)
(undercloud) [stack@queensa ~]$ for i in `openstack baremetal node list -c UUID -f value`; do
  openstack baremetal node set $i --driver-info deploy_kernel=$DEPLOY_KERNEL --driver-info deploy_ramdisk=$DEPLOY_RAMDISK
  done
(undercloud) [stack@queensa ~]$ for i in `openstack baremetal node list -c UUID -f value`; do
   openstack baremetal node show $i -c properties -f value
 done
{u'memory_mb': 16348, u'cpu_arch': u'x86_64', u'local_gb': 100, u'cpus': 4, u'capabilities': u'profile:control,boot_option:local'}
{u'memory_mb': 16348, u'cpu_arch': u'x86_64', u'local_gb': 100, u'cpus': 4, u'capabilities': u'profile:control,boot_option:local'}
{u'memory_mb': 16348, u'cpu_arch': u'x86_64', u'local_gb': 100, u'cpus': 4, u'capabilities': u'profile:control,boot_option:local'}
{u'memory_mb': 16348, u'cpu_arch': u'x86_64', u'local_gb': 100, u'cpus': 4, u'capabilities': u'profile:contrail-controller,boot_option:local'}
{u'memory_mb': 16348, u'cpu_arch': u'x86_64', u'local_gb': 100, u'cpus': 4, u'capabilities': u'profile:contrail-controller,boot_option:local'}
{u'memory_mb': 16348, u'cpu_arch': u'x86_64', u'local_gb': 100, u'cpus': 4, u'capabilities': u'profile:contrail-controller,boot_option:local'}

```

### Add this iptable rule in all controllers:

```
iptables -I INPUT 1 -i eno1 -p udp -j ACCEPT


for node in $(openstack baremetal node list -c UUID -f value) ; do
  openstack baremetal node manage $node
done

```
Note: Verify that all 6 VMs have moved into manageable state. 

```

(undercloud) [stack@queensa ~]$ openstack baremetal node list
+--------------------------------------+-----------------------+---------------+-------------+--------------------+-------------+
| UUID                                 | Name                  | Instance UUID | Power State | Provisioning State | Maintenance |
+--------------------------------------+-----------------------+---------------+-------------+--------------------+-------------+
| da64aae3-2430-4360-b80a-f52261dac621 | control_1             | None          | power off   | available          | False       |
| 94840aaf-fe15-4f92-9343-c1cbee336ab2 | control_2             | None          | power off   | available          | False       |
| cf24aad8-1ebf-459b-af41-d9177010f928 | control_3             | None          | power off   | available          | False       |
| e8979fc5-1952-47bc-8e69-7826447aee00 | contrail-controller_1 | None          | power off   | available          | False       |
| 47ff89b7-bb06-4211-8c3e-66a931c9d712 | contrail-controller_2 | None          | power off   | available          | False       |
| d9895408-9646-4985-8b84-88f4831c5f15 | contrail-controller_3 | None          | power off   | available          | False       |
+--------------------------------------+-----------------------+---------------+-------------+--------------------+-------------+
(undercloud) [stack@queensa ~]$ 

(undercloud) [stack@queensa ~]$ openstack baremetal node list
+--------------------------------------+-----------------------+---------------+-------------+--------------------+-------------+
| UUID                                 | Name                  | Instance UUID | Power State | Provisioning State | Maintenance |
+--------------------------------------+-----------------------+---------------+-------------+--------------------+-------------+
| 5758dfb0-377f-4621-8886-d60ac1b0be4d | control_1             | None          | power on    | manageable         | False       |
| 9b7bfba8-7a28-44d2-b850-0a99baf059f9 | control_2             | None          | power on    | manageable         | False       |
| 85e2040b-fc50-431c-8302-81aef097b37f | control_3             | None          | power on    | manageable         | False       |
| 31383b5a-b4e3-4ee4-9b64-cd948e7c4b1e | contrail-controller_1 | None          | power on    | manageable         | False       |
| 39404155-39f9-462d-b332-cbf5f3176607 | contrail-controller_2 | None          | power on    | manageable         | False       |
| c229215e-6230-4695-8426-eb3eddbba181 | contrail-controller_3 | None          | power on    | manageable         | False       |
+--------------------------------------+-----------------------+---------------+-------------+--------------------+-------------+
(undercloud) [stack@queensa ~]$

```

### Now, start the below procedure for ironic_list (compute bare metal servers)

Note: ipmi_user and ipmi_password here is BMC username and password for the compute servers

```

(undercloud) [stack@queensa ~]$ ipmi_password=contrail
(undercloud) [stack@queensa ~]$ ipmi_user=root
(undercloud) [stack@queensa ~]$

(undercloud) [stack@queensa ~]$ while IFS= read -r line; do
  mac=`echo $line|awk '{print $1}'`
  name=`echo $line|awk '{print $2}'`
  kvm_ip=`echo $line|awk '{print $3}'`
  profile=`echo $line|awk '{print $4}'`
  ipmi_port=`echo $line|awk '{print $5}'`
  uuid=`openstack baremetal node create --driver ipmi \
                                         --property cpus=4 \
                                         --property memory_mb=16348 \
                                         --property local_gb=100 \
                                         --property cpu_arch=x86_64 \
                                         --driver-info ipmi_username=${ipmi_user}  \
                                         --driver-info ipmi_address=${kvm_ip} \
                                         --driver-info ipmi_password=${ipmi_password} \
                                         --driver-info ipmi_port=${ipmi_port} \
                                         --name=${name} \
                                         --property capabilities=profile:${profile},boot_option:local \
                                         -c uuid -f value`
   openstack baremetal port create --node ${uuid} ${mac}
 done < <(cat ironic_list)

(undercloud) [stack@queensa ~]$ DEPLOY_KERNEL=$(openstack image show bm-deploy-kernel -f value -c id)
(undercloud) [stack@queensa ~]$ DEPLOY_RAMDISK=$(openstack image show bm-deploy-ramdisk -f value -c id)
(undercloud) [stack@queensa ~]$ for i in `openstack baremetal node list -c UUID -f value`; do
  openstack baremetal node set $i --driver-info deploy_kernel=$DEPLOY_KERNEL --driver-info deploy_ramdisk=$DEPLOY_RAMDISK
  done
(undercloud) [stack@queensa ~]$ for i in `openstack baremetal node list -c UUID -f value`; do
   openstack baremetal node show $i -c properties -f value
 done

{u'memory_mb': 16348, u'cpu_arch': u'x86_64', u'local_gb': 100, u'cpus': 4, u'capabilities': u'profile:control,boot_option:local'}
{u'memory_mb': 16348, u'cpu_arch': u'x86_64', u'local_gb': 100, u'cpus': 4, u'capabilities': u'profile:control,boot_option:local'}
{u'memory_mb': 16348, u'cpu_arch': u'x86_64', u'local_gb': 100, u'cpus': 4, u'capabilities': u'profile:control,boot_option:local'}
{u'memory_mb': 16348, u'cpu_arch': u'x86_64', u'local_gb': 100, u'cpus': 4, u'capabilities': u'profile:contrail-controller,boot_option:local'}
{u'memory_mb': 16348, u'cpu_arch': u'x86_64', u'local_gb': 100, u'cpus': 4, u'capabilities': u'profile:contrail-controller,boot_option:local'}
{u'memory_mb': 16348, u'cpu_arch': u'x86_64', u'local_gb': 100, u'cpus': 4, u'capabilities': u'profile:contrail-controller,boot_option:local'}
{u'memory_mb': 16348, u'cpu_arch': u'x86_64', u'local_gb': 100, u'cpus': 4, u'capabilities': u'profile:compute-dpdk,boot_option:local'}
{u'memory_mb': 16348, u'cpu_arch': u'x86_64', u'local_gb': 100, u'cpus': 4, u'capabilities': u'profile:compute-dpdk,boot_option:local'}
 
for node in $(openstack baremetal node list -c UUID -f value) ; do
  openstack baremetal node manage $node
done

The requested action "manage" can not be performed on node "5758dfb0-377f-4621-8886-d60ac1b0be4d" while it is in state "manageable". (HTTP 400)
The requested action "manage" can not be performed on node "9b7bfba8-7a28-44d2-b850-0a99baf059f9" while it is in state "manageable". (HTTP 400)
The requested action "manage" can not be performed on node "85e2040b-fc50-431c-8302-81aef097b37f" while it is in state "manageable". (HTTP 400)
The requested action "manage" can not be performed on node "31383b5a-b4e3-4ee4-9b64-cd948e7c4b1e" while it is in state "manageable". (HTTP 400)
The requested action "manage" can not be performed on node "39404155-39f9-462d-b332-cbf5f3176607" while it is in state "manageable". (HTTP 400)
The requested action "manage" can not be performed on node "c229215e-6230-4695-8426-eb3eddbba181" while it is in state "manageable". (HTTP 400)

```

### Now, verify that all nodes contrail vms, openstack vms and compute nodes should all be in manageable state. Like below:

```
(undercloud) [stack@queensa ~]$ openstack baremetal node list
+--------------------------------------+-----------------------+---------------+-------------+--------------------+-------------+
| UUID                                 | Name                  | Instance UUID | Power State | Provisioning State | Maintenance |
+--------------------------------------+-----------------------+---------------+-------------+--------------------+-------------+
| 1ec4a17e-9896-4526-93ae-54d103b292a7 | contrail135           | None          | power on    | manageable         | False       |
| 67671c0d-353b-49ef-928d-cbb2cbbe76ab | contrail136           | None          | power on    | manageable         | False       |
| da64aae3-2430-4360-b80a-f52261dac621 | control_1             | None          | power on    | manageable         | False       |
| 94840aaf-fe15-4f92-9343-c1cbee336ab2 | control_2             | None          | power on    | manageable         | False       |
| cf24aad8-1ebf-459b-af41-d9177010f928 | control_3             | None          | power on    | manageable         | False       |
| e8979fc5-1952-47bc-8e69-7826447aee00 | contrail-controller_1 | None          | power on    | manageable         | False       |
| 47ff89b7-bb06-4211-8c3e-66a931c9d712 | contrail-controller_2 | None          | power on    | manageable         | False       |
| d9895408-9646-4985-8b84-88f4831c5f15 | contrail-controller_3 | None          | power on    | manageable         | False       |
+--------------------------------------+-----------------------+---------------+-------------+--------------------+-------------+
(undercloud)

```

### Debugging commands for checking if ironic is working fine:

```
sudo journalctl -l -u openstack-ironic-inspector -u openstack-ironic-inspector-dnsmasq -u openstack-ironic-conductor –f
```

### For checking if compute nodes are responding fine to ironic - root/contrail
```
(undercloud) [stack@queensa ~]$ ipmitool -I lanplus -H 10.219.106.135 -L ADMINISTRATOR -p 623 -U root -R 12 -N 5 -f /tmp/tmpidkihQ power status
File /tmp/tmpidkihQ does not exist
Unable to open password file /tmp/tmpidkihQ
Unable to read password from file /tmp/tmpidkihQ
Password: 
Chassis Power is off
```

### For checking if contrail/openstack VMs are responding fine to ironic - ADMIN/ADMIN
```
(undercloud) [stack@queensa ~]$ ipmitool -I lanplus -H 10.204.74.133 -L ADMINISTRATOR -p 16252 -U ADMIN -R 12 -N 5 -f /tmp/tmpidkihQ power status
File /tmp/tmpidkihQ does not exist
Unable to open password file /tmp/tmpidkihQ
Unable to read password from file /tmp/tmpidkihQ
Password: 
Chassis Power is off
(undercloud) [stack@queensa ~]$ 
```

### Start introspect now - once all nodes are in manageable state

```
(undercloud) [stack@queensa ~]$ openstack overcloud node introspect --all-manageable --provide
Waiting for introspection to finish...
Started Mistral Workflow tripleo.baremetal.v1.introspect_manageable_nodes. Execution ID: f88ba7d3-f785-4c8b-a88a-48b2a854e0ce
Waiting for messages on queue 'tripleo' with no timeout.
Introspection of node da64aae3-2430-4360-b80a-f52261dac621 completed. Status:SUCCESS. Errors:None
Introspection of node 94840aaf-fe15-4f92-9343-c1cbee336ab2 completed. Status:SUCCESS. Errors:None
Introspection of node cf24aad8-1ebf-459b-af41-d9177010f928 completed. Status:SUCCESS. Errors:None
Introspection of node 47ff89b7-bb06-4211-8c3e-66a931c9d712 completed. Status:SUCCESS. Errors:None
Introspection of node e8979fc5-1952-47bc-8e69-7826447aee00 completed. Status:SUCCESS. Errors:None
Introspection of node d9895408-9646-4985-8b84-88f4831c5f15 completed. Status:SUCCESS. Errors:None
Introspection of node 67671c0d-353b-49ef-928d-cbb2cbbe76ab completed. Status:SUCCESS. Errors:None
Introspection of node 1ec4a17e-9896-4526-93ae-54d103b292a7 completed. Status:SUCCESS. Errors:None
Successfully introspected 8 node(s).

Introspection completed.
Started Mistral Workflow tripleo.baremetal.v1.provide_manageable_nodes. Execution ID: e1112de8-9316-4933-b3b9-6a0b4a7784ae
Waiting for messages on queue 'tripleo' with no timeout.

8 node(s) successfully moved to the "available" state.

(undercloud) [stack@queensa ~]$ openstack baremetal node list
+--------------------------------------+-----------------------+---------------+-------------+--------------------+-------------+
| UUID                                 | Name                  | Instance UUID | Power State | Provisioning State | Maintenance |
+--------------------------------------+-----------------------+---------------+-------------+--------------------+-------------+
| 1ec4a17e-9896-4526-93ae-54d103b292a7 | contrail135           | None          | power off   | available          | False       |
| 67671c0d-353b-49ef-928d-cbb2cbbe76ab | contrail136           | None          | power off   | available          | False       |
| da64aae3-2430-4360-b80a-f52261dac621 | control_1             | None          | power off   | available          | False       |
| 94840aaf-fe15-4f92-9343-c1cbee336ab2 | control_2             | None          | power off   | available          | False       |
| cf24aad8-1ebf-459b-af41-d9177010f928 | control_3             | None          | power off   | available          | False       |
| e8979fc5-1952-47bc-8e69-7826447aee00 | contrail-controller_1 | None          | power off   | available          | False       |
| 47ff89b7-bb06-4211-8c3e-66a931c9d712 | contrail-controller_2 | None          | power off   | available          | False       |
| d9895408-9646-4985-8b84-88f4831c5f15 | contrail-controller_3 | None          | power off   | available          | False       |
+--------------------------------------+-----------------------+---------------+-------------+--------------------+-------------+
(undercloud) [stack@queensa ~]$

```

### Now, three files in tripleo-heat-templates must be modified.

```
/home/stack/tripleo-heat-templates/environments/contrail/contrail-services.yaml
/home/stack/tripleo-heat-templates/environments/contrail/contrail-net.yaml
/home/stack/tripleo-heat-templates/network/config/contrail/contrail-dpdk-nic-config.yaml
/home/stack/tripleo-heat-templates/all-nodes-validation.yaml
```

### Here are the contents of the above 3 files (which resulted in successful stack deployment)

```
[stack@queensa contrail]$ cat /home/stack/tripleo-heat-templates/environments/contrail/contrail-services.yaml
parameter_defaults:
  ServiceNetMap:
    ContrailDatabaseNetwork: internal_api
    ContrailAnalyticsNetwork: internal_api
    ContrailAnalyticsAlarmNetwork: internal_api
    ContrailAnalyticsDatabaseNetwork: internal_api
    ContrailAnalyticsSnmpNetwork: internal_api
    ContrailConfigNetwork: internal_api
    ContrailControlNetwork: tenant
    ContrailWebuiNetwork: internal_api
    ContrailVrouterNetwork: tenant
    ContrailCertmongerUserNetwork: internal_api
  OvercloudControllerFlavor: control
  OvercloudContrailControllerFlavor: contrail-controller
  OvercloudContrailAnalyticsFlavor: contrail-analytics
  OvercloudContrailAnalyticsDatabaseFlavor: contrail-analytics-database
  OvercloudContrailControlOnlyFlavor: control-only
  OvercloudComputeFlavor: compute
  OvercloudContrailDpdkFlavor: compute-dpdk
  OvercloudContrailSriovFlavor: compute-sriov
  ControllerCount: 3
  ContrailControllerCount: 3
  ContrailAnalyticsCount: 0
  ContrailAnalyticsDatabaseCount: 0
  ContrailControlOnlyCount: 0
  ComputeCount: 0
  ContrailDpdkCount: 2
  ContrailSriovCount: 0
  NeutronMetadataProxySharedSecret: secret
#  enable public juniper registry
#  ContrailRegistry: hub.juniper.net/contrail
#  ContrailRegistryUser: JNPR-Customer200
#  ContrailRegistryPassword: FSg0vLW^7oM#GZy8Ju*f
# enable insecure registry
  ContrailRegistryInsecure: true
  DockerInsecureRegistryAddress: 192.168.24.1:8787
  ContrailRegistry: 192.168.24.1:8787/contrail
# Including images with specific registry and tag is supported
# DockerContrailVrouterAgentImageName: 192.168.24.1:8787/contrail-vrouter-agent:queens-5.0-104-rhel-queens
# enable private secure registry
  #ContrailRegistryCertUrl: http://satellite.englab.juniper.net/pub/satellite.englab.juniper.net.crt
  #ContrailRegistry: satellite.englab.juniper.net:5443
# set contrail image tag
#  ContrailImageTag: queens-master-145-rhel-queens
  ContrailImageTag: 5.1.0-0.38-rhel-queens
# Enable 1 GB hugepages
  ContrailDpdkHugepages1GB: 32
  ContrailAnalyticsDBMinDiskGB: 40
#  ContrailVrouterHugepages1GB: 10

# Custome Contrail container configuration settings
  ContrailSettings:
    VROUTER_GATEWAY: 10.0.0.1
# 16 bit BGP Autonomous System number for the cluster.
    BGP_ASN: 64512
# Supported values are true/false. When true, system will automatically create BGP peering mesh with all control-nodes that have same BGP AS number as global AS number.
    BGP_AUTO_MESH: true
# Vrouter dpdk options
    LACP_RATE: 0
#    NIC_OFFLOAD_ENABLE: true
# Other environment variables for containers may be set here if needed.
#    KEY1: value1
#    KEY2: value2

# SRIOV settings
#  NovaPCIPassthrough:
#    - devname: "ens2f1"
#      physical_network: "sriov1"
#  ContrailSriovNumVFs: ["ens2f1:7"]
#  ContrailSriovHugepages1GB: 10

# Mellanox with kernel node doesnt requre any additions.
# TODO: in further as soon as Mellanox supports full-offload
# feature the following parmater will be needed to enable fresh drivers:
# (for now it is not needed)
# DockerContrailVrouterPluginInitImageName: contrail-vrouter-plugin-mellanox-init-redhat
#
# Mellanox with DPDK mode requries the paramter to be set:
#  ContrailDpdkDriver: uio_pci_generic
  ContrailDpdkDriver: vfio-pci

# Tuned-d profile configuration
#   TunedProfileName -  Name of tuned profile
#   IsolCpusList     -  Logical CPUs list to be isolated from the host process (applied via cpu-partitioning tuned).
#                       It is mandatory to provide isolated cpus for tuned to achive optimal performance.
#                       Example: "3-8,12-15,18"
# These paramters are to be set per a role, e.g.:
#  ComputeParameters:
#    TunedProfileName: "cpu-partitioning"
#    IsolCpusList: "3-8,12-15,20"
#  ContrailDpdkParameters:
#    TunedProfileName: "cpu-partitioning"
#    IsolCpusList: "3-20"
#  ContrailSriovParameters:
#    TunedProfileName: "cpu-partitioning"
#    IsolCpusList: "3-20"
[stack@queensa contrail]$ 

[stack@queensa contrail]$ cat /home/stack/tripleo-heat-templates/environments/contrail/contrail-net.yaml
resource_registry:
  OS::TripleO::Controller::Net::SoftwareConfig: ../../network/config/contrail/controller-nic-config.yaml
  OS::TripleO::ContrailController::Net::SoftwareConfig: ../../network/config/contrail/contrail-controller-nic-config.yaml
  OS::TripleO::ContrailControlOnly::Net::SoftwareConfig: ../../network/config/contrail/contrail-controller-nic-config.yaml
  OS::TripleO::ContrailAnalytics::Net::SoftwareConfig: ../../network/config/contrail/contrail-controller-nic-config.yaml
  OS::TripleO::ContrailAnalyticsDatabase::Net::SoftwareConfig: ../../network/config/contrail/contrail-controller-nic-config.yaml
  OS::TripleO::Compute::Net::SoftwareConfig: ../../network/config/contrail/compute-nic-config.yaml
  OS::TripleO::ContrailDpdk::Net::SoftwareConfig: ../../network/config/contrail/contrail-dpdk-nic-config.yaml
  OS::TripleO::ContrailSriov::Net::SoftwareConfig: ../../network/config/contrail/contrail-sriov-nic-config.yaml
  OS::TripleO::ContrailTsn::Net::SoftwareConfig: ../../network/config/contrail/contrail-tsn-nic-config.yaml

parameter_defaults:
  # Customize all these values to match the local environment
  TenantNetCidr: 10.0.0.0/24
  InternalApiNetCidr: 10.1.0.0/24
  ExternalNetCidr: 10.2.0.0/24
  StorageNetCidr: 10.3.0.0/24
  StorageMgmtNetCidr: 10.4.0.0/24
  # CIDR subnet mask length for provisioning network
  ControlPlaneSubnetCidr: '24'
  # Allocation pools
  TenantAllocationPools: [{'start': '10.0.0.10', 'end': '10.0.0.200'}]
  InternalApiAllocationPools: [{'start': '10.1.0.10', 'end': '10.1.0.200'}]
  ExternalAllocationPools: [{'start': '10.2.0.10', 'end': '10.2.0.200'}]
  StorageAllocationPools: [{'start': '10.3.0.10', 'end': '10.3.0.200'}]
  StorageMgmtAllocationPools: [{'start': '10.4.0.10', 'end': '10.4.0.200'}]
  # Routes
  ControlPlaneDefaultRoute: 192.168.24.1
  InternalApiDefaultRoute: 10.1.0.1
  ExternalInterfaceDefaultRoute: 10.2.0.1
  # Vlans
  InternalApiNetworkVlanID: 710
  ExternalNetworkVlanID: 720
  StorageNetworkVlanID: 730
  StorageMgmtNetworkVlanID: 740
  TenantNetworkVlanID: 3211
  # Services
  EC2MetadataIp: 192.168.24.1  # Generally the IP of the Undercloud
  DnsServers: ["172.21.200.60"]
  NtpServer: 10.204.74.60
[stack@queensa contrail]$ 

[stack@queensa contrail]$ cat /home/stack/tripleo-heat-templates/network/config/contrail/contrail-dpdk-nic-config.yaml
heat_template_version: queens

description: >
  Software Config to drive os-net-config to configure multiple interfaces
  for the compute role. This is an example for a Nova compute node using
  Contrail vrouter and the vhost0 interface.

parameters:
  ControlPlaneIp:
    default: ''
    description: IP address/subnet on the ctlplane network
    type: string
  ExternalIpSubnet:
    default: ''
    description: IP address/subnet on the external network
    type: string
  InternalApiIpSubnet:
    default: ''
    description: IP address/subnet on the internal_api network
    type: string
  InternalApiDefaultRoute: # Not used by default in this template
    default: '10.0.0.1'
    description: The default route of the internal api network.
    type: string
  StorageIpSubnet:
    default: ''
    description: IP address/subnet on the storage network
    type: string
  StorageMgmtIpSubnet:
    default: ''
    description: IP address/subnet on the storage_mgmt network
    type: string
  TenantIpSubnet:
    default: ''
    description: IP address/subnet on the tenant network
    type: string
  ManagementIpSubnet: # Only populated when including environments/network-management.yaml
    default: ''
    description: IP address/subnet on the management network
    type: string
  ExternalNetworkVlanID:
    default: 10
    description: Vlan ID for the external network traffic.
    type: number
  InternalApiNetworkVlanID:
    default: 20
    description: Vlan ID for the internal_api network traffic.
    type: number
  StorageNetworkVlanID:
    default: 30
    description: Vlan ID for the storage network traffic.
    type: number
  StorageMgmtNetworkVlanID:
    default: 40
    description: Vlan ID for the storage mgmt network traffic.
    type: number
  TenantNetworkVlanID:
    default: 50
    description: Vlan ID for the tenant network traffic.
    type: number
  ManagementNetworkVlanID:
    default: 60
    description: Vlan ID for the management network traffic.
    type: number
  ControlPlaneSubnetCidr: # Override this via parameter_defaults
    default: '24'
    description: The subnet CIDR of the control plane network.
    type: string
  ControlPlaneDefaultRoute: # Override this via parameter_defaults
    description: The default route of the control plane network.
    type: string
  ExternalInterfaceDefaultRoute: # Not used by default in this template
    default: '10.0.0.1'
    description: The default route of the external network.
    type: string
  ManagementInterfaceDefaultRoute: # Commented out by default in this template
    default: unset
    description: The default route of the management network.
    type: string
  DnsServers: # Override this via parameter_defaults
    default: []
    description: A list of DNS servers (2 max for some implementations) that will be added to resolv.conf.
    type: comma_delimited_list
  EC2MetadataIp: # Override this via parameter_defaults
    description: The IP address of the EC2 metadata server.
    type: string

resources:
  OsNetConfigImpl:
    type: OS::Heat::SoftwareConfig
    properties:
      group: script
      config:
        str_replace:
          template:
            get_file: ../../scripts/run-os-net-config.sh
          params:
            $network_config:
              network_config:
              - type: interface
                name: eno3
                use_dhcp: false
                dns_servers:
                  get_param: DnsServers
                addresses:
                - ip_netmask:
                    list_join:
                      - '/'
                      - - get_param: ControlPlaneIp
                        - get_param: ControlPlaneSubnetCidr
                routes:
                - ip_netmask: 169.254.169.254/32
                  next_hop:
                    get_param: EC2MetadataIp
                - default: true
                  next_hop:
                    get_param: ControlPlaneDefaultRoute
              - type: vlan
                vlan_id:
                  get_param: InternalApiNetworkVlanID
                device: eno3
                addresses:
                - ip_netmask:
                    get_param: InternalApiIpSubnet
              - type: vlan
                vlan_id:
                  get_param: StorageNetworkVlanID
                device: eno3
                addresses:
                - ip_netmask:
                    get_param: StorageIpSubnet
              - type: contrail_vrouter_dpdk
                name: vhost0
                mtu: 9100
                use_dhcp: false
#                driver: uio_pci_generic
                driver: vfio-pci
                cpu_list: 0x01
                bond_mode: 4
                bond_policy: layer2+3
                members:
                  -
                    type: interface
                    name: ens785f0 
                    mtu: 9100
                    use_dhcp: false
                  -
                    type: interface
                    name: ens785f1 
                    mtu: 9100
                    use_dhcp: false
                addresses:
                - ip_netmask:
                    get_param: TenantIpSubnet

outputs:
  OS::stack_id:
    description: The OsNetConfigImpl resource.
    value:
      get_resource: OsNetConfigImpl
[stack@queensa contrail]$ 

[stack@queensa tripleo-heat-templates]$ cat /home/stack/tripleo-heat-templates/all-nodes-validation.yaml 
heat_template_version: queens

description: >
  Software Config to drive validations that occur on all nodes.
  Note, you need the heat-config-script element built into your
  images, due to the script group below.

parameters:
  PingTestIps:
    default: ''
    description: A string containing a space separated list of IP addresses used to ping test each available network interface.
    type: string
  ValidateControllersIcmp:
    default: false
    description: Validation to ensure that all controllers can be reached with ICMP
    type: boolean
  ValidateGatewaysIcmp:
    default: false
    description: Validation to ensure that all gateways can be reached with ICMP
    type: boolean
  ValidateFqdn:
    default: false
    description: Optional validation to ensure FQDN as set by Nova matches the name set in /etc/hosts.
    type: boolean
  ValidateNtp:
    default: true
    description: Validation to ensure at least one time source is accessible.
    type: boolean

resources:
  AllNodesValidationsImpl:
    type: OS::Heat::SoftwareConfig
    properties:
      group: script
      inputs:
        - name: ping_test_ips
          default: {get_param: PingTestIps}
        - name: validate_fqdn
          default: {get_param: ValidateFqdn}
        - name: validate_ntp
          default: {get_param: ValidateNtp}
        - name: validate_controllers_icmp
          default: {get_param: ValidateControllersIcmp}
        - name: validate_gateways_icmp
          default: {get_param: ValidateGatewaysIcmp}
      config: {get_file: ./validation-scripts/all-nodes.sh}

outputs:
  OS::stack_id:
    description: The ID of the AllNodesValidationsImpl resource.
    value: {get_resource: AllNodesValidationsImpl}

```

NOTE: If you need more customisations or the raw yaml files, please send an email to ssandeep@juniper.net

### Create Flavours

```
or i in compute-dpdk \
compute-sriov \
contrail-controller \
contrail-analytics \
contrail-database \
contrail-analytics-database; do
openstack flavor create $i --ram 4096 --vcpus 1 --disk 40
openstack flavor set --property "capabilities:boot_option"="local" \
--property "capabilities:profile"="${i}" ${i}
done

+----------------------------+--------------------------------------+
| Field                      | Value                                |
+----------------------------+--------------------------------------+
| OS-FLV-DISABLED:disabled   | False                                |
| OS-FLV-EXT-DATA:ephemeral  | 0                                    |
| disk                       | 40                                   |
| id                         | 9eebe8a4-1e48-48b3-851a-0c64658a600b |
| name                       | compute-dpdk                         |
| os-flavor-access:is_public | True                                 |
| properties                 |                                      |
| ram                        | 4096                                 |
| rxtx_factor                | 1.0                                  |
| swap                       |                                      |
| vcpus                      | 1                                    |
+----------------------------+--------------------------------------+
+----------------------------+--------------------------------------+
| Field                      | Value                                |
+----------------------------+--------------------------------------+
| OS-FLV-DISABLED:disabled   | False                                |
| OS-FLV-EXT-DATA:ephemeral  | 0                                    |
| disk                       | 40                                   |
| id                         | a7d03bea-7d86-471b-b704-d9384b838fce |
| name                       | compute-sriov                        |
| os-flavor-access:is_public | True                                 |
| properties                 |                                      |
| ram                        | 4096                                 |
| rxtx_factor                | 1.0                                  |
| swap                       |                                      |
| vcpus                      | 1                                    |
+----------------------------+--------------------------------------+
+----------------------------+--------------------------------------+
| Field                      | Value                                |
+----------------------------+--------------------------------------+
| OS-FLV-DISABLED:disabled   | False                                |
| OS-FLV-EXT-DATA:ephemeral  | 0                                    |
| disk                       | 40                                   |
| id                         | 37a830d9-d8c1-46d3-815e-0955541965a1 |
| name                       | contrail-controller                  |
| os-flavor-access:is_public | True                                 |
| properties                 |                                      |
| ram                        | 4096                                 |
| rxtx_factor                | 1.0                                  |
| swap                       |                                      |
| vcpus                      | 1                                    |
+----------------------------+--------------------------------------+
+----------------------------+--------------------------------------+
| Field                      | Value                                |
+----------------------------+--------------------------------------+
| OS-FLV-DISABLED:disabled   | False                                |
| OS-FLV-EXT-DATA:ephemeral  | 0                                    |
| disk                       | 40                                   |
| id                         | 41ca2efd-f6de-4a92-bf0b-c49e9d130a0e |
| name                       | contrail-analytics                   |
| os-flavor-access:is_public | True                                 |
| properties                 |                                      |
| ram                        | 4096                                 |
| rxtx_factor                | 1.0                                  |
| swap                       |                                      |
| vcpus                      | 1                                    |
+----------------------------+--------------------------------------+
+----------------------------+--------------------------------------+
| Field                      | Value                                |
+----------------------------+--------------------------------------+
| OS-FLV-DISABLED:disabled   | False                                |
| OS-FLV-EXT-DATA:ephemeral  | 0                                    |
| disk                       | 40                                   |
| id                         | 065a86dc-f236-4d7a-b4f9-3988474493d5 |
| name                       | contrail-database                    |
| os-flavor-access:is_public | True                                 |
| properties                 |                                      |
| ram                        | 4096                                 |
| rxtx_factor                | 1.0                                  |
| swap                       |                                      |
| vcpus                      | 1                                    |
+----------------------------+--------------------------------------+
+----------------------------+--------------------------------------+
| Field                      | Value                                |
+----------------------------+--------------------------------------+
| OS-FLV-DISABLED:disabled   | False                                |
| OS-FLV-EXT-DATA:ephemeral  | 0                                    |
| disk                       | 40                                   |
| id                         | 96d9995b-ef2a-4d0b-b41c-2408a996f64a |
| name                       | contrail-analytics-database          |
| os-flavor-access:is_public | True                                 |
| properties                 |                                      |
| ram                        | 4096                                 |
| rxtx_factor                | 1.0                                  |
| swap                       |                                      |
| vcpus                      | 1                                    |
+----------------------------+--------------------------------------+
```

Finally, deploy the overcloud with the following command:

```
openstack overcloud deploy --templates ~/tripleo-heat-templates \
-e ~/overcloud_images.yaml \
-e ~/tripleo-heat-templates/environments/network-isolation.yaml \
-e ~/tripleo-heat-templates/environments/contrail/contrail-plugins.yaml \
-e ~/tripleo-heat-templates/environments/contrail/contrail-services.yaml \
-e ~/tripleo-heat-templates/environments/contrail/contrail-net.yaml \
--roles-file ~/tripleo-heat-templates/roles_data_contrail_aio.yaml

```

If everything goes well, the following messages should be printed at the end:

```
2019-07-08 00:34:53Z [overcloud.AllNodesDeploySteps.ContrailSriovPostConfig]: CREATE_COMPLETE  state changed
2019-07-08 00:34:53Z [overcloud.AllNodesDeploySteps.ContrailTsnPostConfig]: CREATE_IN_PROGRESS  state changed
2019-07-08 00:34:53Z [overcloud.AllNodesDeploySteps.ComputePostConfig]: CREATE_IN_PROGRESS  state changed
2019-07-08 00:34:53Z [overcloud.AllNodesDeploySteps.ContrailTsnPostConfig]: CREATE_COMPLETE  state changed
2019-07-08 00:34:53Z [overcloud.AllNodesDeploySteps.ComputePostConfig]: CREATE_COMPLETE  state changed
2019-07-08 00:34:53Z [overcloud.AllNodesDeploySteps.ControllerPostConfig]: CREATE_IN_PROGRESS  state changed
2019-07-08 00:34:53Z [overcloud.AllNodesDeploySteps.ContrailDpdkPostConfig]: CREATE_IN_PROGRESS  state changed
2019-07-08 00:34:53Z [overcloud.AllNodesDeploySteps.ControllerPostConfig]: CREATE_COMPLETE  state changed
2019-07-08 00:34:54Z [overcloud.AllNodesDeploySteps.ContrailDpdkPostConfig]: CREATE_COMPLETE  state changed
2019-07-08 00:34:54Z [overcloud.AllNodesDeploySteps.ContrailControlOnlyPostConfig]: CREATE_IN_PROGRESS  state changed
2019-07-08 00:34:54Z [overcloud.AllNodesDeploySteps.ContrailControlOnlyPostConfig]: CREATE_COMPLETE  state changed
2019-07-08 00:34:54Z [overcloud.AllNodesDeploySteps]: CREATE_COMPLETE  Stack CREATE completed successfully
2019-07-08 00:34:54Z [overcloud.AllNodesDeploySteps]: CREATE_COMPLETE  state changed
2019-07-08 00:34:54Z [overcloud]: CREATE_COMPLETE  Stack CREATE completed successfully
 
Stack overcloud CREATE_COMPLETE
 
Host 10.2.0.21 not found in /home/stack/.ssh/known_hosts
Started Mistral Workflow tripleo.deployment.v1.get_horizon_url. Execution ID: 471db146-68a2-4ee0-b9f3-6558ce7c33ad
Overcloud Endpoint: http://10.2.0.21:5000/
Overcloud Horizon Dashboard URL: http://10.2.0.21:80/dashboard
Overcloud rc file: /home/stack/overcloudrc
Overcloud Deployed
(undercloud) [stack@queensa ~]$

```

### Few debug commands to check why overcloud deployment has failed:

```
openstack software deployment show f0577832-2f6a-4fd9-b1e1-8a9d272e077f
openstack stack failures list overcloud --long

```

I hope this document helps in deploying Contrail 5.1 with RHOSP13. Please pass any feedback on this article to ssandeep@juniper.net