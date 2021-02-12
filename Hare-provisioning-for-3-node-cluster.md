Provisioning for 3 node cluster is similar to that of single node cluster mentioned [here](https://github.com/Seagate/cortx-hare/wiki/Hare-provisioning).
Below are the details of additional things needs to be done for provisioning of 3 node cluster 

# Pre requisites
Pre requisites are similar to that of single node cluster. Refer [this](https://github.com/Seagate/cortx-hare/wiki/Hare-provisioning#pre-requisites)

## Passwordless authentication
In addition to steps mentioned in above link we need to have password less configuration between all three nodes
For setting password less authentication follow below steps on all 3 nodes,
* cd /root
* ssh-keygen -o -t rsa -b 4096
* press enter 3 times and key will be generated in /root/.ssh folder
* then cat ~/.ssh/id_rsa.pub
* copy data from files /.ssh/id_rsa.pub of other two nodes to every node's ~/.ssh/authorized_keys
* After above step add below line in /etc/ssh/ssh_config
> `StrictHostKeyChecking no`
* once this is successful then you should be able to access all nodes from each other using command ssh root@<hostname> without any password

# Setup utility
Refer [this](https://github.com/Seagate/cortx-hare/wiki/Hare-provisioning#setup-utility)

# Provisioning
This section is similar to single node setup.
Refer [this](https://github.com/Seagate/cortx-hare/wiki/Hare-provisioning#provisioning)

There are couple of points to be noted w.r.t 3 node cluster
* Init and Test section needs to be run only on primary node as they do bootsrap
* 'json:///tmp/exampleV2.json' file used in config section needs to be modified for 3 node setup. Sample for this file can be found [here](https://jts.seagate.com/secure/attachment/444404/example_configV1_3node.json)

## Init
[root@ssc-vm-c-1822 ~]# /opt/seagate/cortx/hare/bin/hare_setup --init
Cluster is not running
2021-02-12 06:13:24: Generating cluster configuration... OK
2021-02-12 06:13:27: Starting Consul server on this node........... OK
2021-02-12 06:13:35: Importing configuration into the KV store... OK
2021-02-12 06:13:36: Starting Consul on other nodes.... OK
2021-02-12 06:13:37: Updating Consul configuraton from the KV store... OK
2021-02-12 06:13:38: Waiting for the RC Leader to get elected.......... OK
2021-02-12 06:13:46: Starting Motr (phase1, mkfs)... OK
2021-02-12 06:13:54: Starting Motr (phase1, m0d)... OK
2021-02-12 06:14:07: Starting Motr (phase2, mkfs)... OK
2021-02-12 06:14:15: Starting Motr (phase2, m0d)... OK
2021-02-12 06:14:28: Checking health of services... OK
Stopping m0d@0x7200000000000001:0xc (ios) at ssc-vm-c-1822.colo.seagate.co                                                                                           m...
Stopping m0d@0x7200000000000001:0x46 (ios) at ssc-vm-c-1902.colo.seagate.c                                                                                           om...
Stopping m0d@0x7200000000000001:0x29 (ios) at ssc-vm-c-1903.colo.seagate.c                                                                                           om...
Stopped m0d@0x7200000000000001:0xc (ios) at ssc-vm-c-1822.colo.seagate.com
Stopped m0d@0x7200000000000001:0x46 (ios) at ssc-vm-c-1902.colo.seagate.co                                                                                           m
Stopped m0d@0x7200000000000001:0x29 (ios) at ssc-vm-c-1903.colo.seagate.co                                                                                           m
Stopping m0d@0x7200000000000001:0x9 (confd) at ssc-vm-c-1822.colo.seagate.                                                                                           com...
Stopping m0d@0x7200000000000001:0x43 (confd) at ssc-vm-c-1902.colo.seagate                                                                                           .com...
Stopping m0d@0x7200000000000001:0x26 (confd) at ssc-vm-c-1903.colo.seagate                                                                                           .com...
Stopped m0d@0x7200000000000001:0x43 (confd) at ssc-vm-c-1902.colo.seagate.                                                                                           com
Stopped m0d@0x7200000000000001:0x26 (confd) at ssc-vm-c-1903.colo.seagate.                                                                                           com
Stopped m0d@0x7200000000000001:0x9 (confd) at ssc-vm-c-1822.colo.seagate.c                                                                                           om
Stopping hare-hax at ssc-vm-c-1822.colo.seagate.com...
Stopping hare-hax at ssc-vm-c-1902.colo.seagate.com...
Stopping hare-hax at ssc-vm-c-1903.colo.seagate.com...
Stopped hare-hax at ssc-vm-c-1822.colo.seagate.com
Stopped hare-hax at ssc-vm-c-1902.colo.seagate.com
Stopped hare-hax at ssc-vm-c-1903.colo.seagate.com
Stopping hare-consul-agent at ssc-vm-c-1822.colo.seagate.com...
Stopping hare-consul-agent at ssc-vm-c-1902.colo.seagate.com...
Stopping hare-consul-agent at ssc-vm-c-1903.colo.seagate.com...
Stopped hare-consul-agent at ssc-vm-c-1822.colo.seagate.com
Stopped hare-consul-agent at ssc-vm-c-1902.colo.seagate.com
Stopped hare-consul-agent at ssc-vm-c-1903.colo.seagate.com
Shutting down RC Leader at ssc-vm-c-1822.colo.seagate.com...
**ERROR**
Cluster is not running

