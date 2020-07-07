# Pacemaker Resource Dependency Graph

The diagram below expresses the dependencies of resources created by `build-ees-ha*` scripts.  
Note: though `stonith-cN` resources are added by ees-prvsnr component, they are still part of pacemaker cluster.

```plantuml

@startuml
skinparam defaultFontName "Ubuntu Mono"
'Colors Definitions                                     
!define _order #Red                                     
!define _coloc #Blue

node "srvnode-1" {
    interface lnetn1 as "lnet"
    interface motrn1 as "motr-kernel"
    interface ldapn1 as "ldap"
    interface s3authn1 as "s3auth"
    interface elssearchn1 as "els-search"
    interface statsdn1 as "statsd"
    interface haproxyn1 as "haproxy"
    cloud s3serverN1 as "s3server-c1-{M}"
    interface rabbitmqn1 as "rabbitmq"
    interface s3backconsn1 as "s3backcons"
    interface s3backprod1 as "s3backprod"

    [stonith2] as "stonith-c2"

    package "C1 group"{
        [ipc1] as "ip-c1"
        ipc1        --> [consul-c1]
        [consul-c1]   --> [lnet-c1]
        [lnet-c1] --> [hax-c1]
        [hax-c1]    --> [motr-confd-c1]
        [motr-confd-c1] --> [motr-ios-c1]
    }
    [freespacemon] as "motr-free-space-mon"

    [lnet-c1] --> motrn1
    motrn1 --> [hax-c1]
    ldapn1 --> s3authn1
    [motr-ios-c1] --> s3authn1
    elssearchn1 --> statsdn1
    s3authn1 --> s3serverN1
    s3authn1 *--- s3serverN1: <colocation>
    rabbitmqn1 --> s3backconsn1
    s3backconsn1 --> s3backprod1
    [motr-ios-c1] -[_order]-> freespacemon: <order start>
    [motr-ios-c1] -[_coloc]-* freespacemon: <colocation 1000>
}
node "srvnode-2" {
    interface lnetn2 as "lnet"
    interface motrn2 as "motr-kernel"
    interface ldapn2 as "ldap"
    interface s3authn2 as "s3auth"
    interface elssearchn2 as "els-search"
    interface statsdn2 as "statsd"
    interface haproxyn2 as "haproxy"
    cloud s3serverN2 as "s3server-c2-{N}"
    interface rabbitmqn2 as "rabbitmq"
    interface s3backconsn2 as "s3backcons"
    interface s3backprod2 as "s3backprod"

    [stonith1] as "stonith-c1"

    package "C2 group"{
        [ipc2] as "ip-c2"
        ipc2            --> [consul-c2]
        [consul-c2]     --> [lnet-c2]
        [lnet-c2]       ---> [hax-c2]
        [hax-c2]        --> [motr-confd-c2]
        [motr-confd-c2] --> [motr-ios-c2]
    }
    lnetn2 --right-> [lnet-c2]
    lnetn1 --right-> [lnet-c1]
    [lnet-c2] --> motrn2
    [lnet-c1] ----> motrn2
    [lnet-c2] ----> motrn1
    motrn2 --right--> [hax-c2]
    motrn1 ----> [hax-c2]
    motrn2 ----> [hax-c1]

    ldapn2 --> s3authn2
    ldapn1 --> s3authn2
    ldapn2 --> s3authn1

    [motr-ios-c2] --> s3authn2
    elssearchn2 ---> statsdn2
    elssearchn2 ----> statsdn1
    elssearchn1 ----> statsdn2
    s3authn2 --> s3serverN2
    s3authn1 ---> s3serverN2
    s3authn2 ---> s3serverN1
    s3authn2 *--- s3serverN2 : <colocation>
    rabbitmqn2 ----> s3backconsn2
    rabbitmqn2 -----> s3backconsn1
    rabbitmqn1 ---> s3backconsn2
    s3backconsn2 ---> s3backprod2
    s3backconsn1 ---> s3backprod2
    s3backconsn2 -left---> s3backprod1
    [motr-ios-c2] -[_order]-> freespacemon: <order start>
    [motr-ios-c2] -[_coloc]-* freespacemon: <colocation 1000>
}

[consul-c2] -----> [hax-c1]
[consul-c1] ----> [hax-c2]

[motr-confd-c2] ----> [motr-ios-c1]
[motr-confd-c1] ----> [motr-ios-c2]


cloud "CSM" {
    package csmkib as "csm-kibana" {
        [kibana-vip] --> [kibana] 
        [kibana]     --> [csm-agent]
        [csm-agent]  --> [csm-web]
    }
    csmkib --* elssearchn1: <colocation>
    csmkib -----* elssearchn2: <colocation>
    csmkib ----* [consul-c1]: <colocation>
    csmkib ----* rabbitmqn1: <colocation>
    csmkib ----* rabbitmqn2: <colocation>
}

cloud "SSPL" {
    [consul-c1] --> [sspl-master]
    [consul-c2] --> [sspl-master]
}

cloud "UDS" {
    [uds] --left-* [csm-agent]: <colocation>
}
@enduml
```
