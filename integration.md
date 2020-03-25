[[_TOC_]]

# EES Integration

How we integrate:

1. Take first few components (Hare, Mero, S3server). :gear: :gear: :gear:
2. Assemble them using Provisioner. :nut_and_bolt: :nut_and_bolt: :nut_and_bolt: :wrench:
3. Put a protective layer of HA on top. :umbrella2:
4. Take another component (e.g., CSM). :gear:
5. Insert it into the integrated system using Provisioner. :nut_and_bolt: :wrench:
6. Update the HA layer. :umbrella2:
7. Goto 4 until all components are integrated. :repeat:
8. You've got an EES. Enjoy! :tada:

### Milestones

* **M1** = integration of the “data path” components (items 1 and 2).
* **M2** = M1 + HA for the “data path” components (item 3).
* **M3** = M2 + integration & HA for the “management path” components
  (items 4–6 for CSM and SSPL components).
* **M4** = M3 + [“health checks”][HA requirements 2020-01-14].

[HA requirements 2020-01-14]: https://docs.google.com/spreadsheets/d/1xASlPnlFx1OmhKttbgOweHbmfbXMI6n3Pmp2TSO8ou8/edit#gid=1305517710

See also [EES Hare/HA milestones](https://docs.google.com/document/d/1B46Rfw5mYHyjW1v8OwTIk_XfgK9f5Hk9XA8Evj3C1QY/edit) gdoc.

## Smoke test

_(**XXX-TODO:** Document [dual-node setup](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Setup-Guides/QuickStart-Guide#dual-node-setup) as well.)_

* Get yourself a virtual machine (see
  [Development VMs](#development-vms) section below) or real hardware with
  CentOS 7.7 installed.

* Create `eesmoke` shell script:
  ```bash
  cat <<'EOF' >/tmp/eesmoke
  #!/usr/bin/env bash
  set -eu -o pipefail
  export PS4='+ [${BASH_SOURCE[0]##*/}:${LINENO}${FUNCNAME[0]:+:${FUNCNAME[0]}}] '

  hosts=(eosnode-1)

  components=(
      system
      system.storage

      ha.haproxy
      misc.build_ssl_cert_rpms
      misc.openldap

      eoscore
      s3server
      hare
  )

  if [[ $HOSTNAME != ${hosts[0]} ]]; then
      echo "Wrong host. Run this command at ${hosts[0]}" >&2
      exit 1
  fi

  set -x
  sudo salt-key -A -y
  for x in ${components[@]}; do
      sudo salt ${hosts[@]} state.apply components.$x
  done
  EOF
  chmod +x /tmp/eesmoke
  ```

* Run it:
  ```sh
  time /tmp/eesmoke || echo FAIL $?
  ```

# Development VMs

* Clone [`ees-prvsnr` repository][ees-prvsnr] and `cd` to it.

[ees-prvsnr]: http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr

* Add 'vvv' remote.
  ```sh
  git remote add vvv http://gitlab.mero.colo.seagate.com/vvv/ees-prvsnr.git
  git fetch -p vvv
  ```

* Switch to `vvv/hare_integration` (it has some Vagrantfile fixes;
see [ees-prvsnr!178][] and [ees-prvsnr!179][]).
  ```sh
  git checkout -b {,vvv/}hare_integration
  ```

[ees-prvsnr!178]: http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/merge_requests/178
[ees-prvsnr!179]: http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/merge_requests/179

* Create VMs.
  ```sh
  (
  set -eu -o pipefail
  set -x
  for m in eosnode-{1,2}; do
      vagrant up $m
      vagrant halt $m
      vagrant snapshot save $m clean-vm
  done
  vagrant reload /eos/
  )
  ```
