# Discussion for: Jim Waldo et al., "A Note on Distributed Computing" (1994)

## Paper overview

    TODO: fill in

## Discussion questions

### Q0 (warm-up question)

What do Waldo et al. say are the major differences between local computing and
distributed computing?  Which of these differences do they say is most
fundamental?  Which do they say is least fundamental?

#### Discussion summary for Q0

    TODO: fill in

### Q1

*(Contributed by [@Aditya-1996](https://github.com/Aditya-1996))*

In section 4.3, when discussing partial failure, Waldo et al. write, "Not only
is the failure of the distributed components independent, but there is no common
agent that is able to determine what component has failed and inform the other
components of that failure, no global state that can be examined that allows
determination of exactly what error has occurred."  What exactly is the reason
that a component's failure cannot be detected and communicated in a distributed
system?  Would it be possible to have 'common agents' installed at several
points on a distributed network to ensure that the exact component failure is
picked up?

#### Discussion summary for Q1

The reason that a component's failure cannot be detected and communicated in a
distributed system is that a component could fail in a variety of ways, but,
given it's failure, cannot reliably communicate how exactly it failed. Perfect
failure detection is impossible(?) in a distributed system.

Adding common agents doesn't solve the problem because common agents would
suffer from the same problems as existing agents. Consider the event in which
common agents were added, but also failed. To fix that, more common agents could
be added, but this chain of common agent failure could continue indefinitely.
From which we can likely conclude that common agents doesn't solve the issue at
all.

### Q2

*(Contributed by [@jabowen](https://github.com/jabowen))*

Section 6 of the paper mentions that NFS uses a centralized resource manager,
and because of that could be argued to not be a "genuinely distributed" system.
Do you think that use of a centralized resource manager makes NFS a
non-distributed system?  Why or why not?

#### Discussion summary for Q2

It depends on the location/designation of the centralized resource manager. If
only one node can be the manager, then it's not really a genuine distributed
system due to the system's single point of failure. If the one resource manager
node goes down, then the whole system goes down; total failure. However, if
any node can be elected to become *a* manager, then that gives the system
partial failure, and thus could considered a genuine distributed system.

### Q3

In section 4.3, when discussing the need for distributed applications to handle
concurrent invocations of operations, Waldo et al. write, "One might argue that
a multi-threaded application needs to deal with these same issues. However,
there is a subtle difference. In a multi-threaded application, there is no real
source of indeterminacy of invocations of operations.  The application
programmer has complete control over invocation order when desired. A
distributed system by its nature introduces truly asynchronous operation
invocations."

Based on your experience and intuition, how would you characterize the
differences between shared-memory multi-threaded programming and distributed
programming?  Do you agree with Waldo et al. that "there is no real source of
indeterminacy" in single-machine, shared-memory multi-threaded programming, and
that it is possible for the programmer to have "complete control over invocation
order when desired"?

(Let's assume that "indeterminacy" is a synonym for "nondeterminism", and that
the kind of nondeterminism we are talking about is _schedule nondeterminism_,
that is, nondeterminism in the order in which operations are executed, as
opposed to other kinds of nondeterminism, for instance, the intentional
nondeterminism of a random number generator.)

#### Discussion summary for Q3

The difference between shared-memory, multi-threaded programming, and
distributed programming is that the former is characterized by total failure due
to the fact that all the resources are constrained to one machine. A distributed
system, however, and by extension, distributed programming, is characterized by
partial failure. So even if one resource is taken away, the whole system doesn't
entirely fail.

The statement by Waldo et al. that "there is no real source of indeterminacy" in
a single-machine, shared-memory, multi-threaded programming environment does not
really ring true. While the programmer does have control over the order in which
threads are dispatched to perform certain tasks, it's up to the kernel scheduler
(or whatever scheduler) to determine the order in which those threads run. As a
programmer, there are certain routines to give threads custom priorities, but to
be able to totally order thread operations may not be something an ordinary
programmer can do with their privilege in some system, and if they could, it
wouldn't be a trivial task.

## Errata

Running list of typos / issues found in the paper:

    TODO: check for any errata

## Other

Any interesting points or questions from the group discussion that didn't fit
above:

    TODO: perform perfect recollection of group discussion
