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

# [Setup utility](https://github.com/Seagate/cortx-hare/wiki/Hare-provisioning#setup-utility)

# Provisioning
Most of the functionality remains the same as [single node provisioning](https://github.com/Seagate/cortx-hare/wiki/Hare-provisioning#provisioning).
Init and Test sections run `hctl bootstrap --mkfs` command to format motr data storage devices. Thus it is important that they are executed only on one of the nodes in the cluster. Hare takes care of the same implicitly. Init and test sections automatically execute on only the first node of the cluster and is a no-operation method on other nodes. This is presently done by checking if the node being provisioned is a first node in the cluster or not.

* Every [phase](https://github.com/Seagate/cortx-hare/blob/main/provisioning/setup.yaml) accepts a separate conf-store configuration.
* Every phase has its own conf-store [template](https://github.com/Seagate/cortx-hare/tree/main/provisioning/miniprov/hare_mp/templates) that lists the conf-store keys required only in a given section.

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

## Config
```
[root@ssc-vm-1623:root] /opt/seagate/cortx/hare/bin/hare_setup config --config 'json:///root/hare.config.conf.tmpl.3-node' --file /root/config_cluster.cdf
[root@ssc-vm-1623:root]
```
### Generated CDF
```
[root@ssc-vm-1623:root] cat /root/config_cluster.cdf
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


# References
[Demo](https://seagatetechnology.sharepoint.com/sites/gteamdrv1/tdrive1224/Demo/Forms/AllItems.aspx?id=%2Fsites%2Fgteamdrv1%2Ftdrive1224%2FDemo%2FCORTXv2%2FPI%2D8%2FDemo%2DHare%5F3Node%5FProvisioning%2Emp4&parent=%2Fsites%2Fgteamdrv1%2Ftdrive1224%2FDemo%2FCORTXv2%2FPI%2D8)

[Hare-provisioning wiki](https://github.com/Seagate/cortx-hare/wiki/Hare-provisioning)
