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

Hare is mostly an incorporeal being, i.e., you won't find many hare processes running in the system.
Hare performs initial set-up of systems like Consul and Pacemaker and then lets them do most of the work.

[hare repository](http://gitlab.mero.colo.seagate.com/mero/hare/tree/master) consists of
- one daemon program — [`hax` bridge](http://gitlab.mero.colo.seagate.com/mero/hare/blob/master/rfc/5/README.md);
- several programs that only run during system start-up — [`bootstrap`](http://gitlab.mero.colo.seagate.com/mero/hare/blob/master/rfc/6/README.md), [`cfgen`](http://gitlab.mero.colo.seagate.com/mero/hare/blob/master/rfc/3/README.md);
- systemd files;
- health check scripts that are executed by Consul;
- [CI scripts](http://gitlab.mero.colo.seagate.com/mero/hare/blob/master/ci/README.md).

The diagram below depicts EES dual-node setup — two boxes (nodes)
with PODS (disks container) in the middle.  Coloured rectangles are OS processes.
“Hare processes” are inside dotted ovals.

![ees-nodes_ears](uploads/f951a8a55ce668a74628f9c0a9843a11/ees-nodes_ears.png)

(This is _schematic_ representation.  Actual system has neither ears, nor eyes.)

# Demos

Date | Demo
--- | ---
2019-11-27 | [HA Failover & Failback PoC](https://drive.google.com/file/d/13dH_tIUf3ynu8OdTzT8FSSIW6buGiDt7/view)
2019-11-12 | [System start & I/O. Failover](https://docs.google.com/presentation/d/1BxJtmlrM5jsRBXMU7sxOXe28DlKMy_iGfi4gudiV8WM/edit#slide=id.g6b02487f09_0_104)
2019-10-16 | [hare-status/shutdown](https://drive.google.com/file/d/1PnSFpuisVQqsKVcpZ-JDhz75ZD4Zfzgz/view)
2019-09-27 | [bootstrap](https://drive.google.com/file/d/1R8h1ZqujGmzPyT9sjfjWHD4nnj9nWHNc/view)
2019-08-29 | [health-checking-m0ds](demos/health-checking-m0ds)
2019-08-19 | [cfgen-PR](demos/cfgen-PR)
2019-08-01 | [hax-entrypoint](demos/hax-entrypoint)

[:file\_folder: Google drive folder](https://drive.google.com/drive/folders/1mV6ARn1DtpHdlOetOVXJr7RF4RUulnt2)

# Hare fun!

<img src="uploads/83baa580fee36e506c7b5c9ff8deacdf/trojan-rabbit.jpg" alt="trojan-rabbit" title="BEDEMIR:  Sir!  I have a plan, sir." height="250 px" />

# IO
[S3 IO](S3-IO)