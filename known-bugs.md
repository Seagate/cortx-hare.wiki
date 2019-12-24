# On debugging

DO NOT make the bug go away by tweaking something here and there.
Gain full understanding of the problem, find the root cause.

When facing a new problem, observe the system first and gather enough
information to be able to figure out what's going on.  Don't rush to
change the system, you could be missing an opportunity to find deeper,
more systemic issues.

When debugging, don't start with hypothesis.  [Ask questions][] and
get answers.

[Ask questions]: https://www.youtube.com/watch?v=fE2KDzZaxvE&t=18m21s

System observability is truly paramount.

Add comments liberally.

# Known bugs

This list is incomplete.  There are other [issues with “🐛bug” label][bug-label].

[bug-label]: http://gitlab.mero.colo.seagate.com/mero/hare/issues?label_name%5B%5D=%F0%9F%90%9Bbug

:question: _**XXX** Why do we need this page then?  Shouldn't we delete it?_

## #218 m0crate I/O fails intermittently

[Symptoms](http://gitlab.mero.colo.seagate.com/prasanna.kulkarni/hare/-/jobs/80977):
```
+ [test-boot1:28:test_cluster] do_io
+ [test-boot1:14:do_io] utils/m0crate-io-conf
+ [test-boot1:15:do_io] dd if=/dev/urandom of=/tmp/128M bs=1M count=128
128+0 records in
128+0 records out
134217728 bytes (134 MB) copied, 0.798197 s, 168 MB/s
+ [test-boot1:16:do_io] sudo m0crate -S _m0crate-io.yaml
mero[09010]:  8be0  ERROR  [cas/client.c:1163:cas_req_replied_ast]  <! rc=-111
mero[09010]:  8c80  ERROR  [dix/req.c:1393:dix_get_req_resend]  <! rc=-113
mero[09010]:  8c80  ERROR  [dix/req.c:1426:dix_get_req_resend]  <! rc=-113
mero[09010]:  8ed0  ERROR  [clovis/idx_dix.c:1210:dix_client_init]  <! rc=-113
mero[09010]:  8ed0  ERROR  [clovis/idx_dix.c:1233:idx_dix_init]  <! rc=-113
error: Failed to initialise Clovis: -113
error: Failed to parse WORKLOAD_TYPE
Unable to parse workload: -113
```

## #215 bootstrap-node: Unable to start m0d@0x7200000000000001:0x9 service

[Symptoms](http://gitlab.mero.colo.seagate.com/vvv/hare/-/jobs/80573):
```
+ [test-boot2:16:test_cluster] hctl bootstrap --mkfs cfgen/examples/ci-boot2.yaml
2019-12-20 22:56:34: Generating cluster configuration... Warning: Permanently added the RSA host key for IP address '192.168.121.73' to the list of known hosts.

Ok.
2019-12-20 22:56:38: Starting Consul server agent on this node.......... Ok.
2019-12-20 22:56:45: Importing configuration into the KV Store... Ok.
2019-12-20 22:56:45: Starting Consul agents on remaining cluster nodes.... Ok.
2019-12-20 22:56:47: Update Consul agents configs from the KV Store... Ok.
2019-12-20 22:56:48: Install Mero configuration files... Ok.
2019-12-20 22:56:48: Waiting for the RC Leader to get elected..... Ok.
2019-12-20 22:56:50: Starting Mero (phase1, mkfs)... Ok.
2019-12-20 22:58:24: Starting Mero (phase1, m0d)... [hare64227-test-boot2-ssu1] bootstrap-node: Unable to start m0d@0x7200000000000001:0x9 service
```

## #219 Post-bootstrap health check fails

[Symptoms](http://gitlab.mero.colo.seagate.com/mero/hare/-/jobs/81063):
```
+ [test-boot1-s3:125:test_cluster] hctl bootstrap --mkfs cfgen/examples/_singlenode_s3.yaml
2019-12-24 17:35:06: Generating cluster configuration... Ok.
2019-12-24 17:35:08: Starting Consul server agent on this node......... Ok.
2019-12-24 17:35:14: Importing configuration into the KV Store... Ok.
2019-12-24 17:35:14: Starting Consul agents on remaining cluster nodes... Ok.
2019-12-24 17:35:14: Update Consul agents configs from the KV Store... Ok.
2019-12-24 17:35:15: Install Mero configuration files... Ok.
2019-12-24 17:35:15: Waiting for the RC Leader to get elected........ Ok.
2019-12-24 17:35:21: Starting Mero (phase1, mkfs)... Ok.
2019-12-24 17:35:26: Starting Mero (phase1, m0d)... Ok.
2019-12-24 17:35:26: Starting Mero (phase2, mkfs)... Ok.
2019-12-24 17:35:32: Starting Mero (phase2, m0d)... Ok.
2019-12-24 17:35:33: Starting S3 servers (phase3)... Ok.
2019-12-24 17:35:35: Checking health of the services... hare64322-test-boot1-cmu ["passing","warning"]
Check 'ios' service on the node(s) listed above.
```

## #220 The control process exited with error code

[Symptoms](http://gitlab.mero.colo.seagate.com/vvv/hare/-/jobs/81129):
```
+ [test-boot2:16:test_cluster] hctl bootstrap --mkfs cfgen/examples/ci-boot2.yaml
2019-12-24 22:44:30: Generating cluster configuration... Warning: Permanently added the RSA host key for IP address '192.168.121.26' to the list of known hosts.

Ok.
2019-12-24 22:44:34: Starting Consul server agent on this node........... Ok.
2019-12-24 22:44:43: Importing configuration into the KV Store... Ok.
2019-12-24 22:44:43: Starting Consul agents on remaining cluster nodes.... Ok.
2019-12-24 22:44:44: Update Consul agents configs from the KV Store... Ok.
2019-12-24 22:44:45: Install Mero configuration files... Ok.
2019-12-24 22:44:45: Waiting for the RC Leader to get elected...... Ok.
2019-12-24 22:44:48: Starting Mero (phase1, mkfs)... Job for mero-mkfs@0x7200000000000001:0x9.service failed because the control process exited with error code. See "systemctl status mero-mkfs@0x7200000000000001:0x9.service" and "journalctl -xe" for details.
Killed by signal 1.
```
