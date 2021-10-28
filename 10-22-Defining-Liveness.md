__# Discussion for: Bowen Alpern and Fred B. Schneider, "Defining Liveness" (_Information Processing Letters_, 1985)

## Paper overview

The paper provides definitions of the safety property and examples (such as mutual exclusion, deadlock detection, first-come-first-serve, and partial correctness) to support the idea. Later, it gives a formal definition of various liveness properties and provides related examples (such as starvation freedom, termination, and guaranteed service). In addition, the reading also differentiates between liveness, uniform liveness, and absolute liveness and describes how liveness property is a subset of uniform and absolute liveness properties. Finally, the reading demonstrates how “every property is the intersection of a safety property and a liveness property.”

## Discussion questions

### Q0 (warm-up question)

Rewrite the abstract of the paper to get rid of the passive voice! :)

#### Discussion summary for Q0
We propose a formal definition for liveness properties. We argue that this definition captures the intuition that liveness properties stipulate that 'something good' eventually happens during execution. We give topological characterization of safety and liveness. We show every property to be the intersection of a safety property and a liveness property. 


### Q1

*(Contributed by [@nliittsc](https://github.com/nliittsc))*

The definitions of safety and liveness properties in section 2 are given in first-order logic. Can you translate the logical statements into their English equivalents?  For example, the definition of safety might begin:

"P is a safety property if and only if, for all infinite executions sigma, sigma not satisfying P implies that..."

What is the benefit of writing down these properties in pure first-order logic, rather than as a definition stated in English (like you would find in a math textbook)?


Safety definition: (To be filled)

Benefits: (suggested)
The benefit is, first of all, making it easier for writing proofs. Also, if stated in English, it could be a bit ambiguous, whereas, in first-order logic, the definition or intended meaning is more concrete. Another key benefit is that this could be encoded for software. SMT solvers to check the correctness of both logic and syntax.

### Q2

Let F be the set of executions that observe FIFO delivery.  F is a safety property, as we've discussed before in class.  Theorem 1 says that every property is also the intersection of a safety property and a liveness property.  What safety and liveness properties is F the intersection of?

Hint 1: If you're stuck, look at the first part of the proof of theorem 1 (the part before "It remains to show that L is dense" -- you don't need to know any topology to answer this!).  What is L?  Remember that in set theory, negation is complement.

Hint 2: Keep in mind the last sentence of section 4.

#### Discussion summary for Q2

(to be filled in by scribes)

### Q3

A couple of weeks ago, we read Lamport's "Time, Clocks, and the Ordering of Events in a Distributed System", which specifies the following three properties that should hold for a program that solves the distributed mutual exclusion problem:

> (I) A process which has been granted the resource must release it before it can be granted to another process. (II) Different requests for the resource must be granted in the order in which they are made. (III) If every process which is granted the resource eventually releases it, then every request is eventually granted.

For each of these properties, is it a safety property, a liveness property, or a combination of the two?  Explain your group's reasoning.

#### Discussion summary for Q3

(to be filled in by scribes)

(Suggested)
Property I: Safety. "Something bad will not happen"
Property II: Safety. This statement sounds like a FIFO delivery.
Property III: Liveness. A key implication is the word use of "eventually", which matches with the definition of Liveness.

## Errata

Running list of typos / issues found in the paper:

  * (to be filled in by scribes, if any)
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * (to be filled in by scribes, if any)
