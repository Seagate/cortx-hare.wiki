# Getting started

This project uses [PC3 (Pedantic Code Construction Contract)][9/PC3]
process for contributions.

Cluster bootstrap procedure is described in [6/BOOT][].

[6/BOOT]: http://gitlab.mero.colo.seagate.com/mero/hare/blob/master/rfc/6/README.md
[9/PC3]: http://gitlab.mero.colo.seagate.com/mero/hare/blob/master/rfc/9/README.md

# Specifications

We collect [specifications](http://gitlab.mero.colo.seagate.com/mero/hare/blob/master/rfc)
for APIs, file formats, wire protocols, and processes.

# What's inside the repo

[hare repository](http://gitlab.mero.colo.seagate.com/mero/hare/tree/master) contains:
- [`cfgen`](http://gitlab.mero.colo.seagate.com/mero/hare/blob/master/rfc/3/README.md)
  configuration generator
- [CI scripts](http://gitlab.mero.colo.seagate.com/mero/hare/blob/master/ci/README.md)
- [`hax`](http://gitlab.mero.colo.seagate.com/mero/hare/blob/master/rfc/5/README.md) bridge daemon
- [`hctl`](http://gitlab.mero.colo.seagate.com/mero/hare/blob/master/rfc/11/README.md) CLI tool
- `utils/build-ees-ha*` &mdash; [Pacemaker](https://clusterlabs.org/pacemaker/doc/en-US/Pacemaker/2.0/html-single/Clusters_from_Scratch/index.html#_what_is_emphasis_pacemaker_emphasis) HA scripts
- `utils/hare-*` &mdash; subcommands of the `hctl` CLI tool
- [RFCs](http://gitlab.mero.colo.seagate.com/mero/hare/blob/master/rfc)
- systemd files

# EES dual-node setup

This diagram shows two nodes (rectangles).  Nodes share disks container,
known as “PODS” (that thing with barrels in the middle).  Coloured rectangles
are OS processes.  Consul and hax processes “belong to Hare”.

![ees-nodes_ears](uploads/f951a8a55ce668a74628f9c0a9843a11/ees-nodes_ears.png)

# Hare fun!

<img src="uploads/83baa580fee36e506c7b5c9ff8deacdf/trojan-rabbit.jpg" alt="trojan-rabbit" title="BEDEMIR:  Sir!  I have a plan, sir." height="250 px" />
