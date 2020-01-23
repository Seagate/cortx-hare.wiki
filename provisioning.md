# Integration with provisioning

## Smoke test

Get yourself a virtual machine (see
[Development VMs](#development-vms) section below) or real hardware with
CentOS 7.7 installed.

Create `eesmoke` shell script:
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

Run it:
```sh
time /tmp/eesmoke || echo FAIL $?
```

# Development VMs

```sh
(
set -eu -o pipefail
set -x
for m in eosnode-{1,2}; do
    vagrant up $m
    vagrant halt $m
    vagrant snapshot save $m clean-vm
    vagrant up $m
done
)
```
