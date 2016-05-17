### This document describes Neutron based Load Balancer implementation which uses HaProxy in a netns instance. 

Note: This is just a sample and users can have their own load balancer instances from other vendors in Contrail. For such configurations, we don't use neutron load balancer and we use service chaining instead. 

### A simple topology to demonstrate neutron based LbaaS. 

| Client VM             | VIP/LB        | Server Pool  |
| ----------------------|:-------------:|:------------:|
|                       |               | 10.1.1.4     |
| 20.1.1.4              | 20.1.1.3      | 10.1.1.5     |
|                       |               | 10.1.1.6     |

### Configuration of LbaaS

Creating a Load Balancer

Use the following steps to create a load balancer in Contrail.

#### Creation of VIP Network.

```neutron net-create vipnet```
```neutron subnet-create –-name vipsubnet vipnet 20.1.1.0/24```

#### Creation of a pool network.

```neutron net-create poolnet```
```neutron subnet-create --name poolsubnet poolnet 10.1.1.0/24```

#### Creation of a pool for HTTP.
```neutron lb-pool-create --lb-method ROUND_ROBIN --name mypool --protocol HTTP --subnet-id poolsubnet```

#### Add members to the pool.
```neutron lb-member-create --address 10.1.1.4 --protocol-port 80 mypool```
```neutron lb-member-create --address 10.1.1.5 --protocol-port 80 mypool```
```neutron lb-member-create --address 10.1.1.6 --protocol-port 80 mypool```

#### Creation of VIP for HTTP and associate it to the pool.
````neutron lb-vip-create --name myvip --protocol-port 80 --protocol HTTP--subnet-id vipsubnet mypool```



