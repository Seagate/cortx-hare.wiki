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
* once this is successful then you should be able to access all nodes from each other using command ssh root@<hostname> without any password

# Setup utility
Refer [this](https://github.com/Seagate/cortx-hare/wiki/Hare-provisioning#setup-utility)

# Provisioning
This section is similar to single node setup.
Refer [this](https://github.com/Seagate/cortx-hare/wiki/Hare-provisioning#provisioning)

There are couple of points to be noted w.r.t 3 node cluster
* Init and Test section needs to be run only on primary node as they do bootsrap
* 'json:///tmp/exampleV2.json' file used in config section needs to be modified for 3 node setup. Sample for this file can be found [here](https://jts.seagate.com/secure/attachment/444404/example_configV1_3node.json)

