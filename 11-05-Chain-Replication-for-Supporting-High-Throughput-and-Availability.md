# Discussion for: Robbert van Renesse and Fred B. Schneider, "Chain Replication for Supporting High Throughput and Availability" (OSDI 2004)

## Paper overview

(to be filled in by scribes)

## Discussion questions

### Q1

In class, we discussed how chain replication and primary-backup replication compare to each other with regard to *throughput* and *latency*.  The RADOS distributed storage system uses a variant of chain replication called _splay replication_ that tries to combine the strengths of the two approaches.

Look at Figure 2 of the [RADOS paper](https://ceph.io/assets/pdfs/weil-rados-pdsw07.pdf)), which illustrates splay replication.  How do you think splay replication might improve on chain replication and primary-backup replication?

#### Discussion summary for Q1

(to be filled in by scribes)

### Q2

*(Discussed on Zulip by [@aakash-mishra](https://github.com/aakash-mishra) and others)*

Section 3 of the paper says:

> Note that some redundant computation associated with the *t*-1 servers is avoided in chain replication because the new value is computed once by the head and then forwarded down the chain, so each replica has only to perform a write. This forwarding of state changes also means update can be a non-deterministic operation -- the non-deterministic choice is made once, by the head.

This approach is known as _passive replication_: compute the result of an operation on one replica, and then forward the result of the operation to other replicas.  A alternative would be to forward the actual operation to be done and then do the computation individually on each replica. This alternative approach is known as _active replication_.

Under what circumstances do you think passive replication would be better?  Under what circumstances would active replication be better?  Discuss with your group.

#### Discussion summary for Q2

*(Contributed by [@Smruthi-Pobbathi](https://github.com/Smruthi-Pobbathi))*

### Q3

The paper says, "Our current prototype is intended primarily for use in relatively homogeneous LAN clusters."  Why might chain replication (and primary/backup replication) *not* be the most appropriate protocol to use across the wide-area network (say, one server in London, one in Tokyo, and one in San Francisco)?

#### Discussion summary for Q3

(to be filled in by scribes)

## Errata

Running list of typos / issues found in the paper:

  * (to be filled in by scribes, if any)
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * (to be filled in by scribes, if any)
