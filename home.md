# Getting started

This project uses [PC3 (Pedantic Code Construction Contract)][9/PC3]
process for contributions.

Cluster bootstrap procedure is described in [6/BOOT][].

[6/BOOT]: https://github.com/Seagate/cortx-hare/blob/dev/rfc/6/README.md
[9/PC3]: https://github.com/Seagate/cortx-hare/blob/dev/rfc/9/README.md

# Specifications

We collect [specifications](https://github.com/Seagate/cortx-hare/tree/dev/rfc) for APIs, file formats, wire protocols, and processes.

# What's inside the repo

[cortx-hare repository](https://github.com/seagate/cortx-hare) contains:
- [`cfgen`](https://github.com/Seagate/cortx-hare/blob/dev/rfc/18/README.md) configuration generator
- [`hax`](https://github.com/Seagate/cortx-hare/blob/dev/rfc/5/README.md) bridge daemon
- [`hctl`](https://github.com/Seagate/cortx-hare/blob/dev/rfc/11/README.md) CLI tool
- `utils/hare-*` &mdash; subcommands of the `hctl` CLI tool
- [RFCs](https://github.com/Seagate/cortx-hare/tree/dev/rfc)
- systemd files

# EES dual-node setup

This diagram shows two nodes (rectangles).  Nodes share disks container,
known as “PODS” (that thing with barrels in the middle).  Coloured rectangles
are OS processes.  Consul and hax processes “belong to Hare”.

![ees-nodes_ears](uploads/f951a8a55ce668a74628f9c0a9843a11/ees-nodes_ears.png)

# Hare fun!

<img src="uploads/83baa580fee36e506c7b5c9ff8deacdf/trojan-rabbit.jpg" alt="trojan-rabbit" title="BEDEMIR:  Sir!  I have a plan, sir." height="250 px" />
