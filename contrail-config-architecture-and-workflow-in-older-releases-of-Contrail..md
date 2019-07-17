# contrail-config architecture and work flows in case of distributed systems. 

Note: contrail-config architecture has evolved over releases with few components being deprecated (for e.g discovery, if-map etc). This is written keeping in mind R2.21.x which NTT production cloud is running. 

![Screen_Shot_2018-02-28_at_3.01.11_PM](/uploads/e75b573eba98c9cc31670bf18865b945/Screen_Shot_2018-02-28_at_3.01.11_PM.png)

The figure above shows two configuration nodes in HA with various sub-systems. 

### Step-by-Step details as to how a high-level data in JSON format coming in is converted to a low-level data to be finally consumed by the vRouter

#### Step 1:
 * High level data in the form of JSON reaches haproxy (simple example is creation of virtual network through REST API from Northbound or Contrail WebUI).
 * haproxy selects one REST API Server out of the available list. In this example, let us assume it is the REST API server in Configuration Node 1.
     
![Screen_Shot_2018-03-01_at_8.30.26_AM](/uploads/9d40c40705f6cf6e79608725f0751f9c/Screen_Shot_2018-03-01_at_8.30.26_AM.png)

#### Step 2:
 * The selected REST API Server from Configuration Node 1 stores this high-level data into Cassandra Database. 

![Screen_Shot_2018-03-01_at_8.32.43_AM](/uploads/38ffc03be78856d177cf91ecd20c45f1/Screen_Shot_2018-03-01_at_8.32.43_AM.png)

#### Step 3:
 * The REST API Server has to now send a message notifying rabbitmq of this change. 
 *  To do this, REST API sends a notification to VIP of rabbitmq through haproxy.

![Screen_Shot_2018-03-01_at_8.35.39_AM](/uploads/56d0795de044c2a22216786dcfd0ff18/Screen_Shot_2018-03-01_at_8.35.39_AM.png)

#### Step 4:
 * haproxy chooses a rabbitmq in the cluster to write the message that it got from REST API Server in Step 3b)
 * In this example, let us assume it is rabbitmq of Configuration Node 1.

![Screen_Shot_2018-03-01_at_8.37.32_AM](/uploads/fa852138ffc3b3db8aa0a7f370cc2ab5/Screen_Shot_2018-03-01_at_8.37.32_AM.png)

#### Step 5:
 * rabbitmq takes the responsibility of copying this notification to other rabbitmq instances in the cluster

![Screen_Shot_2018-03-01_at_8.43.01_AM](/uploads/48dd6cb130fed454319a14240156198d/Screen_Shot_2018-03-01_at_8.43.01_AM.png)

#### Step 6:
 * REST API Servers in each configuration node will keep listening to the local rabbitmq instance. 
 * Therefore, all REST API Server will be notified about this change by their local rabbitmq instance.

![Screen_Shot_2018-03-01_at_8.46.27_AM](/uploads/0920f78984c73b8586c58791cab6725d/Screen_Shot_2018-03-01_at_8.46.27_AM.png)

#### Step 7:
 * All REST API Servers will start reading high-level data from the Cassandra database. 

![Screen_Shot_2018-03-01_at_8.47.24_AM](/uploads/50cbc59021246c01c89bbf0c96898e74/Screen_Shot_2018-03-01_at_8.47.24_AM.png)

#### Step 8:
 * Post reading high-level data from the Cassandra database, the REST API server sends this high-level data to its local IF-MAP server.
 * IF-MAP stores this high-level data onto its database. 

![Screen_Shot_2018-03-01_at_8.49.00_AM](/uploads/39cbd7460b855be66ec4d5605701b1f4/Screen_Shot_2018-03-01_at_8.49.00_AM.png)

#### Step 9:
 * It should be noted that, one of the schema-transformer in the cluster will be active. Other than svc-monitor, schema-transformer in contrail-config follows active-standby architecture. The rest of the subsystems in contrail-config is active-active. 
 * The config node hosting the active schema-transformer gets the high-level data from its IF-MAP server.
 * The active schema-transformer on receiving this data takes responsibility of converting this high-level data to low-level data. 
 * In our example, schema-transformer on Configuration Node 1 is active and hence participating in the conversion process. 

![Screen_Shot_2018-03-01_at_8.52.51_AM](/uploads/3eb19f47d9c1b5b667a794636a6dacbc/Screen_Shot_2018-03-01_at_8.52.51_AM.png)

#### Step 10:
 * Post converting high-level data to low-level data, active schema-transformer has to send low-level data to REST API Server. 
 * To do this, active schema-transformer sends low-level data to the VIP of REST API Server via haproxy. 

![Screen_Shot_2018-03-01_at_8.55.28_AM](/uploads/b0d89e479c6370b9c25cde8f34dc016c/Screen_Shot_2018-03-01_at_8.55.28_AM.png)

#### Step 11:
 * haproxy sends low-level data to REST API Server.

![Screen_Shot_2018-03-01_at_8.58.37_AM](/uploads/ec00b5a0dbfb22c714b72eacbb9bc43c/Screen_Shot_2018-03-01_at_8.58.37_AM.png)

#### Step 12:
 * The REST API Server writes the low-level data to Cassandra database.

![Screen_Shot_2018-03-01_at_9.28.17_AM](/uploads/5b79c55703ca7b3523f59d29f3a701a9/Screen_Shot_2018-03-01_at_9.28.17_AM.png)

#### Step 13:
 * Now that the low-level data is available, the next step is to inform all REST API Server in the cluster about the availability. 
 * For this, REST API Server that wrote the low-level data to Cassandra sends notification to VIP of rabbitmq through haproxy. 

![Screen_Shot_2018-03-01_at_9.32.13_AM](/uploads/83c5001bba166d5ddb8881a7dd4475ce/Screen_Shot_2018-03-01_at_9.32.13_AM.png)

#### Step 14:
 * haproxy in turn chooses a rabbitmq instance in the cluster to write this notification. 
 * In our example, it is rabbitmq instance running in Configuration Node 2. 

![Screen_Shot_2018-03-01_at_9.33.20_AM](/uploads/1d28bcbcd8f9f68b4717e321a55025fa/Screen_Shot_2018-03-01_at_9.33.20_AM.png)

#### Step 15:
 * rabbitmq on Configuration Node 2 now copies this notification to other rabbitmq instances in the cluster. 

![Screen_Shot_2018-03-01_at_9.34.06_AM](/uploads/c23fa248f261c11b53c625b4903a9718/Screen_Shot_2018-03-01_at_9.34.06_AM.png)

#### Step 16:
 * All REST API Servers are notified now as they would be listening to their respective local rabbitmq instances. 

![Screen_Shot_2018-03-01_at_9.34.47_AM](/uploads/b7173703806d57ff02026d293a02130c/Screen_Shot_2018-03-01_at_9.34.47_AM.png)

#### Step 17:
 * Now, all REST API Servers know that low-level data is available in the Cassandra database. 
 * The REST API Servers start reading the low-level data from the Cassandra database to eventually feed that data to local IF-MAP server. 

![Screen_Shot_2018-03-01_at_9.37.26_AM](/uploads/659c4246e81a58ec2508085c8d9bad5a/Screen_Shot_2018-03-01_at_9.37.26_AM.png)

#### Step 18:
 * REST API server (post-reading from Cassandra) writes this low-level data to IF-MAP server.

![Screen_Shot_2018-03-01_at_9.38.25_AM](/uploads/28464450bfec9263988e21556c25f54b/Screen_Shot_2018-03-01_at_9.38.25_AM.png)

#### Step 19:
 * Now that IF-MAP Server on contrail-config has low-level data, the same needs to be propagated to contrail-control. 
 * contrail-control has IF-MAP Client which consumes this low-level data from IF-MAP server. 
 * IF-MAP Client also takes the responsibility of sending this data to connected vRouter (through XMPP) and to its BGP neighbours. 

![Screen_Shot_2018-03-01_at_9.40.36_AM](/uploads/6909770d5eae781fe0d7d781c7b379f3/Screen_Shot_2018-03-01_at_9.40.36_AM.png)

This is the contrail-config architecture and internal workings in R2.21.x. If there are any changes required or if you come across something that is not accurate, please send an email to ssandeep@juniper.net 


     