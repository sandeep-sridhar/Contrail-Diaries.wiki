
## How to add a RHEL Compute Node to an existing Ubuntu Cloud:

** This procedure below should not be tried on production environments. If in doubt, contact JTAC or the author **

The Ubuntu Cloud had the following nodes 

```
contrail64.juniper.net (cfgm/control/openstack/database/collector)

contrail65.juniper.net (compute)

```

Contrail 2.21.1 Build 22 Juno was installed on the above nodes. The base operating system and the kernel versions are below \:

```
root@contrail64:~# lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 14.04.2 LTS
Release:	14.04
Codename:	trusty

root@contrail64:~# uname -a
Linux contrail64 3.13.0-40-generic #69-Ubuntu SMP Thu Nov 13 17:53:56 UTC 2014 x86_64 x86_64 x86_64 GNU/Linux
```

RHEL node was readied to be added to the above Ubuntu Cloud as a compute node. The base operating system and the kernel version of the RHEL server is below \:

```
[root@contrail77 ~]# cat /etc/redhat-release
Red Hat Enterprise Linux Server release 7.2 (Maipo)

[root@contrail77 ~]# uname -a
Linux contrail77.juniper.net 3.10.0-229.el7.x86_64 #1 SMP Thu Jan 29 18:37:38 EST 2015 x86_64 x86_64 x86_64 GNU/Linux
```

On the RHEL node \:

```
[root@contrail77 ~]# subscription-manager register --username <user> --password <pwd>
The system has been registered with ID: e62c1cb5-6f47-47c3-84ce-043f21d45bfe

root@contrail77 ~]# subscription-manager register --username YYYYYYY --password XXXXXXX
The system has been registered with ID: bccddb70-ce29-4229-b894-f3edb10dc44e

[root@contrail77 ~]# subscription-manager list --available
+-------------------------------------------+
    Available Subscriptions
+-------------------------------------------+
Subscription Name:   Red Hat Enterprise Linux OpenStack Platform Self-Supported Business Partner NFR
Provides:            Red Hat Beta
                     Red Hat OpenStack Beta
                     Red Hat OpenStack Beta Certification Test Suite
                     Red Hat Software Collections (for RHEL Server)
                     Red Hat Ceph Storage MON
                     Red Hat Ceph Storage
                     Red Hat OpenStack
                     Red Hat Ceph Storage Calamari
                     Red Hat Enterprise MRG Messaging
                     Red Hat Enterprise Linux Server
                     Red Hat Enterprise Linux High Availability (for RHEL Server)
                     Red Hat Certification (for RHEL Server)
                     Red Hat Software Collections Beta (for RHEL Server)
                     Red Hat Enterprise Linux Load Balancer (for RHEL Server)
                     Red Hat OpenStack Certification Test Suite
SKU:                 SER0418
Contract:            10687969
Pool ID:             8a85f9814d46867a014d58249daf5566
Provides Management: Yes
Available:           1188
Suggested:           1
Service Level:       Self-Support
Service Type:        L1-L3
Subscription Type:   Standard
Ends:                04/28/2016
System Type:         Physical

Subscription Name:   Red Hat Enterprise Linux OpenStack Platform Self-Supported Business Partner NFR
Provides:            Red Hat Beta
                     Red Hat OpenStack Beta
                     Red Hat OpenStack Beta Certification Test Suite
                     Red Hat Software Collections (for RHEL Server)
                     Red Hat Ceph Storage MON
                     Red Hat Ceph Storage
                     Red Hat OpenStack
                     Red Hat Ceph Storage Calamari
                     Red Hat Enterprise MRG Messaging
                     Red Hat Enterprise Linux Server
                     Red Hat Enterprise Linux High Availability (for RHEL Server)
                     Red Hat Certification (for RHEL Server)
                     Red Hat Software Collections Beta (for RHEL Server)
                     Red Hat Enterprise Linux Load Balancer (for RHEL Server)
                     Red Hat OpenStack Certification Test Suite
SKU:                 SER0418
Contract:            10687969
Pool ID:             8a85f9814d46867a014d58249ddd5589
Provides Management: Yes
Available:           Unlimited
Suggested:           1
Service Level:       Self-Support
Service Type:        L1-L3
Subscription Type:   Standard
Ends:                04/28/2016
System Type:         Virtual

Note: The pool id from the output above should be used in the below commands.

[root@contrail77 ~]# subscription-manager subscribe --pool=8a85f9814d46867a014d58249ddd5589
Successfully attached a subscription for: Red Hat Enterprise Linux OpenStack Platform Self-Supported Business Partner NFR

[root@contrail77 ~]# subscription-manager attach --pool 8a85f9814d46867a014d58249ddd5589
This unit has already had the subscription matching pool ID '8a85f9814d46867a014d58249ddd5589' attached.

[root@contrail77 ~]# subscription-manager repos --enable=rhel-7-server-extras-rpms
Repository 'rhel-7-server-extras-rpms' is enabled for this system.

[root@contrail77 ~]# subscription-manager repos --enable=rhel-7-server-optional-rpms
Repository 'rhel-7-server-optional-rpms' is enabled for this system.

[root@contrail77 ~]# subscription-manager repos --enable=rhel-7-server-rpms
Repository 'rhel-7-server-rpms' is enabled for this system.

[root@contrail77 ~]# subscription-manager repos --enable=rhel-7-server-openstack-6.0-rpms
Repository 'rhel-7-server-openstack-6.0-rpms' is enabled for this system.

[root@contrail77 ~]# rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm
Retrieving http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm
warning: /var/tmp/rpm-tmp.yvaSkh: Header V4 RSA/SHA1 Signature, key ID 4bd6ec30: NOKEY
Preparing...                          ################################# [100%]
Updating / installing...
   1:puppetlabs-release-7-11          ################################# [100%]

[root@contrail77 ~]# cd /etc/yum.repos.d/

[root@contrail77 yum.repos.d]# ls
redhat.repo

[root@contrail77 yum.repos.d]# rm -rf /var/cache/yum/*

[root@contrail77 yum.repos.d]# yum install wget
Loaded plugins: product-id, subscription-manager
This system is registered to Red Hat Subscription Management, but is not receiving updates. You can use subscription-manager to assign subscriptions.
There are no enabled repos.
 Run "yum repolist all" to see the repos you have.
 You can enable repos with yum-config-manager --enable <repo>
[root@contrail77 yum.repos.d]# yum repolist all
Loaded plugins: product-id, subscription-manager
This system is registered to Red Hat Subscription Management, but is not receiving updates. You can use subscription-manager to assign subscriptions.
repolist: 0

[root@contrail77 yum.repos.d]# subscription-manager attach --auto
Installed Product Current Status:
Product Name: Red Hat Enterprise Linux Server
Status:       Subscribed

[root@contrail77 yum.repos.d]# yum repolist all
Loaded plugins: product-id, subscription-manager
rhel-7-server-rpms                                                                                                                      | 3.7 kB  00:00:00
rhel-7-server-rt-beta-rpms                                                                                                              | 3.8 kB  00:00:00
rhel-7-server-rt-rpms                                                                                                                   | 4.0 kB  00:00:00
rhel-ha-for-rhel-7-server-rpms                                                                                                          | 3.7 kB  00:00:00
(1/8): rhel-7-server-rt-beta-rpms/x86_64/group                                                                                          |  130 B  00:00:02
(2/8): rhel-7-server-rt-beta-rpms/x86_64/updateinfo                                                                                     |  238 B  00:00:02
(3/8): rhel-7-server-rpms/7Server/x86_64/primary_db                                                                                     |  19 MB  00:00:03
(4/8): rhel-7-server-rt-rpms/7Server/x86_64/group                                                                                       |  895 B  00:00:01
(5/8): rhel-7-server-rt-beta-rpms/x86_64/primary_db                                                                                     |  13 kB  00:00:01
(6/8): rhel-7-server-rt-rpms/7Server/x86_64/updateinfo                                                                                  |  21 kB  00:00:02
(7/8): rhel-7-server-rt-rpms/7Server/x86_64/primary_db                                                                                  |  39 kB  00:00:01
(8/8): rhel-ha-for-rhel-7-server-rpms/7Server/x86_64/primary_db                                                                         | 121 kB  00:00:02
(1/4): rhel-ha-for-rhel-7-server-rpms/7Server/x86_64/updateinfo                                                                         |  34 kB  00:00:01
(2/4): rhel-7-server-rpms/7Server/x86_64/updateinfo                                                                                     | 1.1 MB  00:00:01
(3/4): rhel-ha-for-rhel-7-server-rpms/7Server/x86_64/group_gz                                                                           | 3.4 kB  00:00:02
(4/4): rhel-7-server-rpms/7Server/x86_64/group_gz                                                                                       | 134 kB  00:00:03
repo id                                                          repo name                                                                      status
rh-gluster-3-client-for-rhel-7-server-debug-rpms/7Server/x86_64  Red Hat Storage Native Client for RHEL 7 (Debug RPMs)                          disabled
rh-gluster-3-client-for-rhel-7-server-rpms/7Server/x86_64        Red Hat Storage Native Client for RHEL 7 (RPMs)                                disabled
rh-gluster-3-client-for-rhel-7-server-source-rpms/7Server/x86_64 Red Hat Storage Native Client for RHEL 7 (Source RPMs)                         disabled
rhel-7-server-beta-debug-rpms/x86_64                             Red Hat Enterprise Linux 7 Server Beta (Debug RPMs)                            disabled
rhel-7-server-beta-rpms/x86_64                                   Red Hat Enterprise Linux 7 Server Beta (RPMs)                                  disabled
rhel-7-server-beta-source-rpms/x86_64                            Red Hat Enterprise Linux 7 Server Beta (Source RPMs)                           disabled
rhel-7-server-cert-beta-rpms/x86_64                              Red Hat Certification Beta (for RHEL 7 Server)                                 disabled
rhel-7-server-cert-beta-source-rpms/x86_64                       Red Hat Certification Beta (for RHEL 7 Server) (Source RPMs)                   disabled
rhel-7-server-cert-rpms/7Server/x86_64                           Red Hat Certification (for RHEL 7 Server)                                      disabled
rhel-7-server-cert-source-rpms/7Server/x86_64                    Red Hat Certification (for RHEL 7 Server) (Source RPMs)                        disabled
rhel-7-server-debug-rpms/7Server/x86_64                          Red Hat Enterprise Linux 7 Server (Debug RPMs)                                 disabled
rhel-7-server-extras-debug-rpms/x86_64                           Red Hat Enterprise Linux 7 Server - Extras (Debug RPMs)                        disabled
rhel-7-server-extras-rpms/x86_64                                 Red Hat Enterprise Linux 7 Server - Extras (RPMs)                              disabled
rhel-7-server-extras-source-rpms/x86_64                          Red Hat Enterprise Linux 7 Server - Extras (Source RPMs)                       disabled
rhel-7-server-fastrack-debug-rpms/x86_64                         Red Hat Enterprise Linux 7 Server - Fastrack (Debug RPMs)                      disabled
rhel-7-server-fastrack-rpms/x86_64                               Red Hat Enterprise Linux 7 Server - Fastrack (RPMs)                            disabled
rhel-7-server-fastrack-source-rpms/x86_64                        Red Hat Enterprise Linux 7 Server - Fastrack (Source RPMs)                     disabled
rhel-7-server-openstack-5.0-cts-debug-rpms/7Server/x86_64        Red Hat OpenStack 5.0 for RHEL 7 Certification Test Suite (Debug RPMs)         disabled
rhel-7-server-openstack-5.0-cts-rpms/7Server/x86_64              Red Hat OpenStack 5.0 for RHEL 7 Certification Test Suite (RPMs)               disabled
rhel-7-server-openstack-5.0-cts-source-rpms/7Server/x86_64       Red Hat OpenStack 5.0 for RHEL 7 Certification Test Suite (Source RPMs)        disabled
rhel-7-server-openstack-5.0-debug-rpms/7Server/x86_64            Red Hat OpenStack 5.0 for RHEL 7 (Debug RPMs)                                  disabled
rhel-7-server-openstack-5.0-rpms/7Server/x86_64                  Red Hat OpenStack 5.0 for RHEL 7 (RPMs)                                        disabled
rhel-7-server-openstack-5.0-source-rpms/7Server/x86_64           Red Hat OpenStack 5.0 for RHEL 7 (Source RPMs)                                 disabled
rhel-7-server-openstack-6.0-cts-debug-rpms/7Server/x86_64        Red Hat OpenStack 6.0 for RHEL 7 Certification Test Suite (Debug RPMs)         disabled
rhel-7-server-openstack-6.0-cts-rpms/7Server/x86_64              Red Hat OpenStack 6.0 for RHEL 7 Certification Test Suite (RPMs)               disabled
rhel-7-server-openstack-6.0-cts-source-rpms/7Server/x86_64       Red Hat OpenStack 6.0 for RHEL 7 Certification Test Suite (Source RPMs)        disabled
rhel-7-server-openstack-6.0-debug-rpms/7Server/x86_64            Red Hat OpenStack 6.0 for RHEL 7 (Debug RPMs)                                  disabled
rhel-7-server-openstack-6.0-installer-debug-rpms/7Server/x86_64  Red Hat OpenStack 6.0 for RHEL 7 Platform Installer (Debug RPMs)               disabled
rhel-7-server-openstack-6.0-installer-rpms/7Server/x86_64        Red Hat OpenStack 6.0 for RHEL 7 Platform Installer (RPMs)                     disabled
rhel-7-server-openstack-6.0-installer-source-rpms/7Server/x86_64 Red Hat OpenStack 6.0 for RHEL 7 Platform Installer (Source RPMs)              disabled
rhel-7-server-openstack-6.0-rpms/7Server/x86_64                  Red Hat OpenStack 6.0 for RHEL 7 (RPMs)                                        disabled
rhel-7-server-openstack-6.0-source-rpms/7Server/x86_64           Red Hat OpenStack 6.0 for RHEL 7 (Source RPMs)                                 disabled
rhel-7-server-openstack-7.0-debug-rpms/7Server/x86_64            Red Hat Enterprise Linux OpenStack Platform 7.0 for RHEL 7 (Debug RPMs)        disabled
rhel-7-server-openstack-7.0-director-debug-rpms/7Server/x86_64   Red Hat Enterprise Linux OpenStack Platform 7.0 director for RHEL 7 (Debug RPM disabled
rhel-7-server-openstack-7.0-director-rpms/7Server/x86_64         Red Hat Enterprise Linux OpenStack Platform 7.0 director for RHEL 7 (RPMs)     disabled
rhel-7-server-openstack-7.0-director-source-rpms/7Server/x86_64  Red Hat Enterprise Linux OpenStack Platform 7.0 director for RHEL 7 (Source RP disabled
rhel-7-server-openstack-7.0-optools-debug-rpms/7Server/x86_64    Red Hat Enterprise Linux OpenStack Platform 7.0 Operational Tools for RHEL 7 ( disabled
rhel-7-server-openstack-7.0-optools-rpms/7Server/x86_64          Red Hat Enterprise Linux OpenStack Platform 7.0 Operational Tools for RHEL 7 ( disabled
rhel-7-server-openstack-7.0-optools-source-rpms/7Server/x86_64   Red Hat Enterprise Linux OpenStack Platform 7.0 Operational Tools for RHEL 7 ( disabled
rhel-7-server-openstack-7.0-rpms/7Server/x86_64                  Red Hat Enterprise Linux OpenStack Platform 7.0 for RHEL 7 (RPMs)              disabled
rhel-7-server-openstack-7.0-source-rpms/7Server/x86_64           Red Hat Enterprise Linux OpenStack Platform 7.0 for RHEL 7 (Source RPMs)       disabled
rhel-7-server-openstack-7.0-tools-debug-rpms/7Server/x86_64      Red Hat OpenStack Tools 7.0 for Red Hat Enterprise Linux 7 Server (Debug RPMs) disabled
rhel-7-server-openstack-7.0-tools-rpms/7Server/x86_64            Red Hat OpenStack Tools 7.0 for Red Hat Enterprise Linux 7 Server (RPMs)       disabled
rhel-7-server-openstack-7.0-tools-source-rpms/7Server/x86_64     Red Hat OpenStack Tools 7.0 for Red Hat Enterprise Linux 7 Server (Source RPMs disabled
rhel-7-server-openstack-beta-cts-debug-rpms/x86_64               Red Hat OpenStack Beta Certification Test Suite for Server 7 (Debug RPMs)      disabled
rhel-7-server-openstack-beta-cts-rpms/x86_64                     Red Hat OpenStack Beta Certification Test Suite for Server 7 (RPMs)            disabled
rhel-7-server-openstack-beta-cts-source-rpms/x86_64              Red Hat OpenStack Beta Certification Test Suite for Server 7 (Source RPMs)     disabled
rhel-7-server-openstack-beta-debug-rpms/x86_64                   Red Hat OpenStack Beta for Server 7 (Debug RPMs)                               disabled
rhel-7-server-openstack-beta-rpms/x86_64                         Red Hat OpenStack Beta for Server 7 (RPMs)                                     disabled
rhel-7-server-openstack-beta-source-rpms/x86_64                  Red Hat OpenStack Beta for Server 7 (Source RPMs)                              disabled
rhel-7-server-optional-beta-debug-rpms/x86_64                    Red Hat Enterprise Linux 7 Server - Optional Beta (Debug RPMs)                 disabled
rhel-7-server-optional-beta-rpms/x86_64                          Red Hat Enterprise Linux 7 Server - Optional Beta (RPMs)                       disabled
rhel-7-server-optional-beta-source-rpms/x86_64                   Red Hat Enterprise Linux 7 Server - Optional Beta (Source RPMs)                disabled
rhel-7-server-optional-debug-rpms/7Server/x86_64                 Red Hat Enterprise Linux 7 Server - Optional (Debug RPMs)                      disabled
rhel-7-server-optional-fastrack-debug-rpms/x86_64                Red Hat Enterprise Linux 7 Server - Optional Fastrack (Debug RPMs)             disabled
rhel-7-server-optional-fastrack-rpms/x86_64                      Red Hat Enterprise Linux 7 Server - Optional Fastrack (RPMs)                   disabled
rhel-7-server-optional-fastrack-source-rpms/x86_64               Red Hat Enterprise Linux 7 Server - Optional Fastrack (Source RPMs)            disabled
rhel-7-server-optional-rpms/7Server/x86_64                       Red Hat Enterprise Linux 7 Server - Optional (RPMs)                            disabled
rhel-7-server-optional-source-rpms/7Server/x86_64                Red Hat Enterprise Linux 7 Server - Optional (Source RPMs)                     disabled
rhel-7-server-rh-common-beta-debug-rpms/x86_64                   Red Hat Enterprise Linux 7 Server - RH Common Beta (Debug RPMs)                disabled
rhel-7-server-rh-common-beta-rpms/x86_64                         Red Hat Enterprise Linux 7 Server - RH Common Beta (RPMs)                      disabled
rhel-7-server-rh-common-beta-source-rpms/x86_64                  Red Hat Enterprise Linux 7 Server - RH Common Beta (Source RPMs)               disabled
rhel-7-server-rh-common-debug-rpms/7Server/x86_64                Red Hat Enterprise Linux 7 Server - RH Common (Debug RPMs)                     disabled
rhel-7-server-rh-common-rpms/7Server/x86_64                      Red Hat Enterprise Linux 7 Server - RH Common (RPMs)                           disabled
rhel-7-server-rh-common-source-rpms/7Server/x86_64               Red Hat Enterprise Linux 7 Server - RH Common (Source RPMs)                    disabled
rhel-7-server-rhceph-1.2-calamari-debug-rpms/7Server/x86_64      Red Hat Ceph Storage Calamari 1.2 for Red Hat Enterprise Linux 7 Server (Debug disabled
rhel-7-server-rhceph-1.2-calamari-rpms/7Server/x86_64            Red Hat Ceph Storage Calamari 1.2 for Red Hat Enterprise Linux 7 Server (RPMs) disabled
rhel-7-server-rhceph-1.2-calamari-source-rpms/7Server/x86_64     Red Hat Ceph Storage Calamari 1.2 for Red Hat Enterprise Linux 7 Server (Sourc disabled
rhel-7-server-rhceph-1.2-installer-debug-rpms/7Server/x86_64     Red Hat Ceph Storage Installer 1.2 for Red Hat Enterprise Linux 7 Server (Debu disabled
rhel-7-server-rhceph-1.2-installer-rpms/7Server/x86_64           Red Hat Ceph Storage Installer 1.2 for Red Hat Enterprise Linux 7 Server (RPMs disabled
rhel-7-server-rhceph-1.2-installer-source-rpms/7Server/x86_64    Red Hat Ceph Storage Installer 1.2 for Red Hat Enterprise Linux 7 Server (Sour disabled
rhel-7-server-rhceph-1.2-mon-debug-rpms/7Server/x86_64           Red Hat Ceph Storage MON 1.2 for Red Hat Enterprise Linux 7 Server (Debug RPMs disabled
rhel-7-server-rhceph-1.2-mon-rpms/7Server/x86_64                 Red Hat Ceph Storage MON 1.2 for Red Hat Enterprise Linux 7 Server (RPMs)      disabled
rhel-7-server-rhceph-1.2-mon-source-rpms/7Server/x86_64          Red Hat Ceph Storage MON 1.2 for Red Hat Enterprise Linux 7 Server (Source RPM disabled
rhel-7-server-rhceph-1.3-calamari-debug-rpms/7Server/x86_64      Red Hat Ceph Storage Calamari 1.3 for Red Hat Enterprise Linux 7 Server (Debug disabled
rhel-7-server-rhceph-1.3-calamari-rpms/7Server/x86_64            Red Hat Ceph Storage Calamari 1.3 for Red Hat Enterprise Linux 7 Server (RPMs) disabled
rhel-7-server-rhceph-1.3-calamari-source-rpms/7Server/x86_64     Red Hat Ceph Storage Calamari 1.3 for Red Hat Enterprise Linux 7 Server (Sourc disabled
rhel-7-server-rhceph-1.3-installer-debug-rpms/7Server/x86_64     Red Hat Ceph Storage Installer 1.3 for Red Hat Enterprise Linux 7 Server (Debu disabled
rhel-7-server-rhceph-1.3-installer-rpms/7Server/x86_64           Red Hat Ceph Storage Installer 1.3 for Red Hat Enterprise Linux 7 Server (RPMs disabled
rhel-7-server-rhceph-1.3-installer-source-rpms/7Server/x86_64    Red Hat Ceph Storage Installer 1.3 for Red Hat Enterprise Linux 7 Server (Sour disabled
rhel-7-server-rhceph-1.3-mon-debug-rpms/7Server/x86_64           Red Hat Ceph Storage MON 1.3 for Red Hat Enterprise Linux 7 Server (Debug RPMs disabled
rhel-7-server-rhceph-1.3-mon-rpms/7Server/x86_64                 Red Hat Ceph Storage MON 1.3 for Red Hat Enterprise Linux 7 Server (RPMs)      disabled
rhel-7-server-rhceph-1.3-mon-source-rpms/7Server/x86_64          Red Hat Ceph Storage MON 1.3 for Red Hat Enterprise Linux 7 Server (Source RPM disabled
rhel-7-server-rhceph-1.3-tools-debug-rpms/7Server/x86_64         Red Hat Ceph Storage Tools 1.3 for Red Hat Enterprise Linux 7 Server (Debug RP disabled
rhel-7-server-rhceph-1.3-tools-rpms/7Server/x86_64               Red Hat Ceph Storage Tools 1.3 for Red Hat Enterprise Linux 7 Server (RPMs)    disabled
rhel-7-server-rhceph-1.3-tools-source-rpms/7Server/x86_64        Red Hat Ceph Storage Tools 1.3 for Red Hat Enterprise Linux 7 Server (Source R disabled
rhel-7-server-rhn-tools-beta-debug-rpms/x86_64                   RHN Tools for Red Hat Enterprise Linux 7 Server Beta (Debug RPMs)              disabled
rhel-7-server-rhn-tools-beta-rpms/x86_64                         RHN Tools for Red Hat Enterprise Linux 7 Server Beta (RPMs)                    disabled
rhel-7-server-rhn-tools-beta-source-rpms/x86_64                  RHN Tools for Red Hat Enterprise Linux 7 Server Beta (Source RPMs)             disabled
rhel-7-server-rhn-tools-debug-rpms/7Server/x86_64                RHN Tools for Red Hat Enterprise Linux 7 Server (Debug RPMs)                   disabled
rhel-7-server-rhn-tools-rpms/7Server/x86_64                      RHN Tools for Red Hat Enterprise Linux 7 Server (RPMs)                         disabled
rhel-7-server-rhn-tools-source-rpms/7Server/x86_64               RHN Tools for Red Hat Enterprise Linux 7 Server (Source RPMs)                  disabled
rhel-7-server-rpms/7Server/x86_64                                Red Hat Enterprise Linux 7 Server (RPMs)                                       enabled: 10,154
rhel-7-server-rt-beta-debug-rpms/x86_64                          Red Hat Enterprise Linux for Real Time Beta (RHEL 7 Server) (Debug RPMs)       disabled
rhel-7-server-rt-beta-rpms/x86_64                                Red Hat Enterprise Linux for Real Time Beta (RHEL 7 Server) (RPMs)             enabled:     15
rhel-7-server-rt-beta-source-rpms/x86_64                         Red Hat Enterprise Linux for Real Time Beta (RHEL 7 Server) (Source RPMs)      disabled
rhel-7-server-rt-debug-rpms/7Server/x86_64                       Red Hat Enterprise Linux for Real Time (RHEL 7 Server) (Debug RPMs)            disabled
rhel-7-server-rt-rpms/7Server/x86_64                             Red Hat Enterprise Linux for Real Time (RHEL 7 Server) (RPMs)                  enabled:     78
rhel-7-server-rt-source-rpms/7Server/x86_64                      Red Hat Enterprise Linux for Real Time (RHEL 7 Server) (Source RPMs)           disabled
rhel-7-server-satellite-tools-6-beta-debug-rpms/x86_64           Red Hat Satellite Tools 6 Beta (for RHEL 7 Server) (Debug RPMs)                disabled
rhel-7-server-satellite-tools-6-beta-rpms/x86_64                 Red Hat Satellite Tools 6 Beta (for RHEL 7 Server) (RPMs)                      disabled
rhel-7-server-satellite-tools-6-beta-source-rpms/x86_64          Red Hat Satellite Tools 6 Beta (for RHEL 7 Server) (Source RPMs)               disabled
rhel-7-server-satellite-tools-6.1-debug-rpms/x86_64              Red Hat Satellite Tools 6.1 (for RHEL 7 Server) (Debug RPMs)                   disabled
rhel-7-server-satellite-tools-6.1-rpms/x86_64                    Red Hat Satellite Tools 6.1 (for RHEL 7 Server) (RPMs)                         disabled
rhel-7-server-satellite-tools-6.1-source-rpms/x86_64             Red Hat Satellite Tools 6.1 (for RHEL 7 Server) (Source RPMs)                  disabled
rhel-7-server-source-rpms/7Server/x86_64                         Red Hat Enterprise Linux 7 Server (Source RPMs)                                disabled
rhel-7-server-supplementary-beta-debug-rpms/x86_64               Red Hat Enterprise Linux 7 Server - Supplementary Beta (Debug RPMs)            disabled
rhel-7-server-supplementary-beta-rpms/x86_64                     Red Hat Enterprise Linux 7 Server - Supplementary Beta (RPMs)                  disabled
rhel-7-server-supplementary-beta-source-rpms/x86_64              Red Hat Enterprise Linux 7 Server - Supplementary Beta (Source RPMs)           disabled
rhel-7-server-supplementary-debug-rpms/7Server/x86_64            Red Hat Enterprise Linux 7 Server - Supplementary (Debug RPMs)                 disabled
rhel-7-server-supplementary-rpms/7Server/x86_64                  Red Hat Enterprise Linux 7 Server - Supplementary (RPMs)                       disabled
rhel-7-server-supplementary-source-rpms/7Server/x86_64           Red Hat Enterprise Linux 7 Server - Supplementary (Source RPMs)                disabled
rhel-7-server-v2vwin-1-debug-rpms/7Server/x86_64                 Red Hat Virt V2V Tool for RHEL 7 (Debug RPMs)                                  disabled
rhel-7-server-v2vwin-1-rpms/7Server/x86_64                       Red Hat Virt V2V Tool for RHEL 7 (RPMs)                                        disabled
rhel-7-server-v2vwin-1-source-rpms/7Server/x86_64                Red Hat Virt V2V Tool for RHEL 7 (Source RPMs)                                 disabled
rhel-ha-for-rhel-7-server-beta-debug-rpms/x86_64                 Red Hat Enterprise Linux High Availability (for RHEL 7 Server) Beta (Debug RPM disabled
rhel-ha-for-rhel-7-server-beta-rpms/x86_64                       Red Hat Enterprise Linux High Availability (for RHEL 7 Server) Beta (RPMs)     disabled
rhel-ha-for-rhel-7-server-beta-source-rpms/x86_64                Red Hat Enterprise Linux High Availability (for RHEL 7 Server) Beta (Source RP disabled
rhel-ha-for-rhel-7-server-debug-rpms/7Server/x86_64              Red Hat Enterprise Linux High Availability (for RHEL 7 Server) (Debug RPMs)    disabled
rhel-ha-for-rhel-7-server-fastrack-debug-rpms/x86_64             Red Hat Enterprise Linux High Availability (for RHEL 7 Server) - Fastrack (Deb disabled
rhel-ha-for-rhel-7-server-fastrack-rpms/x86_64                   Red Hat Enterprise Linux High Availability (for RHEL 7 Server) - Fastrack (RPM disabled
rhel-ha-for-rhel-7-server-fastrack-source-rpms/x86_64            Red Hat Enterprise Linux High Availability (for RHEL 7 Server) - Fastrack (Sou disabled
rhel-ha-for-rhel-7-server-rpms/7Server/x86_64                    Red Hat Enterprise Linux High Availability (for RHEL 7 Server) (RPMs)          enabled:    190
rhel-ha-for-rhel-7-server-source-rpms/7Server/x86_64             Red Hat Enterprise Linux High Availability (for RHEL 7 Server) (Source RPMs)   disabled
rhel-server-rhscl-7-beta-debug-rpms/x86_64                       Red Hat Software Collections Beta Debug RPMs for Red Hat Enterprise Linux 7 Se disabled
rhel-server-rhscl-7-beta-rpms/x86_64                             Red Hat Software Collections Beta RPMs for Red Hat Enterprise Linux 7 Server   disabled
rhel-server-rhscl-7-beta-source-rpms/x86_64                      Red Hat Software Collections Beta Source RPMs for Red Hat Enterprise Linux 7 S disabled
rhel-server-rhscl-7-debug-rpms/7Server/x86_64                    Red Hat Software Collections Debug RPMs for Red Hat Enterprise Linux 7 Server  disabled
rhel-server-rhscl-7-eus-debug-rpms/7Server/x86_64                Red Hat Software Collections Debug RPMs for Red Hat Enterprise Linux 7 RHEL 7  disabled
rhel-server-rhscl-7-eus-rpms/7Server/x86_64                      Red Hat Software Collections RPMs for Red Hat Enterprise Linux 7 RHEL 7 Server disabled
rhel-server-rhscl-7-eus-source-rpms/7Server/x86_64               Red Hat Software Collections Source RPMs for Red Hat Enterprise Linux 7 RHEL 7 disabled
rhel-server-rhscl-7-rpms/7Server/x86_64                          Red Hat Software Collections RPMs for Red Hat Enterprise Linux 7 Server        disabled
rhel-server-rhscl-7-source-rpms/7Server/x86_64                   Red Hat Software Collections Source RPMs for Red Hat Enterprise Linux 7 Server disabled
rhel-x86_64-server-7-mrg-messaging-2-debug-rpms/x86_64           Red Hat Enterprise MRG Messaging 2 for RHEL 7 (Debug RPMs)                     disabled
rhel-x86_64-server-7-mrg-messaging-2-rpms/x86_64                 Red Hat Enterprise MRG Messaging 2 for RHEL 7 (RPMs)                           disabled
rhel-x86_64-server-7-mrg-messaging-2-source-rpms/x86_64          Red Hat Enterprise MRG Messaging 2 for RHEL 7 (Source RPMs)                    disabled
repolist: 10,437

[root@contrail77 yum.repos.d]# wget http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
--2016-02-16 16:58:57--  http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
Resolving dl.fedoraproject.org (dl.fedoraproject.org)... 209.132.181.26, 209.132.181.27, 209.132.181.25, ...
Connecting to dl.fedoraproject.org (dl.fedoraproject.org)|209.132.181.26|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 14524 (14K) [application/x-rpm]
Saving to: ‘epel-release-7-5.noarch.rpm’

100%[============================================================================================>] 14,524      65.7KB/s   in 0.2s

2016-02-16 16:58:58 (65.7 KB/s) - ‘epel-release-7-5.noarch.rpm’ saved [14524/14524]

[root@contrail77 yum.repos.d]# rpm -Uvh epel-release-7*.rpm
warning: epel-release-7-5.noarch.rpm: Header V3 RSA/SHA256 Signature, key ID 352c64e5: NOKEY
Preparing...                          ################################# [100%]
Updating / installing...
   1:epel-release-7-5                 ################################# [100%]

[root@contrail77 yum.repos.d]# subscription-manager list --available
No available subscription pools to list

[root@contrail77 yum.repos.d]# subscription-manager repos --enable=rhel-7-server-extras-rpms
dRepository 'rhel-7-server-extras-rpms' is enabled for this system.

[root@contrail77 yum.repos.d]# subscription-manager repos --enable=rhel-7-server-optional-rpms
Repository 'rhel-7-server-optional-rpms' is enabled for this system.

[root@contrail77 yum.repos.d]# subscription-manager repos --enable=rhel-7-server-rpms
Repository 'rhel-7-server-rpms' is enabled for this system.

[root@contrail77 yum.repos.d]# subscription-manager repos --enable=rhel-7-server-openstack-6.0-rpms
Repository 'rhel-7-server-openstack-6.0-rpms' is enabled for this system.

[root@contrail77 yum.repos.d]# rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm
Retrieving http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm
warning: /var/tmp/rpm-tmp.vhV0Gq: Header V4 RSA/SHA1 Signature, key ID 4bd6ec30: NOKEY
Preparing...                          ################################# [100%]
Updating / installing...
   1:puppetlabs-release-7-11          ################################# [100%]
```

## On RHEL Compute Node :

[root@contrail77 yum.repos.d]# yum --disablerepo=* localinstall /tmp/contrail-install-packages-2.21-95~juno.el7.noarch.rpm			 
[root@contrail77 yum.repos.d]# cd /opt/contrail/contrail_packages; ./setup.sh


## On CFGM Node \:

1. Modify the testbed to include the new RHEL Compute information.
2. fab add_vrouter_node:root@10.204.74.77

## On RHEL Compute Node \:

```
[root@contrail77 ~]#openstack-config --set /etc/nova/nova.conf DEFAULT network_api_class nova_contrail_vif.contrailvif.ContrailNetworkAPI

[root@contrail77 ~]# service openstack-nova-compute restart
Redirecting to /bin/systemctl restart  openstack-nova-compute.service
```

## Verify the status of openstack and contrail services once the add_vrouter_node completes.

```
[root@contrail77 ~]# contrail-status
== Contrail vRouter ==
supervisor-vrouter:           active
contrail-vrouter-agent        active
contrail-vrouter-nodemgr      active

[root@contrail77 ~]# openstack-status
== Nova services ==
openstack-nova-api:                     inactive  (disabled on boot)
openstack-nova-compute:                 active
openstack-nova-network:                 inactive  (disabled on boot)
openstack-nova-scheduler:               inactive  (disabled on boot)
== Support services ==
dbus:                                   active
Warning novarc not sourced
```

You can use the following command to force a VM instance to be spawned on the RHEL Compute Node.

```
nova boot --image c2eaa8d9-e056-476d-923b-e22228869287 --flavor m1.medium --availability-zone nova:contrail77.juniper.net ubuntuC
```

nova-compute.log might show a stack trace like below \:

```
2016-02-18 02:38:00.947 4629 TRACE oslo.messaging.rpc.dispatcher IncompatibleObjectVersion: Version 1.1 of InstanceNUMATopology is not supported
2016-02-18 02:38:00.947 4629 TRACE oslo.messaging.rpc.dispatcher
2016-02-18 02:38:00.947 4629 TRACE oslo.messaging.rpc.dispatcher
2016-02-18 02:39:31.510 4629 WARNING nova.virt.disk.vfs.guestfs [-] Failed to close augeas aug_close: do_aug_close: you must call 'aug-init' first to initialize Augeas
```

This is due to the mismatch in between the oslo messaging packages used by nova-compute on RHEL and nova on CFGM. To fix this issue, we can force install oslo messaging packages on all servers \:

```
pip install --force-reinstall oslo.messaging==1.4.1
```

This should be followed by reboot of the nodes. Once the nodes are back up and running, you can try spawning instances on the newly added RHEL compute to see if it is successful.