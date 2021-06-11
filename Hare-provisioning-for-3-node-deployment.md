Provisioning for 3 node cluster is similar to that of single node deployment mentioned [here](https://github.com/Seagate/cortx-hare/wiki/Hare-provisioning-for-single-node-deployment).

Below are the details of additional things needs to be done for provisioning of 3 node cluster 

# Pre-requisites
Pre-requisites are similar to that of single node deployment. Refer [this](https://github.com/Seagate/cortx-hare/wiki/Hare-provisioning-for-single-node-deployment#pre-requisites)

## Passwordless authentication 
NOTE: These steps need to run on all 3 Nodes.

In addition to steps mentioned in above link we need to have password less configuration between all three nodes.
* cd /root
* ssh-keygen -o -t rsa -b 4096
* press enter 3 times and key will be generated in /root/.ssh folder
* then cat ~/.ssh/id_rsa.pub
* copy data from files /.ssh/id_rsa.pub of other two nodes to every node's ~/.ssh/authorized_keys
* After above step add below line in /etc/ssh/ssh_config
> `StrictHostKeyChecking no`
* once this is successful then you should be able to access all nodes from each other using command ssh root@<hostname> without any password

# [Setup utility](https://github.com/Seagate/cortx-hare/wiki/Hare-provisioning-for-single-node-deployment#setup-utility)

# Provisioning
Most of the functionality remains the same as [single node provisioning](https://github.com/Seagate/cortx-hare/wiki/Hare-provisioning-for-single-node-deployment).

Init and Test sections run `hctl bootstrap --mkfs` command to format motr data storage devices. Thus it is important that they are executed only on one of the nodes in the cluster. Hare takes care of the same implicitly. Init and test sections automatically execute on only the first node of the cluster and is a no-operation method on other nodes. This is presently done by checking if the node being provisioned is a first node in the cluster or not.

* Every [phase](https://github.com/Seagate/cortx-hare/blob/main/provisioning/setup.yaml) accepts a separate conf-store configuration.
* Every phase has its own conf-store [template](https://github.com/Seagate/cortx-hare/tree/main/provisioning/miniprov/hare_mp/templates) that lists the conf-store keys required only in a given section.
* Available sample files, e.g. [config sample file](https://github.com/Seagate/cortx-hare/blob/main/provisioning/miniprov/hare_mp/templates/hare.config.conf.tmpl.3-node.sample), can be used as a reference.
* User needs to make sure that total number of data devices in a pool (storage set) are >= `cluster>CLUSTER_ID>storage_set[0]>durability>sns>data` + `cluster>CLUSTER_ID>storage_set[0]>durability>sns>parity` + `cluster>CLUSTER_ID>storage_set[0]>durability>sns>spare`.

Respective conf-store templates can be populated with the appropriate values and used to execute the corresponding phases as follows,

## Post install
```
[root@ssc-vm-1623:root] /opt/seagate/cortx/hare/bin/hare_setup post_install --config 'json:///root/hare.post_install.conf.tmpl.3-node'
[root@ssc-vm-1623:root]
```

## Prepare
```
[root@ssc-vm-1623:root] /opt/seagate/cortx/hare/bin/hare_setup prepare --config 'json:///root/hare.prepare.conf.tmpl.3-node'
[root@ssc-vm-1623:root]
```

## Upgrade
```
[root@ssc-vm-1623:root] /opt/seagate/cortx/hare/bin/hare_setup upgrade --config 'json:///root/hare.rpm'
[root@ssc-vm-1623:root]
```

## Config
Prerequisites:
* cortx-py-utils package must be installed.
* Motr must be installed.
* S3server must be installed.
* Data interfaces must be registered with lnet. Refer [this](https://github.com/Seagate/cortx-hare/blob/main/README.md#data_iface)
* lnet kernel module inserted and lnet service must be running.
* Motr data and metadata volumes must be configured. Refer [this](https://github.com/Seagate/cortx-hare/blob/main/README.md#io_disks)
* Copy the template file [hare.config.conf.tmpl.3-node](https://github.com/Seagate/cortxhare/blob/main/provisioning/miniprov/hare_mp/templates/hare.config.conf.tmpl.3-node) in /root/. and populate 
  following keys appropriately for nodes in a storage set.
* Copy this populated hare.config.conf.tmpl.3-node file on all 3 nodes in the cluster in root directory.
```
TMPL_CLUSTER_ID
TMPL_STORAGESET_COUNT
TMPL_DATA_UNITS_COUNT (4)
TMPL_PARITY_UNITS_COUNT (2)
TMPL_SPARE_UNITS_COUNT (2)
TMPL_STORAGESET_NAME
TMPL_MACHINE_ID_1 (/etc/machine-id)
TMPL_MACHINE_ID_2 (/etc/machine-id)
TMPL_MACHINE_ID_3 (/etc/machine-id)
TMPL_HOSTNAME
TMPL_SERVER_NODE_NAME
TMPL_DATA_INTERFACE_TYPE (tcp)
TMPL_PRIVATE_DATA_INTERFACE_1 (eth0)
TMPL_PRIVATE_DATA_INTERFACE_2 (optional)
TMPL_S3SERVER_INSTANCES_COUNT

Note: Total number of data devices in a storage set must be >= TMPL_DATA_UNITS_COUNT + TMPL_PARITY_UNITS_COUNT + TMPL_SPARE_UNITS_COUNT.
      Also number of IO services in CDF will be equal to number of CVG in confstore
TMPL_DATA_DEVICE_11(In the format TMPL_DATA_DEVICE_<IO service number><device number>)
TMPL_DATA_DEVICE_12
TMPL_METADATA_DEVICE_1(In the format TMPL_METADATA_DEVICE_<IO service number>)
```
### Example file
```
{
  "cluster": {
    "my-cluster": {
      "site": {
        "storage_set_count": "1"
      },
      "storage_set": [
        {
          "durability": {
            "sns": {
              "data": "1",
              "parity": "0",
              "spare": "0"
            }
          },
          "name": "storage1",
          "server_nodes": [
            "7650c0e8d27ffb4f44b8ac3c26f29a45",
            "7650c0e8d27ffb4f44b8ac3c26f29a46",
            "7650c0e8d27ffb4f44b8ac3c26f29a47"
          ]
        }
      ]
    }
  },
  "server_node": {
    "7650c0e8d27ffb4f44b8ac3c26f29a45": {
      "cluster_id": "my-cluster",
      "hostname": "ssc-vm-3351.colo.seagate.com",
      "name": "srvnode-1",
      "network": {
        "data": {
          "interface_type": "tcp",
          "private_interfaces": [
            "eth1",
            "eno2"
          ]
        }
      },
      "s3_instances": "1",
      "storage": {
        "cvg": [
          {
            "data_devices": [
              "/dev/loop0"
            ],
            "metadata_devices": [
              "/dev/loop1",
              "/dev/loop2",
              "/dev/loop3"
            ]
          },
          {
            "data_devices": [
              "/dev/loop4"
            ],
            "metadata_devices": [
              "/dev/loop6",
              "/dev/loop7",
              "/dev/loop8"
            ]
          }
        ]
      }
    },
    "7650c0e8d27ffb4f44b8ac3c26f29a46": {
      "cluster_id": "my-cluster",
      "hostname": "ssc-vm-3352.colo.seagate.com",
      "name": "srvnode-2",
      "network": {
        "data": {
          "interface_type": "tcp",
          "private_interfaces": [
            "eth1",
            "eno2"
          ]
        }
      },
      "s3_instances": "1",
      "storage": {
        "cvg": [
          {
            "data_devices": [
              "/dev/loop0"
            ],
            "metadata_devices": [
              "/dev/loop1",
              "/dev/loop2",
              "/dev/loop3"
            ]
          },
          {
            "data_devices": [
              "/dev/loop4"
            ],
            "metadata_devices": [
              "/dev/loop6",
              "/dev/loop7",
              "/dev/loop8"
            ]
          }
        ]
      }
    },
    "7650c0e8d27ffb4f44b8ac3c26f29a47": {
      "cluster_id": "my-cluster",
      "hostname": "ssc-vm-3353.colo.seagate.com",
      "name": "srvnode-3",
      "network": {
        "data": {
          "interface_type": "tcp",
          "private_interfaces": [
            "eth1",
            "eno2"
          ]
        }
      },
      "s3_instances": "1",
      "storage": {
        "cvg": [
          {
            "data_devices": [
              "/dev/loop0"
            ],
            "metadata_devices": [
              "/dev/loop1",
              "/dev/loop2",
              "/dev/loop3"
            ]
          },
          {
            "data_devices": [
              "/dev/loop4"
            ],
            "metadata_devices": [
              "/dev/loop6",
              "/dev/loop7",
              "/dev/loop8"
            ]
          }
        ]
      }
    }
  }
}

```
### Generate Cluster Description File (CDF) as follows
```
[root@ssc-vm-1623:root] /opt/seagate/cortx/hare/bin/hare_setup config --config 'json:///root/hare.config.conf.tmpl.3-node.sample' --file /var/lib/hare/cluster.yaml
[root@ssc-vm-1623:root]
```
### Generated CDF
Note that, the CDF is generated as /var/lib/hare/cluster.yaml in this case.
```
[root@ssc-vm-1623:root] cat /var/lib/hare/cluster.yaml
pools:
- allowed_failures: null
  name: storage1
  data_units: 4
  parity_units: 2
  disk_refs:
  - path: /dev/sdb
    node: ssc-vm-1623.colo.seagate.com
  - path: /dev/sdc
    node: ssc-vm-1623.colo.seagate.com
  - path: /dev/sdd
    node: ssc-vm-1623.colo.seagate.com
  - path: /dev/sde
    node: ssc-vm-1623.colo.seagate.com
  - path: /dev/sdf
    node: ssc-vm-1623.colo.seagate.com
  - path: /dev/sdg
    node: ssc-vm-1623.colo.seagate.com
  - path: /dev/sdh
    node: ssc-vm-1623.colo.seagate.com
  - path: /dev/sdi
    node: ssc-vm-1623.colo.seagate.com
  - path: /dev/sdb
    node: ssc-vm-1624.colo.seagate.com
  - path: /dev/sdc
    node: ssc-vm-1624.colo.seagate.com
  - path: /dev/sdd
    node: ssc-vm-1624.colo.seagate.com
  - path: /dev/sde
    node: ssc-vm-1624.colo.seagate.com
  - path: /dev/sdf
    node: ssc-vm-1624.colo.seagate.com
  - path: /dev/sdg
    node: ssc-vm-1624.colo.seagate.com
  - path: /dev/sdh
    node: ssc-vm-1624.colo.seagate.com
  - path: /dev/sdi
    node: ssc-vm-1624.colo.seagate.com
  - path: /dev/sdb
    node: ssc-vm-1625.colo.seagate.com
  - path: /dev/sdc
    node: ssc-vm-1625.colo.seagate.com
  - path: /dev/sdd
    node: ssc-vm-1625.colo.seagate.com
  - path: /dev/sde
    node: ssc-vm-1625.colo.seagate.com
  - path: /dev/sdf
    node: ssc-vm-1625.colo.seagate.com
  - path: /dev/sdg
    node: ssc-vm-1625.colo.seagate.com
  - path: /dev/sdh
    node: ssc-vm-1625.colo.seagate.com
  - path: /dev/sdi
    node: ssc-vm-1625.colo.seagate.com
  type: sns
profiles:
- pools:
  - storage1
  name: Profile_the_pool
nodes:
- m0_servers:
  - io_disks:
      data: []
      meta_data: /dev/vg_srvnode-1_md1/lv_raw_md1
    runs_confd: true
  - io_disks:
      data:
      - /dev/sdb
      - /dev/sdc
      - /dev/sdd
      - /dev/sde
      - /dev/sdf
      - /dev/sdg
      - /dev/sdh
      - /dev/sdi
      meta_data: /dev/vg_srvnode-1_md2/lv_raw_md2
    runs_confd: null
  data_iface: eth0
  hostname: ssc-vm-1623.colo.seagate.com
  m0_clients:
    other: 3
    s3: 1
  data_iface_type: tcp
- m0_servers:
  - io_disks:
      data: []
      meta_data: /dev/vg_srvnode-2_md1/lv_raw_md1
    runs_confd: true
  - io_disks:
      data:
      - /dev/sdb
      - /dev/sdc
      - /dev/sdd
      - /dev/sde
      - /dev/sdf
      - /dev/sdg
      - /dev/sdh
      - /dev/sdi
      meta_data: /dev/vg_srvnode-2_md2/lv_raw_md2
    runs_confd: null
  data_iface: eth0
  hostname: ssc-vm-1624.colo.seagate.com
  m0_clients:
    other: 3
    s3: 1
  data_iface_type: tcp
- m0_servers:
  - io_disks:
      data: []
      meta_data: /dev/vg_srvnode-3_md1/lv_raw_md1
    runs_confd: true
  - io_disks:
      data:
      - /dev/sdb
      - /dev/sdc
      - /dev/sdd
      - /dev/sde
      - /dev/sdf
      - /dev/sdg
      - /dev/sdh
      - /dev/sdi
      meta_data: /dev/vg_srvnode-3_md2/lv_raw_md2
    runs_confd: null
  data_iface: eth0
  hostname: ssc-vm-1625.colo.seagate.com
  m0_clients:
    other: 3
    s3: 1
  data_iface_type: tcp
```

## Init
Prerequisites:
* cortx-py-utils package must be installed.
* Consul must be installed.
* Motr must be installed.
* S3server must be installed.
* Data interfaces must be registered with lnet. Refer [this](https://github.com/Seagate/cortx-hare/blob/main/README.md#data_iface)
* lnet kernel module inserted and lnet service must be running.
* Motr data and metadata volumes must be configured. Refer [this](https://github.com/Seagate/cortx-hare/blob/main/README.md#io_disks)
* Copy the template file [hare.init.conf.tmpl.3-node](https://github.com/Seagate/cortx-hare/blob/main/provisioning/miniprov/hare_mp/templates/hare.init.conf.tmpl.3-node) in /root/. and populate 
  following keys appropriately for nodes in a storage set.
* Copy this populated hare.init.conf.tmpl.3-node file on all 3 nodes in the cluster in root directory.
```
TMPL_CLUSTER_ID
TMPL_STORAGESET_COUNT
TMPL_DATA_UNITS_COUNT (4)
TMPL_PARITY_UNITS_COUNT (2)
TMPL_SPARE_UNITS_COUNT (2)
TMPL_STORAGESET_NAME
TMPL_MACHINE_ID_1 (/etc/machine-id)
TMPL_MACHINE_ID_2 (/etc/machine-id)
TMPL_MACHINE_ID_3 (/etc/machine-id)
TMPL_HOSTNAME
TMPL_SERVER_NODE_NAME
TMPL_DATA_INTERFACE_TYPE (tcp)
TMPL_PRIVATE_DATA_INTERFACE_1 (eth0)
TMPL_PRIVATE_DATA_INTERFACE_2 (optional)
TMPL_S3SERVER_INSTANCES_COUNT

Note: Total number of data devices in a storage set must be >= TMPL_DATA_UNITS_COUNT + TMPL_PARITY_UNITS_COUNT + TMPL_SPARE_UNITS_COUNT.
      Also number of IO services in CDF will be equal to number of CVG in confstore
TMPL_DATA_DEVICE_11(In the format TMPL_DATA_DEVICE_<IO service number><device number>)
TMPL_DATA_DEVICE_12
TMPL_METADATA_DEVICE_1(In the format TMPL_METADATA_DEVICE_<IO service number>)
```
### Run init on the first node of the cluster
```
[root@ssc-vm-1623:root] /opt/seagate/cortx/hare/bin/hare_setup init --config 'json:///root/hare.init.conf.tmpl.3-node.sample' --file /var/lib/hare/cluster.yaml
Cluster is not running
2021-04-01 15:05:09: Generating cluster configuration... OK
2021-04-01 15:05:12: Starting Consul server on this node.................................. OK
2021-04-01 15:05:46: Importing configuration into the KV store... OK
2021-04-01 15:05:46: Starting Consul on other nodes.... OK
2021-04-01 15:05:47: Updating Consul configuraton from the KV store... OK
2021-04-01 15:05:49: Waiting for the RC Leader to get elected.... OK
2021-04-01 15:05:50: Starting Motr (phase1, mkfs)... OK
2021-04-01 15:05:58: Starting Motr (phase1, m0d)... OK
2021-04-01 15:06:10: Starting Motr (phase2, mkfs)... OK
2021-04-01 15:06:16: Starting Motr (phase2, m0d)... OK
2021-04-01 15:06:31: Starting S3 servers (phase3)... OK
2021-04-01 15:06:32: Checking health of services... OK
Stopping s3server@0x7200000000000001:0x25 at ssc-vm-1623.colo.seagate.com...
Stopping s3server@0x7200000000000001:0x53 at ssc-vm-1624.colo.seagate.com...
Stopping s3server@0x7200000000000001:0x81 at ssc-vm-1625.colo.seagate.com...
Stopped s3server@0x7200000000000001:0x25 at ssc-vm-1623.colo.seagate.com
Stopped s3server@0x7200000000000001:0x53 at ssc-vm-1624.colo.seagate.com
Stopped s3server@0x7200000000000001:0x81 at ssc-vm-1625.colo.seagate.com
Stopping m0d@0x7200000000000001:0xc (ios) at ssc-vm-1623.colo.seagate.com...
Stopping m0d@0x7200000000000001:0x3a (ios) at ssc-vm-1624.colo.seagate.com...
Stopping m0d@0x7200000000000001:0x68 (ios) at ssc-vm-1625.colo.seagate.com...
Stopped m0d@0x7200000000000001:0xc (ios) at ssc-vm-1623.colo.seagate.com
Stopped m0d@0x7200000000000001:0x3a (ios) at ssc-vm-1624.colo.seagate.com
Stopped m0d@0x7200000000000001:0x68 (ios) at ssc-vm-1625.colo.seagate.com
Stopping m0d@0x7200000000000001:0x9 (confd) at ssc-vm-1623.colo.seagate.com...
Stopping m0d@0x7200000000000001:0x37 (confd) at ssc-vm-1624.colo.seagate.com...
Stopping m0d@0x7200000000000001:0x65 (confd) at ssc-vm-1625.colo.seagate.com...
Stopped m0d@0x7200000000000001:0x9 (confd) at ssc-vm-1623.colo.seagate.com
Stopped m0d@0x7200000000000001:0x65 (confd) at ssc-vm-1625.colo.seagate.com
Stopped m0d@0x7200000000000001:0x37 (confd) at ssc-vm-1624.colo.seagate.com
Stopping hare-hax at ssc-vm-1623.colo.seagate.com...
Stopping hare-hax at ssc-vm-1624.colo.seagate.com...
Stopping hare-hax at ssc-vm-1625.colo.seagate.com...
Stopped hare-hax at ssc-vm-1624.colo.seagate.com
Stopped hare-hax at ssc-vm-1623.colo.seagate.com
Stopped hare-hax at ssc-vm-1625.colo.seagate.com
Stopping hare-consul-agent at ssc-vm-1624.colo.seagate.com...
Stopping hare-consul-agent at ssc-vm-1625.colo.seagate.com...
Stopped hare-consul-agent at ssc-vm-1625.colo.seagate.com
Stopped hare-consul-agent at ssc-vm-1624.colo.seagate.com
Stopping hare-consul-agent at ssc-vm-1623.colo.seagate.com...
Stopped hare-consul-agent at ssc-vm-1623.colo.seagate.com
Shutting down RC Leader at ssc-vm-1623.colo.seagate.com...
Cluster is not running
```
### On subsequent node of the cluster, expected to be a no operation
```
[root@ssc-vm-1624 ~]# /opt/seagate/cortx/hare/bin/hare_setup init --config 'json:///root/hare.init.conf.tmpl.3-node' --file /var/lib/hare/cluster.yaml
[root@ssc-vm-1624 ~]#
```
## Test
Prerequisites:
* cortx-py-utils package must be installed.
* Consul must be installed.
* Motr must be installed.
* S3server must be installed.
* Data interfaces must be registered with lnet. Refer [this](https://github.com/Seagate/cortx-hare/blob/main/README.md#data_iface)
* lnet kernel module inserted and lnet service must be running.
* Motr data and metadata volumes must be configured. Refer [this](https://github.com/Seagate/cortx-hare/blob/main/README.md#io_disks)
* Copy the template file [hare.test.conf.tmpl.3-node](https://github.com/Seagate/cortx-hare/blob/main/provisioning/miniprov/hare_mp/templates/hare.test.conf.tmpl.3-node) in /root/. and populate 
  following keys appropriately for nodes in a storage set. 
* Copy this populated hare.test.conf.tmpl.3-node file on all 3 nodes in the cluster in root directory.

```
TMPL_CLUSTER_ID
TMPL_STORAGESET_COUNT
TMPL_DATA_UNITS_COUNT (4)
TMPL_PARITY_UNITS_COUNT (2)
TMPL_SPARE_UNITS_COUNT (2)
TMPL_STORAGESET_NAME
TMPL_MACHINE_ID_1 (/etc/machine-id)
TMPL_MACHINE_ID_2 (/etc/machine-id)
TMPL_MACHINE_ID_3 (/etc/machine-id)
TMPL_HOSTNAME
TMPL_SERVER_NODE_NAME
TMPL_DATA_INTERFACE_TYPE (tcp)
TMPL_PRIVATE_DATA_INTERFACE_1 (eth0)
TMPL_PRIVATE_DATA_INTERFACE_2 (optional)
TMPL_S3SERVER_INSTANCES_COUNT

Note: Total number of data devices in a storage set must be >= TMPL_DATA_UNITS_COUNT + TMPL_PARITY_UNITS_COUNT + TMPL_SPARE_UNITS_COUNT.
      Also number of IO services in CDF will be equal to number of CVG in confstore
TMPL_DATA_DEVICE_11(In the format TMPL_DATA_DEVICE_<IO service number><device number>)
TMPL_DATA_DEVICE_12
TMPL_METADATA_DEVICE_1(In the format TMPL_METADATA_DEVICE_<IO service number>)
```
### Run test on the first node of the cluster
```
[root@ssc-vm-1623:root] /opt/seagate/cortx/hare/bin/hare_setup test --config 'json:///root/hare.test.conf.tmpl.3-node.sample' --file /var/lib/hare/cluster.yaml
Cluster is not running
2021-04-01 15:34:15: Generating cluster configuration... OK
2021-04-01 15:34:17: Starting Consul server on this node............................. OK
2021-04-01 15:34:45: Importing configuration into the KV store... OK
2021-04-01 15:34:46: Starting Consul on other nodes.... OK
2021-04-01 15:34:47: Updating Consul configuraton from the KV store... OK
2021-04-01 15:34:49: Waiting for the RC Leader to get elected... OK
2021-04-01 15:34:49: Starting Motr (phase1, mkfs)... OK
2021-04-01 15:35:01: Starting Motr (phase1, m0d)... OK
2021-04-01 15:35:13: Starting Motr (phase2, mkfs)... OK
2021-04-01 15:35:20: Starting Motr (phase2, m0d)... OK
2021-04-01 15:35:35: Starting S3 servers (phase3)... OK
2021-04-01 15:35:36: Checking health of services... OK
Stopping s3server@0x7200000000000001:0x25 at ssc-vm-1623.colo.seagate.com...
Stopping s3server@0x7200000000000001:0x53 at ssc-vm-1624.colo.seagate.com...
Stopping s3server@0x7200000000000001:0x81 at ssc-vm-1625.colo.seagate.com...
Stopped s3server@0x7200000000000001:0x25 at ssc-vm-1623.colo.seagate.com
Stopped s3server@0x7200000000000001:0x53 at ssc-vm-1624.colo.seagate.com
Stopped s3server@0x7200000000000001:0x81 at ssc-vm-1625.colo.seagate.com
Stopping m0d@0x7200000000000001:0xc (ios) at ssc-vm-1623.colo.seagate.com...
Stopping m0d@0x7200000000000001:0x3a (ios) at ssc-vm-1624.colo.seagate.com...
Stopping m0d@0x7200000000000001:0x68 (ios) at ssc-vm-1625.colo.seagate.com...
Stopped m0d@0x7200000000000001:0xc (ios) at ssc-vm-1623.colo.seagate.com
Stopped m0d@0x7200000000000001:0x3a (ios) at ssc-vm-1624.colo.seagate.com
Stopped m0d@0x7200000000000001:0x68 (ios) at ssc-vm-1625.colo.seagate.com
Stopping m0d@0x7200000000000001:0x9 (confd) at ssc-vm-1623.colo.seagate.com...
Stopping m0d@0x7200000000000001:0x37 (confd) at ssc-vm-1624.colo.seagate.com...
Stopping m0d@0x7200000000000001:0x65 (confd) at ssc-vm-1625.colo.seagate.com...
Stopped m0d@0x7200000000000001:0x37 (confd) at ssc-vm-1624.colo.seagate.com
Stopped m0d@0x7200000000000001:0x65 (confd) at ssc-vm-1625.colo.seagate.com
Stopped m0d@0x7200000000000001:0x9 (confd) at ssc-vm-1623.colo.seagate.com
Stopping hare-hax at ssc-vm-1623.colo.seagate.com...
Stopping hare-hax at ssc-vm-1624.colo.seagate.com...
Stopping hare-hax at ssc-vm-1625.colo.seagate.com...
Stopped hare-hax at ssc-vm-1625.colo.seagate.com
Stopped hare-hax at ssc-vm-1623.colo.seagate.com
Stopped hare-hax at ssc-vm-1624.colo.seagate.com
Stopping hare-consul-agent at ssc-vm-1624.colo.seagate.com...
Stopping hare-consul-agent at ssc-vm-1625.colo.seagate.com...
Stopped hare-consul-agent at ssc-vm-1624.colo.seagate.com
Stopped hare-consul-agent at ssc-vm-1625.colo.seagate.com
Stopping hare-consul-agent at ssc-vm-1623.colo.seagate.com...
Stopped hare-consul-agent at ssc-vm-1623.colo.seagate.com
Shutting down RC Leader at ssc-vm-1623.colo.seagate.com...
Cluster is not running
```
### On subsequent node of the cluster there is no operation expected
```
[root@ssc-vm-1624 ~]# /opt/seagate/cortx/hare/bin/hare_setup test --config 'json:///root/hare.test.conf.tmpl.3-node.sample' --file /var/lib/hare/cluster.yaml
[root@ssc-vm-1624 ~]#
```
### Support Bundle

Without bundle-id and destination directory path options, `hare_setup support_bundle` command generates Hare support bundle at `/tmp/hare`.
```
[root@ssc-vm-1623:root] /opt/seagate/cortx/hare/bin/hare_setup support_bundle
[root@ssc-vm-1623:root] ls /tmp/hare
hare_ssc-vm-1623.tar.gz
```
With bundle-id and destination directory arguments to `hare_setup support_bundle`.
```
[root@ssc-vm-1623:root] /opt/seagate/cortx/hare/bin/hare_setup support_bundle SB12345 /root
[root@ssc-vm-1623:root] ls hare
hare_SB12345.tar.gz
```
Runs `hctl reportbug` command to generate hare support bundle.
Note that `hare_setup support_bundle` command generates support bundle for the local node only. Thus, for multi-node, the command needs to be executed on every node individually.

# References
[Demo](https://seagatetechnology.sharepoint.com/sites/gteamdrv1/tdrive1224/Demo/Forms/AllItems.aspx?id=%2Fsites%2Fgteamdrv1%2Ftdrive1224%2FDemo%2FCORTXv2%2FPI%2D8%2FDemo%2DHare%5F3Node%5FProvisioning%2Emp4&parent=%2Fsites%2Fgteamdrv1%2Ftdrive1224%2FDemo%2FCORTXv2%2FPI%2D8)

[Hare-provisioning wiki](https://github.com/Seagate/cortx-hare/wiki/Hare-provisioning)
