Dear colleagues,

Please join me in congratulating @konstantin.nekrasov and @mandar.sawant with successful [demonstration](https://drive.google.com/file/d/1-h6DOuLSKghJsDdU_OvFJ6WhrKOZoXNa/view) of an essential component of Hare software stack — `hax` (HA eXchange) server!

# Hare

Hare (HAlon REplacement) is a collection of shell and Python scripts, which (will) generate initial configuration of Mero cluster, start/stop Mero cluster, monitor health of software and hardware entities, communicate availability state updates to Mero servers and clients.

Hare is backed by [Consul](https://www.consul.io/).

# hax

`hax` is a bridge between Consul and Mero processes (those are unable to talk to Consul directly).  `consul` agent and `hax` substitute `halond` on a given node: `hax` answers "entrypoint" requests of starting m0d processes and transmits HA states to local Mero processes.

![hax](http://gitlab.mero.colo.seagate.com/mero/hare/raw/master/rfc/5/hax.png)

See [5/HAX RFC](http://gitlab.mero.colo.seagate.com/mero/hare/tree/master/rfc/5#ha-exchange-hax) for more details.

:film\_projector: [Watch the demo](https://drive.google.com/file/d/1-h6DOuLSKghJsDdU_OvFJ6WhrKOZoXNa/view).

----

@konstantin.nekrasov, @mandar.sawant: Great job, guys! :thumbsup\_tone1:

--@vvv