# Discussion for: Jim Waldo et al., "A Note on Distributed Computing" (1994)

## Paper overview
Good introduction to distributed systems! Latency is in a very different place than it was back then. This paper is really prophetic in a lot of ways. Very old systems, talking about novel systems (distributed), tries to implement old techniques on new problem. 


## Discussion questions

### Q0 (warm-up question)

What do Waldo et al. say are the major differences between local computing and distributed computing?  Which of these differences do they say is most fundamental?  Which do they say is least fundamental?

#### Discussion summary for Q0
Partial Failures and concurrency is the most fundamental issue. Latency and memory acces is the least fundamental.

Class:
Partial failure and concurrency is the biggest issue. 

### Q1

*(Contributed by [@Aditya-1996](https://github.com/Aditya-1996))*

In section 4.3, when discussing partial failure, Waldo et al. write, "Not only is the failure of the distributed components independent, but there is no common agent that is able to determine what component has failed and inform the other components of that failure, no global state that can be examined that allows determination of exactly what error has occurred."  What exactly is the reason that a component's failure cannot be detected and communicated in a distributed system?  Would it be possible to have 'common agents' installed at several points on a distributed network to ensure that the exact component failure is picked up?

#### Discussion summary for Q1

Very good question! In HPC systems there is a checkpointing approach. But it very much depends in different types of distributed computing. 


Class:
Common agents can fail just as well due to being part of the network. All to All connections can help in this space, gets rid of who watches the watchman problem. Centralized resource managers can be error prone due to failures in connection and network partition. Perfect failure detection is impossible in an asynchronous system. There is no common agent that determines what failures occurs. 

### Q2

*(Contributed by [@jabowen](https://github.com/jabowen))*

Section 6 of the paper mentions that NFS uses a centralized resource manager, and because of that could be argued to not be a "genuinely distributed" system.  Do you think that use of a centralized resource manager makes NFS a non-distributed system?  Why or why not?

#### Discussion summary for Q2

NFS is very localized it doesnt network. Does map reduce count as having a centralized manager?

Class:
If there is a centralized resource manager, asking nodes to keep up with agents.
What about hybrid systems with some peer to peer communication. Decentralized algorithms are a subset of distributed systems. If you are going to have centralization there is a compromise

### Q3

In section 4.3, when discussing the need for distributed applications to handle concurrent invocations of operations, Waldo et al. write, "One might argue that a multi-threaded application needs to deal with these same issues. However, there is a subtle difference. In a multi-threaded application, there is no real source of indeterminacy of invocations of operations.  The application programmer has complete control over invocation order when desired. A distributed system by its nature introduces truly asynchronous operation invocations."

Based on your experience and intuition, how would you characterize the differences between shared-memory multi-threaded programming and distributed programming?  Do you agree with Waldo et al. that "there is no real source of indeterminacy" in single-machine, shared-memory multi-threaded programming, and that it is possible for the programmer to have "complete control over invocation order when desired"?

(Let's assume that "indeterminacy" is a synonym for "nondeterminism", and that the kind of nondeterminism we are talking about is _schedule nondeterminism_, that is, nondeterminism in the order in which operations are executed, as opposed to other kinds of nondeterminism, for instance, the intentional nondeterminism of a random number generator.)

#### Discussion summary for Q3

If sequence matters its a problem with multhreading


Class:
There are a lot of concepts that are shared between parralelization and distributed computing, distinction is failure. Paper is dismissing how hard it is to do shared memory processing. You could force sequencing in a single system but that kinda defeats the point. 

## Errata

Running list of typos / issues found in the paper:

  * (to be filled in by scribes, if any)
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * (to be filled in by scribes, if any)

