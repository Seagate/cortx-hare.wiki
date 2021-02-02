## Pre requisites
#### [cortx-py-utils](https://github.com/Seagate/cortx-utils/tree/main/py-utils#cortx-python-utilities)
#### [cortx-motr](https://github.com/Seagate/cortx-motr/blob/main/doc/Quick-Start-Guide.rst#quick-start-guide)
#### [Consul](https://github.com/Seagate/cortx-hare#building-from-source)
#### [S3server (optional)](https://github.com/Seagate/cortx-s3server/blob/main/docs/CORTX-S3%20Server%20Quick%20Start%20Guide.md#cortx-s3-server-quick-start-guide)
#### [cortx-prvsnr (optional)](https://github.com/Seagate/cortx-prvsnr/blob/pre-cortx-1.0/Cortx-ProvisionerQuickstartGuide.md#15-virtual-machines)
#### [Hare](https://github.com/Seagate/cortx-hare#installation)


### Hare setup
Hare setup utility (hare_setup) comprises of sub commands (as below) that help to provision cortx-hare and configure cortx-motr such that the corresponding hare and motr services are ready to start. This utility can be used to provision cortx-hare in virtual as well as physical cluster environments.
Few points to note,
* hare_setup utility does not install the above mention pre requisites but assumes they are already installed and performs required validation checks.
* Although every sub command is idempotent, it has pre requisites of its own which are implemented in the form of validation checks.
* Due to the nature of operations performed, some of the sub commands have a limitation that they cannot be executed in parallel on multiple nodes in a cluster.
* Uses [conf-store](https://github.com/Seagate/cortx-utils/tree/main/py-utils/src/utils/conf_store) module provided by cortx-py-utils.

#### Utility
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
### Hare provisioning
A typical sequence of execution is as mentioned in hare [setup.yaml](https://github.com/Seagate/cortx-hare/blob/main/provisioning/setup.yaml).

#### Post-install
* Validates if mandatory [pre requisites](https://github.com/Seagate/cortx-hare/wiki/%5BWIP%5DHare-provisioning#pre-requisites) are met.
* Reports any unavailable features for a given setup. This requires [cortx-prvsnr](https://github.com/Seagate/cortx-prvsnr/blob/pre-cortx-1.0/Cortx-ProvisionerQuickstartGuide.md#15-virtual-machines) to be installed as this sub command uses provisioner cli to fetch the setup (virtual or physical) information.
* Installs Hare logrotate configuration files.

Conf-store keys:
None

#### Config
Generates hare and motr [cluster description file](https://github.com/Seagate/cortx-hare/blob/main/rfc/3/README.md#cluster-description-file-cdf) using [conf-store](https://github.com/Seagate/cortx-utils/tree/main/py-utils/src/utils/conf_store).

Conf-store keys:
```
cluster>server_nodes
cluster>{nodename}>network>data>public_interfaces
cluster>{name}>hostname
cluster>{name}>storage>data_devices
cluster>{name}>storage>metadata_devices
```
