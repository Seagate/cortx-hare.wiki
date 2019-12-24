# On debugging

DO NOT make the bug go away by tweaking something here and there.
Gain full understanding of the problem, find the root cause.

When facing a new problem, observe the system first and gather enough information to
be able to figure out what's going on.  Don't rush to change the system, you could be
missing opportunity to find deeper, more systemic issues.

When debugging, don't start with hypothesis.  [Ask questions][] and get answers.

[Ask questions]: https://www.youtube.com/watch?v=fE2KDzZaxvE&t=18m21s

System observability is truly paramount.

Add comments liberally.  Follow the Boy Scout Rule: “Leave things better than you found them.”

# Known bugs

## m0crate I/O fails intermittently

Issue #XXX

[Symptoms][m0crate-failure]:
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

[m0crate-failure]: http://gitlab.mero.colo.seagate.com/prasanna.kulkarni/hare/-/jobs/80977

## bootstrap-node: Unable to start m0d@0x7200000000000001:0x9 service

Issue #215

[Symptoms][unable-to-start-0x9]:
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

[unable-to-start-0x9]: http://gitlab.mero.colo.seagate.com/vvv/hare/-/jobs/80573
