# Basic ideas and notes

## Facts about Pacemaker

1. Each service in the HA cluster is named "resource" in terms of Pacemaker ([link](https://clusterlabs.org/pacemaker/doc/en-US/Pacemaker/1.1/html/Pacemaker_Explained/s-resource-supported.html)).
2. If something is registered as a resource, Pacemaker will track that resource's health.
   - To achieve that, each resource must be provided with a CLI interface (e.g. LSB or OCF-compliant scripts).
   - Alternatively, Pacemaker can leverage systemctl commands if the resource is a valid systemd unit.
3. Under the hood Pacemaker leverages Corosync for consistency between nodes.
4. Pacemaker seems to care about the livingness of every particular resource separately.
   - Each resource will be moved from one node to another in case if the resource fails by some reason.
     - This means that the idea of whole cluster re-configuring after the first fail must be implemented manually.

## Notes

1. In two-nodes cluster it is questionnable how the cluster will be resilient to failures and how will it get back to 2 nodes mode again.
   - By default, 2 nodes cluster will become non-functional if one of the nodes is down since no quorum is available then. Options:
     1. Use corosync's `two_node` option to tweak the quorum votes calculation ([link](https://unix.stackexchange.com/questions/502400/quorum-in-a-two-node-cluster-with-pacemaker)).
        - Split-brain is believed to be worked around by means of fencing: the first node who kills another one becomes the winner. This approach is [criticized though](http://blog.clusterlabs.org/blog/2018/two-node-problems).
     2. Turn off the quorum: `no-quorum-policy: ignore` ([link](https://clusterlabs.org/pacemaker/doc/en-US/Pacemaker/1.1/html/Pacemaker_Explained/s-cluster-options.html))

## EES challenges

In EES, it is assumed that the cluster will have the pre-defined static configurations and Pacemaker will simply switch those configurations. Below please find the ideas how this can be reached in terms of Pacemaker.

**Idea**: Hare and Mero services MUST NOT be represented as separate resources in Pacemaker. Instead, Pacemaker must see a facade or a meta-resource.

**XXX** andriy> Have you explored the possibility of configuring the resource sets? (See
https://clusterlabs.org/pacemaker/doc/en-US/Pacemaker/2.0/html/Pacemaker_Explained/s-resource-sets.html)
**XXX** konstantin> Thanks for the link! As far as I can see it can help having the resources kept together at the same node but this gives me no idea how to trigger our Hare cluster to re-configure. There is simply no such event like "onFailover". Every resource is failovered separately from each other.

![image](images/pacemaker-ees.png)

### Requirements for meta-resource

1. In normal case, each instance of the meta-resource must run at separate node.
2. In case of failover, Pacemaker must be able to move the failed instance of the meta-resource to another node.
3. When the meta-resource is STARTED at the node where another instance of MR is ALIVE, the Hare cluster must be re-configured into one-node state.
4. The meta-resource script must monitor the status of the local processes of Hare, Consul and Mero. If any of them are unhealthy, the meta-resource instance must be looking as FAILING for Pacemaker.

![image](images/pacemaker-ees-2.png)
![image](images/pacemaker-ees-failover.png)

### Notes

1. The meta-resource script becomes a quite complicated script which is responsible for bootstrapping, monitoring and shutting down the services it represents.
2. The meta-resource seems to have the list of internal states, such as:
   - STARTING_NORMALLY
   - STARTING_AS_STUB (i.e. when this instance is started just to trigger Hare cluster to re-configure).
   - RECONFIGURING_SINGLE_NODE
   - STARTED_NORMALLY
   - SHUTTING_DOWN
3. The proposed schema doesn't prevent Pacemaker to handle other resources in its natural way. For instane, CSM might be not controlled by the proposed meta-resource but handled as is.

# Addendum. Some ideas from Ivan Tischenko (as of 10/29/19)

Ivan says he is not a specialist in Pacemaker but he brought some new insights into the idea proposed above.

## Summary

1. Meta-resource MUST NOT represent or hide any process from Pacemaker. It is not a facade.
2. Meta-resource is just a way to trigger re-configuring the Hare cluster when one of the nodes goes down.

### Benefits if compared to the idea described above:

1. Meta-resource is not responsible for monitoring the other services and processes.
2. As a result it doesn't have any complicated internal state.

## Details

1. All our services such as Consul, HAX or Mero are exposed as valid Pacemaker resources.
2. In addition to our "normal" resources a stub one is added. This document refers it as "meta-resource".
3. Meta-resource has no dependencies on the other resources. Its startup script can reuse `start` and `stop` operations to make side effects at the other processes and system services (which potentially can be Pacemaker's resources).
4. Using Pacemaker capabilities we can specify that each meta-resource must ideally run at a separate node and run two meta-resources at the same node in the worst case.
   - **TODO** research how exactly this can be achieved.
5. When meta-resource instance is being launched at the node where another instance is already there, the newly launched meta-resource triggers Hare cluster to re-configure.

## Open questions

1. How to bootstrap the Hare cluster at the very beginning?
