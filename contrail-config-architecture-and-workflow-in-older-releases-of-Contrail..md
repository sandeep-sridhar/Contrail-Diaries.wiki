# contrail-config architecture and work flows in case of distributed systems. 

Note: contrail-config architecture has evolved over releases with few components being deprecated (for e.g discovery, if-map etc). This is written keeping in mind R2.21.x which NTT production cloud is running. 

The figure above shows two configuration nodes in HA with various sub-systems. 

<img width="597" alt="Intro_Topology" src="https://user-images.githubusercontent.com/16658725/61348306-bbffe980-a87d-11e9-9bdc-bc109b10d120.png">

### Step-by-Step details as to how a high-level data in JSON format coming in is converted to a low-level data to be finally consumed by the vRouter

#### Step 1:
 * High level data in the form of JSON reaches haproxy (simple example is creation of virtual network through REST API from Northbound or Contrail WebUI).
 * haproxy selects one REST API Server out of the available list. In this example, let us assume it is the REST API server in Configuration Node 1.
     
<img width="655" alt="Step1" src="https://user-images.githubusercontent.com/16658725/61347839-0da77480-a87c-11e9-922b-71ab9179e3d4.png">

#### Step 2:
 * The selected REST API Server from Configuration Node 1 stores this high-level data into Cassandra Database. 

<img width="672" alt="Step2" src="https://user-images.githubusercontent.com/16658725/61347840-0e400b00-a87c-11e9-98e7-537ae4233bd5.png">

#### Step 3:
 * The REST API Server has to now send a message notifying rabbitmq of this change. 
 *  To do this, REST API sends a notification to VIP of rabbitmq through haproxy.

<img width="670" alt="Step3" src="https://user-images.githubusercontent.com/16658725/61347841-0e400b00-a87c-11e9-9422-52b8a7d96bfd.png">

#### Step 4:
 * haproxy chooses a rabbitmq in the cluster to write the message that it got from REST API Server in Step 3b)
 * In this example, let us assume it is rabbitmq of Configuration Node 1.

<img width="688" alt="Step4" src="https://user-images.githubusercontent.com/16658725/61347842-0e400b00-a87c-11e9-83f4-6d8db7fd9ac7.png">

#### Step 5:
 * rabbitmq takes the responsibility of copying this notification to other rabbitmq instances in the cluster

<img width="675" alt="Step5" src="https://user-images.githubusercontent.com/16658725/61347843-0ed8a180-a87c-11e9-808e-0e373185937a.png">

#### Step 6:
 * REST API Servers in each configuration node will keep listening to the local rabbitmq instance. 
 * Therefore, all REST API Server will be notified about this change by their local rabbitmq instance.

<img width="674" alt="Step6" src="https://user-images.githubusercontent.com/16658725/61347844-0ed8a180-a87c-11e9-9428-5c99401d861d.png">

#### Step 7:
 * All REST API Servers will start reading high-level data from the Cassandra database. 

<img width="674" alt="Step7" src="https://user-images.githubusercontent.com/16658725/61347846-0ed8a180-a87c-11e9-9f35-dfa87e0263ed.png">

#### Step 8:
 * Post reading high-level data from the Cassandra database, the REST API server sends this high-level data to its local IF-MAP server.
 * IF-MAP stores this high-level data onto its database. 

<img width="693" alt="Step8" src="https://user-images.githubusercontent.com/16658725/61347847-0f713800-a87c-11e9-90f0-075409020993.png">

#### Step 9:
 * It should be noted that, one of the schema-transformer in the cluster will be active. Other than svc-monitor, schema-transformer in contrail-config follows active-standby architecture. The rest of the subsystems in contrail-config is active-active. 
 * The config node hosting the active schema-transformer gets the high-level data from its IF-MAP server.
 * The active schema-transformer on receiving this data takes responsibility of converting this high-level data to low-level data. 
 * In our example, schema-transformer on Configuration Node 1 is active and hence participating in the conversion process. 

<img width="669" alt="Step9" src="https://user-images.githubusercontent.com/16658725/61347850-0f713800-a87c-11e9-9c06-aa7f85e4649a.png">

#### Step 10:
 * Post converting high-level data to low-level data, active schema-transformer has to send low-level data to REST API Server. 
 * To do this, active schema-transformer sends low-level data to the VIP of REST API Server via haproxy. 

<img width="707" alt="Step10" src="https://user-images.githubusercontent.com/16658725/61347852-0f713800-a87c-11e9-91c1-e85d458118de.png">

#### Step 11:
 * haproxy sends low-level data to REST API Server.

<img width="673" alt="Step11" src="https://user-images.githubusercontent.com/16658725/61347853-1009ce80-a87c-11e9-9d7c-10bd13c12330.png">

#### Step 12:
 * The REST API Server writes the low-level data to Cassandra database.

<img width="656" alt="Step12" src="https://user-images.githubusercontent.com/16658725/61347855-1009ce80-a87c-11e9-8782-d6d651c87a4a.png">

#### Step 13:
 * Now that the low-level data is available, the next step is to inform all REST API Server in the cluster about the availability. 
 * For this, REST API Server that wrote the low-level data to Cassandra sends notification to VIP of rabbitmq through haproxy. 

<img width="699" alt="Step13" src="https://user-images.githubusercontent.com/16658725/61347937-6aa32a80-a87c-11e9-97a5-c2c67ac47fa8.png">

#### Step 14:
 * haproxy in turn chooses a rabbitmq instance in the cluster to write this notification. 
 * In our example, it is rabbitmq instance running in Configuration Node 2. 

<img width="691" alt="Step14" src="https://user-images.githubusercontent.com/16658725/61347938-6aa32a80-a87c-11e9-8d96-db3a6920412d.png">

#### Step 15:
 * rabbitmq on Configuration Node 2 now copies this notification to other rabbitmq instances in the cluster. 

<img width="698" alt="Step15" src="https://user-images.githubusercontent.com/16658725/61347947-71ca3880-a87c-11e9-94ef-1326874bb813.png">

#### Step 16:
 * All REST API Servers are notified now as they would be listening to their respective local rabbitmq instances. 

<img width="707" alt="Step16" src="https://user-images.githubusercontent.com/16658725/61347949-71ca3880-a87c-11e9-9cb2-76623502743d.png">

#### Step 17:
 * Now, all REST API Servers know that low-level data is available in the Cassandra database. 
 * The REST API Servers start reading the low-level data from the Cassandra database to eventually feed that data to local IF-MAP server. 

<img width="678" alt="Step17" src="https://user-images.githubusercontent.com/16658725/61347950-7262cf00-a87c-11e9-8784-02b4e5837a17.png">

#### Step 18:
 * REST API server (post-reading from Cassandra) writes this low-level data to IF-MAP server.

<img width="675" alt="Step18" src="https://user-images.githubusercontent.com/16658725/61347951-7262cf00-a87c-11e9-84ad-f86d6798e428.png">

#### Step 19:
 * Now that IF-MAP Server on contrail-config has low-level data, the same needs to be propagated to contrail-control. 
 * contrail-control has IF-MAP Client which consumes this low-level data from IF-MAP server. 
 * IF-MAP Client also takes the responsibility of sending this data to connected vRouter (through XMPP) and to its BGP neighbours. 

<img width="703" alt="Step19" src="https://user-images.githubusercontent.com/16658725/61347953-72fb6580-a87c-11e9-81b6-b7a540fb4adb.png">

This is the contrail-config architecture and internal workings in R2.21.x. If there are any changes required or if you come across something that is not accurate, please send an email to ssandeep@juniper.net 


     