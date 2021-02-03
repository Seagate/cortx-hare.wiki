## Pre requisites
#### [cortx-py-utils](https://github.com/Seagate/cortx-utils/tree/main/py-utils#cortx-python-utilities)
#### [cortx-motr](https://github.com/Seagate/cortx-motr/blob/main/doc/Quick-Start-Guide.rst#quick-start-guide)
#### [Consul](https://github.com/Seagate/cortx-hare#building-from-source)
#### [S3server (optional)](https://github.com/Seagate/cortx-s3server/blob/main/docs/CORTX-S3%20Server%20Quick%20Start%20Guide.md#cortx-s3-server-quick-start-guide)
#### [cortx-prvsnr (optional)](https://github.com/Seagate/cortx-prvsnr/blob/pre-cortx-1.0/Cortx-ProvisionerQuickstartGuide.md#15-virtual-machines)
#### [Hare](https://github.com/Seagate/cortx-hare#installation)


### Setup utility
```
/opt/seagate/cortx/hare/bin/hare_setup --help
usage: hare_setup [-h] [--report-unavailable-features] [--post_install]
                  [--init] [--test] [--support_bundle] [--reset]
                  [--filename FILENAME] [--config CONFIG_URL]

Configure hare settings

optional arguments:
  -h, --help            show this help message and exit
  --report-unavailable-features
                        Report unsupported features according to setup type
  --post_install        Perform post installation checks
  --init                Perform component initialization
  --test                Testing cluster status
  --support_bundle      Testing cluster status
  --reset, --cleanup    Reset/cleanup step
  --filename FILENAME   Full path to the CDF file to generate at this stage.
  --config CONFIG_URL   Configure Hare
```
Hare setup utility (hare_setup) comprises of sub commands (as below) that help to provision cortx-hare and configure cortx-motr such that the corresponding hare and motr services are ready to start. This utility can be used to provision cortx-hare in virtual as well as physical cluster environments.
Few points to note,
* hare_setup utility does not install the above mention pre requisites but assumes they are already installed and performs required validation checks.
* Although every sub command is idempotent, it has pre requisites of its own which are implemented in the form of validation checks.
* Due to the nature of operations performed, some of the sub commands have a limitation that they cannot be executed in parallel on multiple nodes in a cluster.
* Uses [conf-store](https://github.com/Seagate/cortx-utils/tree/main/py-utils/src/utils/conf_store) module provided by cortx-py-utils.

### Provisioning
A typical sequence of execution is as mentioned in hare [setup.yaml](https://github.com/Seagate/cortx-hare/blob/main/provisioning/setup.yaml).

#### Post-install
```
/opt/seagate/cortx/hare/bin/hare_setup --report-unavailable-features --post_install
```
* Validates if mandatory [pre requisites](https://github.com/Seagate/cortx-hare/wiki/%5BWIP%5DHare-provisioning#pre-requisites) are met.
* Reports any unavailable features for a given setup. This requires [cortx-prvsnr](https://github.com/Seagate/cortx-prvsnr/blob/pre-cortx-1.0/Cortx-ProvisionerQuickstartGuide.md#15-virtual-machines) to be installed as this sub command uses provisioner cli to fetch the setup (virtual or physical) information.
* Installs Hare logrotate configuration files.

#### Config
```
/opt/seagate/cortx/hare/bin/hare_setup --config 'json:///tmp/exampleV2.json' --filename '/var/lib/hare/cluster.yaml'
```
Generates hare and motr [cluster description file](https://github.com/Seagate/cortx-hare/blob/main/rfc/3/README.md#cluster-description-file-cdf) using [conf-store](https://github.com/Seagate/cortx-utils/tree/main/py-utils/src/utils/conf_store).

Conf-store keys:
```
cluster>server_nodes
cluster>{nodename}>network>data>public_interfaces
cluster>{name}>hostname
cluster>{name}>storage>data_devices
cluster>{name}>storage>metadata_devices
```

#### Init
```
[root@ssc-vm-1623:cortx-hare-1] /opt/seagate/cortx/hare/bin/hare_setup --init
Cluster is not running
2021-02-02 13:14:34: Generating cluster configuration... OK
2021-02-02 13:14:35: Starting Consul server on this node........ OK
2021-02-02 13:14:40: Importing configuration into the KV store... OK
2021-02-02 13:14:40: Starting Consul on other nodes... OK
2021-02-02 13:14:41: Updating Consul configuraton from the KV store... OK
2021-02-02 13:14:43: Waiting for the RC Leader to get elected...... OK
2021-02-02 13:14:46: Starting Motr (phase1, mkfs)... OK
2021-02-02 13:14:53: Starting Motr (phase1, m0d)... OK
2021-02-02 13:15:05: Starting Motr (phase2, mkfs)... OK
2021-02-02 13:15:12: Starting Motr (phase2, m0d)... OK
2021-02-02 13:15:25: Starting S3 servers (phase3)... OK
2021-02-02 13:15:28: Checking health of services... OK
Stopping s3server@0x7200000000000001:0x1d at ssc-vm-1623.colo.seagate.com...
Stopping s3server@0x7200000000000001:0x20 at ssc-vm-1623.colo.seagate.com...
Stopping s3server@0x7200000000000001:0x23 at ssc-vm-1623.colo.seagate.com...
Stopping s3server@0x7200000000000001:0x26 at ssc-vm-1623.colo.seagate.com...
Stopping s3server@0x7200000000000001:0x29 at ssc-vm-1623.colo.seagate.com...
Stopping s3server@0x7200000000000001:0x2c at ssc-vm-1623.colo.seagate.com...
Stopping s3server@0x7200000000000001:0x2f at ssc-vm-1623.colo.seagate.com...
Stopping s3server@0x7200000000000001:0x32 at ssc-vm-1623.colo.seagate.com...
Stopped s3server@0x7200000000000001:0x1d at ssc-vm-1623.colo.seagate.com
Stopping s3server@0x7200000000000001:0x35 at ssc-vm-1623.colo.seagate.com...
Stopped s3server@0x7200000000000001:0x20 at ssc-vm-1623.colo.seagate.com
Stopping s3server@0x7200000000000001:0x38 at ssc-vm-1623.colo.seagate.com...
Stopped s3server@0x7200000000000001:0x2f at ssc-vm-1623.colo.seagate.com
Stopping s3server@0x7200000000000001:0x3b at ssc-vm-1623.colo.seagate.com...
Stopped s3server@0x7200000000000001:0x38 at ssc-vm-1623.colo.seagate.com
Stopped s3server@0x7200000000000001:0x2c at ssc-vm-1623.colo.seagate.com
Stopped s3server@0x7200000000000001:0x35 at ssc-vm-1623.colo.seagate.com
Stopped s3server@0x7200000000000001:0x32 at ssc-vm-1623.colo.seagate.com
Stopped s3server@0x7200000000000001:0x3b at ssc-vm-1623.colo.seagate.com
Stopped s3server@0x7200000000000001:0x26 at ssc-vm-1623.colo.seagate.com
Stopped s3server@0x7200000000000001:0x23 at ssc-vm-1623.colo.seagate.com
Stopped s3server@0x7200000000000001:0x29 at ssc-vm-1623.colo.seagate.com
Stopping m0d@0x7200000000000001:0xc (ios) at ssc-vm-1623.colo.seagate.com...
Stopped m0d@0x7200000000000001:0xc (ios) at ssc-vm-1623.colo.seagate.com
Stopping m0d@0x7200000000000001:0x9 (confd) at ssc-vm-1623.colo.seagate.com...
Stopped m0d@0x7200000000000001:0x9 (confd) at ssc-vm-1623.colo.seagate.com
Stopping hare-hax at ssc-vm-1623.colo.seagate.com...
Stopped hare-hax at ssc-vm-1623.colo.seagate.com
Stopping hare-consul-agent at ssc-vm-1623.colo.seagate.com...
Stopped hare-consul-agent at ssc-vm-1623.colo.seagate.com
Shutting down RC Leader at ssc-vm-1623.colo.seagate.com...
**ERROR**
Cluster is not running
```
* Checks if cluster is already running, if yes, shuts down the running cluster.
* Executes [hctl bootstrap](https://github.com/Seagate/cortx-hare/blob/main/rfc/11/README.md#cluster-bootstrap) to,
  * Generate hare [configuration files](https://github.com/Seagate/cortx-hare/blob/main/rfc/18/README.md#output-files) and initialize hare Consul KV.
  * [Configure](https://github.com/Seagate/cortx-hare/blob/main/rfc/6/README.md) and initialize cortx-motr.
* Shuts down the hare and motr cluster once initialization is complete.

**Note**:
Only one node in a cluster can execute the init section at any given instance because hctl bootstrap is a cluster wide operation.

#### Test
```
/opt/seagate/cortx/hare/bin/hare_setup --test
```
Runs hare sanity tests to validate the cluster configuration.

#### Upgrade
To be implemented

#### Reset
```
/opt/seagate/cortx/hare/bin/hare_setup --reset
```
* Resets hare and motr configuration.
* Deletes existing hare log files.

#### Cleanup
```
/opt/seagate/cortx/hare/bin/hare_setup --cleanup
```
* Deletes test data and unwanted log files.

#### Backup
To be implemented

#### Restore
To be implemented

#### Support Bundle
```
/opt/seagate/cortx/hare/bin/hare_setup --support_bundle
Cluster is not running
Created /tmp/hare/hare_ssc-vm-1623.tar.gz
```
Runs `hctl reportbug` command to generate hare support bundle.

### References:
[Mini provisioner specifications](https://seagatetechnology.sharepoint.com/:w:/r/sites/gteamdrv1/tdrive1224/_layouts/15/Doc.aspx?sourcedoc=%7B41048EAD-3E48-4163-B9CC-69A04FE7E67B%7D&file=Mini-Provisioner%20Specifications.docx&wdOrigin=OFFICECOM-WEB.MAIN.REC&ct=1612294722818&action=default&mobileredirect=true)

[Hare mini provisioning rfc](https://github.com/Seagate/cortx-hare/blob/main/rfc/20/README.md)

:film\_projector: [Watch the demo](https://seagatetechnology.sharepoint.com/:v:/r/sites/gteamdrv1/tdrive1224/Demo/CORTXv2/PI-8/Mini-Provisioner-Hare.mkv?csf=1&web=1&e=8EKfTz)
