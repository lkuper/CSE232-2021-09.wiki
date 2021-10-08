# Discussion for: Reinhard Schwarz and Friedemann Mattern, "Detecting Causal Relationships in Distributed Computations: In Search of the Holy Grail" (_Distributed Computing_, 1994)

## Paper overview

(to be filled in by scribes)

## Discussion questions

### Q1

*(Contributed by [@reeselevine](https://github.com/reeselevine))*

In Figure 1 of the paper, events `e_12` and `e_13` are message sends, while `e_21` and `e_22` are message receives. Notice that from the perspective of `P_2`, the messages were received (and possibly delivered) in an opposite order than they were sent. While in class we talked about how to implement FIFO delivery and causal delivery, are there scenarios where we might want to allow messages to be delivered out of order like this?

#### Discussion summary for Q1

(to be filled in by scribes)

### Q2

*(Contributed by [@sukeswan](https://github.com/sukeswan))*

The last paragraph of section 3 states that Lamport time cannot prove events are causally related and that this is quite important for the analysis of distributed systems. If a distributed system is running thousands of processes, it can become expensive to keep track of large vectors. Is the overhead of vector clocks worth it? Or are Lamport clocks sufficient? Do the benefits of characterizing causality outweigh the costs?

#### Discussion summary for Q2

(to be filled in by scribes)

### Q3

Section 1.2 of the paper says: 

> the notion of consistency in distributed systems is basically an issue of correctly reflecting causality.

Here, Schwarz and Mattern are using the word "consistency" to refer to the notion of _consistent global snapshots_, which we will discuss soon.  Unfortunately, "consistency" is a very overloaded term in distributed systems.  I can think of at least three or four ways in which the word "consistency" is used, and only some of them have to do with causality.

With your group, brainstorm ways in which you've heard the term "consistency" used in discussions of distributed systems, and what it means in those contexts (or, if you're not sure, what you *think* it  might mean).  Afterward, as a group, we'll try to sort out and nail down several distinct meanings.

#### Discussion summary for Q3

(to be filled in by scribes)

## Errata

Running list of typos / issues found in the paper:

  * (to be filled in by scribes, if any)
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * (to be filled in by scribes, if any)
