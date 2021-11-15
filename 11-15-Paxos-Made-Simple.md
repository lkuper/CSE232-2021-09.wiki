# Discussion for: Leslie Lamport, "Paxos Made Simple" (2001)

## Paper overview

(to be filled in by scribes)

## Discussion questions

### Q1

Take a few minutes (no more than two or three) to skim through [the original Paxos paper](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf) that predated "Paxos Made Simple".  Why do you think this paper was considered so hard to understand that it warranted a simpler rewrite?

#### Discussion summary for Q1

(to be filled in by scribes)

### Q2

*(Contributed by [@aakash-mishra](https://github.com/aakash-mishra))*

By having acceptors respond with a promise that contains “extra information” about the proposal they have already accepted, other proposers are limited in what values they can propose in their accept messages. This *seems* like it ought to be enough to guarantee termination.  Why, then, does the paper say that a distinguished proposer (leader) should be elected to guarantee termination?

#### Discussion summary for Q2

(to be filled in by scribes)

### Q3

*(Contributed by [@reeselevine](https://github.com/reeselevine))*

In order to guarantee correctness, Paxos requires each proposer to issue unique proposal numbers. The paper says that this can be done by having each proposer choose from a disjoint set of proposal numbers. In practice, how can we ensure that each proposer chooses a unique number? 

#### Discussion summary for Q3

(to be filled in by scribes)

## Errata

Running list of typos / issues found in the paper:

  * (to be filled in by scribes, if any)
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * (to be filled in by scribes, if any)
