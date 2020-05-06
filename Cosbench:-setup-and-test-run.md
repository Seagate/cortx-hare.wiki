# Intro
Cosbench is a tool to test and measure cluster performance for data I/O. It supports S3 protocol.

# Prerequisites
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

# Cosbench
## Installation
Installation is done to /root/ folder - the same approach as QA team use. Other options are not tried yet.
```
cd /root/
wget https://github.com/intel-cloud/cosbench/releases/download/v0.4.2.c3/0.4.2.c3.zip
unzip 0.4.2.c3.zip
ln -s 0.4.2.c3 cos
cd cos
chmod +x *.sh
yum install -y java curl nc
```

## Configuration

Edit  /root/cos/conf/controller.conf.  
`<ip address of first driver node>` is normal network IP of current node since both controller and driver are located together.  
Note: `127.0.0.1` is supposed to work but not tested yet.
```
[controller]
concurrency=1
drivers = 1
log_level = DEBUG
log_file = /root/cos/log/system.log
archive_dir = archive

[driver1]
name = DriverA
url = http://<ip address of first driver node>:18088/driver
```

Edit /root/cos/conf/driver.conf
```
[driver]
name=DriverA
url=http://127.0.0.1:18088/driver
```
## Start & stop
`cd /root/cos`  
Use `start-all.sh` script to start and `stop-all.sh` to stop.