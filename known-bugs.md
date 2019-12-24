# Known bugs

* m0crate I/O fails intermittently
  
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
