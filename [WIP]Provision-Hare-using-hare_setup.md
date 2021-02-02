## Pre requisites
#### [cortx-py-utils](https://github.com/Seagate/cortx-utils/tree/main/py-utils#cortx-python-utilities)
#### [cortx-motr](https://github.com/Seagate/cortx-motr/blob/main/doc/Quick-Start-Guide.rst#quick-start-guide)
#### [Consul](https://github.com/Seagate/cortx-hare#building-from-source)
#### [S3server (optional)](https://github.com/Seagate/cortx-s3server/blob/main/docs/CORTX-S3%20Server%20Quick%20Start%20Guide.md#cortx-s3-server-quick-start-guide)
#### [Hare](https://github.com/Seagate/cortx-hare#installation)

### Hare setup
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
