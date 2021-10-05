# Discussion for: Jim Waldo et al., "A Note on Distributed Computing" (1994)

## Paper overview

The paper talks about implmentation of object oriented paradigm in local and distributed systems and the risk involved in ignoring their differences. The authors are critical of the unified object model used in local computing development adopted to build distributed systems without addressing the latter's concern. The Unified Object Model papers over issues like latency, memory handling, concurrency, and partial failures in distributed Systems.

Throughout the paper, the authors emphasize on being aware of the differences between local vs. distributed computing while adopting object oriented paradigm for distributed systems.

## Discussion questions

### Q0 (warm-up question)

What do Waldo et al. say are the major differences between local computing and distributed computing?  Which of these differences do they say is most fundamental?  Which do they say is least fundamental?

#### Discussion summary for Q0

Latency, memory Access, partial failure and concurrency were the major differences highlighted in the paper. According to the authors, partial failure and concurreny issues were the most fundamental ones since the other differences could be masked with local computing paradigm but masking partial failure and concurrency did not seem logically possible.


### Q1

*(Contributed by [@Aditya-1996](https://github.com/Aditya-1996))*

In section 4.3, when discussing partial failure, Waldo et al. write, "Not only is the failure of the distributed components independent, but there is no common agent that is able to determine what component has failed and inform the other components of that failure, no global state that can be examined that allows determination of exactly what error has occurred."  What exactly is the reason that a component's failure cannot be detected and communicated in a distributed system?  Would it be possible to have 'common agents' installed at several points on a distributed network to ensure that the exact component failure is picked up?

#### Discussion summary for Q1

Reason that a component's failure cannot be detected in distributed systems?
1. Difficult to tell the nature of failure - networks or hardware?
2. Design paradigms to handle concurrent failures and differentiating them is difficult at global level

Issues with installing commong agents:
1. What if these agents fail? Do you need new components to monitor these agents?
2. Painstaking to implement

Other discussed systems: ALL  to All nodes connections.

Issues with all to all : 
1. Scaling
2. Network partitions will split them into unsynced network groups



### Q2

*(Contributed by [@jabowen](https://github.com/jabowen))*

Section 6 of the paper mentions that NFS uses a centralized resource manager, and because of that could be argued to not be a "genuinely distributed" system.  Do you think that use of a centralized resource manager makes NFS a non-distributed system?  Why or why not?

#### Discussion summary for Q2

The definition of using centralized resource manager does not make a system distributed is the perspective of the authors, which was used in the context of criticizing the NFS. There is no fixed definition for a distributed systems.

Lindsey's claim: Both decentralized systems (one without centralized resource manager) and systems using centralized resource manager can be subset of distributed systems.

### Q3

In section 4.3, when discussing the need for distributed applications to handle concurrent invocations of operations, Waldo et al. write, "One might argue that a multi-threaded application needs to deal with these same issues. However, there is a subtle difference. In a multi-threaded application, there is no real source of indeterminacy of invocations of operations.  The application programmer has complete control over invocation order when desired. A distributed system by its nature introduces truly asynchronous operation invocations."

Based on your experience and intuition, how would you characterize the differences between shared-memory multi-threaded programming and distributed programming?  Do you agree with Waldo et al. that "there is no real source of indeterminacy" in single-machine, shared-memory multi-threaded programming, and that it is possible for the programmer to have "complete control over invocation order when desired"?

(Let's assume that "indeterminacy" is a synonym for "nondeterminism", and that the kind of nondeterminism we are talking about is _schedule nondeterminism_, that is, nondeterminism in the order in which operations are executed, as opposed to other kinds of nondeterminism, for instance, the intentional nondeterminism of a random number generator.)

#### Discussion summary for Q3

Scheduled non determinancy exists in multi threaded computing in single machine shared-memory multi-threaded programming. We have multi cores which run different processes which make it a distributed computing problem. We disagree with Waldo et al. on this.

## Errata

Running list of typos / issues found in the paper:

  * (to be filled in by scribes, if any)
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * (to be filled in by scribes, if any)

