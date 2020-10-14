# Motr pools and profiles

We have all those disks to store data on.  Disks are put into disk _enclosures_ which, in turn, are arranged in _racks_.

Motr I/O services [stripe](https://en.wikipedia.org/wiki/Data_striping) data across disks.  Striping improves I/O performance and makes the system more resilient &mdash; if one disk fails, its data can be restored elsewhere.  We want to stripe _parity groups_ [\[HLD-SNS\]][HLD-SNS] not only across disks, but across disk enclosures as well, in order to avoid data loss in case some enclosure gets disconnected or powered off.  Motr uses _parity declustering_ striping algorithm.

Motr works with _pools_ of storage devices.  Parameters of parity declustering, such as how many data units and parity units are there in a parity group, are defined per pool.

_Pools_ refer to non-overlapping sets of disks.

_Profile_ is a reference to one or more pools.

When Motr _client_ is started, it receives profile fid from the command line.  Motr client will only be able to use those pools which are referred to by its profile.

# Multiple pools

Some uses of multiple pools:

* Distribute pools between groups of users.  When users work with different pools, they are less likely to overwrite each other's data.
* Use various striping patterns: 8+2 for one pool, 16+2 for another, etc.
* Hardware addition (aka "scale out") &mdash; new disks form new pool.

# Motr configuration schema

![m0conf-schema.png](images/m0conf-schema.png)

# References

* \[HLD-SNS\] [High Level Design of SNS Repair][HLD-SNS]

[HLD-SNS]: https://seagatetechnology.sharepoint.com/:w:/r/sites/gteamdrv1/tdrive1224/_layouts/15/Doc.aspx?sourcedoc=%7BD826B1DE-A452-4EE4-AF09-82219A67887A%7D&file=HLD%20of%20SNS%20Repair.docx&action=default&mobileredirect=true&DefaultItemOpen=1
