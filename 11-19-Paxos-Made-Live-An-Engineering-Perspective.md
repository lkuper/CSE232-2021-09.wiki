# Discussion for: Tushar Chandra, Robert Griesemer, and Joshua Redstone, “Paxos Made Live: An Engineering Perspective” (invited talk, PODC 2007)

## Paper overview

(to be filled in by scribes)

## Discussion questions

### Q1

In section 4, the authors use slightly different terminology from "Paxos Made Simple" to overview the Paxos algorithm. How can we map these concepts to the terminology in "Paxos Made Simple"?

#### Discussion summary for Q1

(to be filled in by scribes)

### Q2

Section 6.2 of the paper describes a "database consistency check" and various "inconsistency incidents" that have occurred.  Since Paxos supposedly provides strongly consistent replication, what's going on here?

#### Discussion summary for Q2

(to be filled in by scribes)

### Q3

*(Contributed by [@rahula00](https://github.com/rahula00))* 

The developers of Chubby (which uses Paxos) decided to build their own compiler that translates state machine specifications to C++ for the purpose of allowing “a full algorithm [to be] rendered on single screen” and “log state transitions and measure mode coverage to assist in debugging and testing.” Are these benefits enough to outweigh the extra complexity of having to develop a custom compiler vs. writing code directly in C++? What other drawbacks does this approach have?

#### Discussion summary for Q3

(to be filled in by scribes)

### Q4

*(Contributed by [@nliittsc](https://github.com/nliittsc))*

In the closing paragraphs of the paper, the Google team points out that the Fault-Tolerance community has not bridged the gap between the theory and practice of building fault-tolerant distributed systems, due to a lack of tooling. They contrast this with the Compiler community, which has created a vast amount of tooling to help with the implementation of compilers, and distilled its theory to a level of being taught to undergraduates. Based on your experience reading the papers in this course so far, why do you think this gap has been difficult to bridge? In particular, consider the parsing tool *yacc*. What would be an analogous tool for a concept in distributed systems?

#### Discussion summary for Q4

(to be filled in by scribes)

## Errata

Running list of typos / issues found in the paper:

  * (to be filled in by scribes, if any)
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * (to be filled in by scribes, if any)
