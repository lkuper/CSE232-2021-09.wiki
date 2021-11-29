# Discussion for: Giuseppe DeCandia et al., "Dynamo: Amazon’s Highly Available Key-value Store" (SOSP 2007)

## Paper overview

(to be filled in by scribes)

## Discussion questions

### Q1

*(Contributed by [@pan-jessica](https://github.com/pan-jessica))*

The previous paper we read, “Paxos Made Live," discusses the fault-tolerant system at Google, Chubby. How does Chubby compare to Dynamo? What are the differences between the two in terms of implementation and design?

#### Discussion summary for Q1

(to be filled in by scribes)

### Q2

*(Contributed by [@nliittsc](https://github.com/nliittsc))*

Dynamo uses what is called a gossip-style method for failure detection. Roughly, for failure detection, if a process P sees that a process Q is not responding to its requests, P can attempt to gossip (broadcast) that Q is down to the rest of the nodes in the network. In this way, failure detection is essentially decentralized. What do you think are the main advantages and disadvantages of a decentralized failure detection model, as opposed to having a centralized observer node which serves as the failure detector?

#### Discussion summary for Q2

(to be filled in by scribes)

### Q3

What exactly does the paper mean by "at Amazon, SLAs are expressed and measured at the 99.9th percentile of the distribution"?  What is an SLA, and what distribution are the authors talking about?  What would the alternative be?

#### Discussion summary for Q3

(to be filled in by scribes)

### Q4

Section 2.3 of the paper states, "Many traditional data stores execute conflict resolution during writes and keep the read complexity simple [7]. In such systems, writes may be rejected if the data store cannot reach all (or a majority of) the replicas at a given time. On the other hand, Dynamo targets the design space of an “always writeable” data store (i.e., a data store that is highly available for writes)... this requirement forces us to push the complexity of conflict resolution to the reads in order to ensure that writes are never rejected."  What type of system would benefit from being "always readable", with conflict resolution on writes rather than reads? Name a few examples.

#### Discussion summary for Q4

(to be filled in by scribes)

## Errata

Running list of typos / issues found in the paper:

  * (to be filled in by scribes, if any)
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * (to be filled in by scribes, if any)
