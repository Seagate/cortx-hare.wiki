# Intro
Cosbench is a tool to test and measure cluster performance for data I/O. It supports S3 protocol.

# Prerequisite
* Cosbench distro: https://github.com/intel-cloud/cosbench/releases/download/v0.4.2.c3/0.4.2.c3.zip  
Note: officially released last version is broken so RC is used.
* eos-test repo with test script: to be added

# Generic overview
Cosbench consists of controller and one or more drivers. Drivers do test workload. Controller provides management and reporting tools including WebUI.  
Both controller and driver may be located on the same node.  
EES cluster hosts mero and s3server services. Since test works via S3 protocol, required accounts should be created on EES cluster and credentials should be provided to cosbench configuration files. To do this - S3 client is needed only during setup step to actually create S3 account on EES cluster and generate required credentials for cosbench. That S3 client may be deployed on any node that has connection to EES cluster data network - so far it is 176.16.*.* network. It even can be configured on EES cluster node.
Following topology is suggested: 
* 2 EES Cluster nodes
* 1 test node which hosts cosbench and S3 client.
 
It is planned to use `s3.seagate.com` domain name to access EES cluster. So, cosbench and client nodes have to resolve this name to data network Cluster IP. `/etc/hosts` file is used to do it.

https://github.com/intel-cloud/cosbench/releases/download/v0.4.2.c3/0.4.2.c3.zip