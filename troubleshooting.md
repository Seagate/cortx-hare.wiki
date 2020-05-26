[[_TOC_]]

# HA Troubleshooting

## hctl reportbug

First of all, create forensic data for developers:

```
smc19-m10:~$ hctl reportbug
Created /tmp/hare/hare_smc19-m10.tar.gz
```

Attach this archive file to your bug report.

## Triage the problem

Check the output of `sudo pcs status`.

<details>
<summary>All is well</summary>

```
smc19-m10:~$ sudo pcs status
Cluster name: cortx_cluster
Stack: corosync
Current DC: srvnode-2 (version 1.1.21-4.el7-f14e36fd43) - partition with quorum
Last updated: Tue May 26 08:45:31 2020
Last change: Mon May 25 18:00:25 2020 by hacluster via crmd on srvnode-2

2 nodes configured
65 resources configured

Online: [ srvnode-1 srvnode-2 ]

Full list of resources:

 Clone Set: ClusterIP-clone [ClusterIP] (unique)
     ClusterIP:0	(ocf::heartbeat:IPaddr2):	Started srvnode-1
     ClusterIP:1	(ocf::heartbeat:IPaddr2):	Started srvnode-2
 stonith-c1	(stonith:fence_ipmilan):	Started srvnode-2
 stonith-c2	(stonith:fence_ipmilan):	Started srvnode-1
 Clone Set: lnet-clone [lnet]
     Started: [ srvnode-1 srvnode-2 ]
 Resource Group: c1
     ip-c1	(ocf::heartbeat:IPaddr2):	Started srvnode-1
     lnet-c1	(ocf::eos:lnet):	Started srvnode-1
     consul-c1	(systemd:hare-consul-agent-c1):	Started srvnode-1
     hax-c1	(systemd:hare-hax-c1):	Started srvnode-1
     mero-confd-c1	(systemd:m0d@0x7200000000000001:0x9):	Started srvnode-1
     mero-ios-c1	(systemd:m0d@0x7200000000000001:0xc):	Started srvnode-1
 Resource Group: c2
     ip-c2	(ocf::heartbeat:IPaddr2):	Started srvnode-2
     lnet-c2	(ocf::eos:lnet):	Started srvnode-2
     consul-c2	(systemd:hare-consul-agent-c2):	Started srvnode-2
     hax-c2	(systemd:hare-hax-c2):	Started srvnode-2
     mero-confd-c2	(systemd:m0d@0x7200000000000001:0x52):	Started srvnode-2
     mero-ios-c2	(systemd:m0d@0x7200000000000001:0x55):	Started srvnode-2
 Clone Set: mero-kernel-clone [mero-kernel]
     Started: [ srvnode-1 srvnode-2 ]
 Clone Set: ldap-clone [ldap]
     Started: [ srvnode-1 srvnode-2 ]
 Clone Set: s3auth-clone [s3auth]
     Started: [ srvnode-1 srvnode-2 ]
 Clone Set: els-search-clone [els-search]
     Started: [ srvnode-1 srvnode-2 ]
 Clone Set: statsd-clone [statsd]
     Started: [ srvnode-1 srvnode-2 ]
 haproxy-c1	(systemd:haproxy):	Started srvnode-1
 haproxy-c2	(systemd:haproxy):	Started srvnode-2
 Clone Set: rabbitmq-clone [rabbitmq]
     Started: [ srvnode-1 srvnode-2 ]
 s3backcons-c1	(systemd:s3backgroundconsumer):	Started srvnode-1
 s3backcons-c2	(systemd:s3backgroundconsumer):	Started srvnode-2
 s3backprod	(systemd:s3backgroundproducer):	Started srvnode-1
 s3server-c1-1	(systemd:s3server@0x7200000000000001:0x22):	Started srvnode-1
 s3server-c1-2	(systemd:s3server@0x7200000000000001:0x25):	Started srvnode-1
 s3server-c1-3	(systemd:s3server@0x7200000000000001:0x28):	Started srvnode-1
 s3server-c1-4	(systemd:s3server@0x7200000000000001:0x2b):	Started srvnode-1
 s3server-c1-5	(systemd:s3server@0x7200000000000001:0x2e):	Started srvnode-1
 s3server-c1-6	(systemd:s3server@0x7200000000000001:0x31):	Started srvnode-1
 s3server-c1-7	(systemd:s3server@0x7200000000000001:0x34):	Started srvnode-1
 s3server-c1-8	(systemd:s3server@0x7200000000000001:0x37):	Started srvnode-1
 s3server-c1-9	(systemd:s3server@0x7200000000000001:0x3a):	Started srvnode-1
 s3server-c1-10	(systemd:s3server@0x7200000000000001:0x3d):	Started srvnode-1
 s3server-c1-11	(systemd:s3server@0x7200000000000001:0x40):	Started srvnode-1
 s3server-c2-1	(systemd:s3server@0x7200000000000001:0x6b):	Started srvnode-2
 s3server-c2-2	(systemd:s3server@0x7200000000000001:0x6e):	Started srvnode-2
 s3server-c2-3	(systemd:s3server@0x7200000000000001:0x71):	Started srvnode-2
 s3server-c2-4	(systemd:s3server@0x7200000000000001:0x74):	Started srvnode-2
 s3server-c2-5	(systemd:s3server@0x7200000000000001:0x77):	Started srvnode-2
 s3server-c2-6	(systemd:s3server@0x7200000000000001:0x7a):	Started srvnode-2
 s3server-c2-7	(systemd:s3server@0x7200000000000001:0x7d):	Started srvnode-2
 s3server-c2-8	(systemd:s3server@0x7200000000000001:0x80):	Started srvnode-2
 s3server-c2-9	(systemd:s3server@0x7200000000000001:0x83):	Started srvnode-2
 s3server-c2-10	(systemd:s3server@0x7200000000000001:0x86):	Started srvnode-2
 s3server-c2-11	(systemd:s3server@0x7200000000000001:0x89):	Started srvnode-2
 mero-free-space-mon	(systemd:mero-free-space-monitor):	Started srvnode-2
 Master/Slave Set: sspl-master [sspl]
     Masters: [ srvnode-2 ]
     Slaves: [ srvnode-1 ]
 Resource Group: csm-kibana
     kibana-vip	(ocf::heartbeat:IPaddr2):	Started srvnode-1
     kibana	(systemd:kibana):	Started srvnode-1
     csm-web	(systemd:csm_web):	Started srvnode-1
     csm-agent	(systemd:csm_agent):	Started srvnode-1
 uds	(systemd:uds):	Started srvnode-1

Daemon Status:
  corosync: active/enabled
  pacemaker: active/enabled
  pcsd: active/enabled
```

</details>

<details>

<summary>Failed Resource Actions</summary>

```
smc24-m10:~$ sudo pcs status
Cluster name: cortx_cluster
Stack: corosync
Current DC: srvnode-2 (version 1.1.21-4.el7-f14e36fd43) - partition with quorum
Last updated: Tue May 26 08:52:55 2020
Last change: Tue May 19 18:58:32 2020 by hacluster via crmd on srvnode-1

2 nodes configured
65 resources configured (2 DISABLED)

Online: [ srvnode-1 srvnode-2 ]

Full list of resources:

 Clone Set: ClusterIP-clone [ClusterIP] (unique)
     ClusterIP:0	(ocf::heartbeat:IPaddr2):	Started srvnode-1
     ClusterIP:1	(ocf::heartbeat:IPaddr2):	Started srvnode-2
 Clone Set: lnet-clone [lnet]
     Started: [ srvnode-1 srvnode-2 ]
 Resource Group: c1
     ip-c1	(ocf::heartbeat:IPaddr2):	Started srvnode-1
     lnet-c1	(ocf::eos:lnet):	Started srvnode-1
     consul-c1	(systemd:hare-consul-agent-c1):	Started srvnode-1
     hax-c1	(systemd:hare-hax-c1):	Started srvnode-1
     mero-confd-c1	(systemd:m0d@0x7200000000000001:0x9):	Started srvnode-1
     mero-ios-c1	(systemd:m0d@0x7200000000000001:0xc):	Started srvnode-1
 Resource Group: c2
     ip-c2	(ocf::heartbeat:IPaddr2):	Started srvnode-2
     lnet-c2	(ocf::eos:lnet):	Started srvnode-2
     consul-c2	(systemd:hare-consul-agent-c2):	Started srvnode-2
     hax-c2	(systemd:hare-hax-c2):	Started srvnode-2
     mero-confd-c2	(systemd:m0d@0x7200000000000001:0x52):	Started srvnode-2
     mero-ios-c2	(systemd:m0d@0x7200000000000001:0x55):	Started srvnode-2
 Clone Set: mero-kernel-clone [mero-kernel]
     Started: [ srvnode-1 srvnode-2 ]
 Clone Set: ldap-clone [ldap]
     Started: [ srvnode-1 srvnode-2 ]
 Clone Set: s3auth-clone [s3auth]
     Started: [ srvnode-1 srvnode-2 ]
 Clone Set: els-search-clone [els-search]
     Started: [ srvnode-1 srvnode-2 ]
 Clone Set: statsd-clone [statsd]
     Started: [ srvnode-1 srvnode-2 ]
 haproxy-c1	(systemd:haproxy):	Started srvnode-1
 haproxy-c2	(systemd:haproxy):	Started srvnode-2
 Clone Set: rabbitmq-clone [rabbitmq]
     Started: [ srvnode-1 srvnode-2 ]
 s3backcons-c1	(systemd:s3backgroundconsumer):	Started srvnode-1
 s3backcons-c2	(systemd:s3backgroundconsumer):	Started srvnode-2
 s3backprod	(systemd:s3backgroundproducer):	Started srvnode-2
 s3server-c1-1	(systemd:s3server@0x7200000000000001:0x22):	Started srvnode-1
 s3server-c1-2	(systemd:s3server@0x7200000000000001:0x25):	Started srvnode-1
 s3server-c1-3	(systemd:s3server@0x7200000000000001:0x28):	Started srvnode-1
 s3server-c1-4	(systemd:s3server@0x7200000000000001:0x2b):	Started srvnode-1
 s3server-c1-5	(systemd:s3server@0x7200000000000001:0x2e):	Started srvnode-1
 s3server-c1-6	(systemd:s3server@0x7200000000000001:0x31):	Started srvnode-1
 s3server-c1-7	(systemd:s3server@0x7200000000000001:0x34):	Started srvnode-1
 s3server-c1-8	(systemd:s3server@0x7200000000000001:0x37):	Started srvnode-1
 s3server-c1-9	(systemd:s3server@0x7200000000000001:0x3a):	Started srvnode-1
 s3server-c1-10	(systemd:s3server@0x7200000000000001:0x3d):	Started srvnode-1
 s3server-c1-11	(systemd:s3server@0x7200000000000001:0x40):	Started srvnode-1
 s3server-c2-1	(systemd:s3server@0x7200000000000001:0x6b):	Started srvnode-2
 s3server-c2-2	(systemd:s3server@0x7200000000000001:0x6e):	Started srvnode-2
 s3server-c2-3	(systemd:s3server@0x7200000000000001:0x71):	Started srvnode-2
 s3server-c2-4	(systemd:s3server@0x7200000000000001:0x74):	Started srvnode-2
 s3server-c2-5	(systemd:s3server@0x7200000000000001:0x77):	Started srvnode-2
 s3server-c2-6	(systemd:s3server@0x7200000000000001:0x7a):	Started srvnode-2
 s3server-c2-7	(systemd:s3server@0x7200000000000001:0x7d):	Started srvnode-2
 s3server-c2-8	(systemd:s3server@0x7200000000000001:0x80):	Started srvnode-2
 s3server-c2-9	(systemd:s3server@0x7200000000000001:0x83):	Started srvnode-2
 s3server-c2-10	(systemd:s3server@0x7200000000000001:0x86):	Started srvnode-2
 s3server-c2-11	(systemd:s3server@0x7200000000000001:0x89):	Started srvnode-2
 mero-free-space-mon	(systemd:mero-free-space-monitor):	Started srvnode-1
 Master/Slave Set: sspl-master [sspl]
     Stopped (disabled): [ srvnode-1 srvnode-2 ]
 Resource Group: csm-kibana
     kibana-vip	(ocf::heartbeat:IPaddr2):	Started srvnode-1
     kibana	(systemd:kibana):	Started srvnode-1
     csm-web	(systemd:csm_web):	Started srvnode-1
     csm-agent	(systemd:csm_agent):	Started srvnode-1
 uds	(systemd:uds):	Started srvnode-1
 stonith-c1	(stonith:fence_ipmilan):	Started srvnode-2
 stonith-c2	(stonith:fence_ipmilan):	Started srvnode-1

Failed Resource Actions:
* s3server-c1-3_monitor_60000 on srvnode-1 'not running' (7): call=292, status=complete, exitreason='',
    last-rc-change='Tue May 26 05:45:24 2020', queued=0ms, exec=0ms
* s3server-c1-8_monitor_60000 on srvnode-1 'not running' (7): call=297, status=complete, exitreason='',
    last-rc-change='Tue May 26 05:45:24 2020', queued=0ms, exec=0ms
* mero-confd-c1_start_0 on srvnode-2 'unknown error' (1): call=21193, status=complete, exitreason='',
    last-rc-change='Tue May 26 05:40:17 2020', queued=0ms, exec=2077ms

Daemon Status:
  corosync: active/enabled
  pacemaker: active/enabled
  pcsd: active/enabled
```

</details>
