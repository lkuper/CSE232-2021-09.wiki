# Discussion for: Leslie Lamport, "Time, Clocks, and the Ordering of Events in a Distributed System" (CACM 1978)

## Paper overview

(to be filled in by scribes)

## Discussion questions

### Q0 (warm-up question)

This paper has a section called "Ordering the Events Totally" that contains several distinct ideas.  If you were to insert a couple more subsection headings to make the paper easier to digest, what would those headings be?

#### Discussion summary for Q0

(to be filled in by scribes)

**Group 5 Notes:**
Some ideas we had for subsection headings are:
- Creating a Total Ordering
- Resolving Mutual Exclusion with Logical Clocks
- Implementing State Machines with Logical Clocks
- Shortcomings of Logical Clocks

**Group 10 Notes (scribe originally from group 6)**
- clock condition
- Distributed Algorithm (the main logic) 
- Mutual Exclusion
- Statement Machines

### Q1

This paper defines the happens-before relation on *events*, which is the same definition of happens-before that we talked about in class.  However, one can also define a happens-before relation on *messages*.  There's a clue about this in the paper ("we identify a message with the event of sending it"), but not a complete definition.  How could one define a happens-before relation on messages?  (Hint: There should be three parts to the definition, just like for events.)

#### Discussion summary for Q1

(to be filled in by scribes)

**Group 5 Notes**
We came up with the following rules:
1. On a process P, if a message M1 is sent before M2, M1 -> M2.
2. On a process P, if a message M1 is received before P sends M2, M1 -> M2.
3. If M1 -> M2 and M2 -> M3, then M1 -> M3.

**Group 10 Notes**
The rules we have are more generic, but they share similar logic as what has been discussed in class:
1. A send-receive pair
2. Time counts = Receive time - send time + delay
3. Current msg start time must happen after the previous msg end time


### Q2

*(Contributed by [@Donnie-Stewart](https://github.com/Donnie-Stewart))*

The first paper reading in this class by Waldo et al. covered several fundamental differences between local and distributed systems. Which of these differences were also highlighted in this paper and accounted for in Lamport's proposed algorithms (for logical clocks, mutual exclusion, etc.)? Which were left out? How do the problems that were left out affect how Lamport's proposals can be implemented in practice?

#### Discussion summary for Q2

(to be filled in by scribes)

**Group 5 Notes**
We thought that Lamport didn't really consider partial failure or shared memory, but definitely addressed latency and concurrency. As for why he left out partial failure or shared memory, this was more of a theory paper which aimed to present one solution to solving latency and concurrency. It doesn't pretend to have a solution to partial failure, as that's simply not the point of the paper. The idea instead is that one could use Lamport's logical clocks along with some other solution for partial failure and come up with a better overall system. As for shared memory, that was a concern that we think was especially applicable to people interested in developing real world applications, especially object oriented ones, like Waldo et al.

**Group 10 Notes**
We also thought the partial failure is not addressed algorithmically, and mutual exclusion will simply no longer work if encounter failures. This looks more like a total failure to us. Lamport also ignores the Memory access part, but put more focus on concurrency issue happening in the mutual exclusion part.

### Q3

Decades after this paper was published, Lamport [wrote](http://lamport.azurewebsites.net/pubs/pubs.html#time-clocks):

> So, I wrote this paper, which is about how to implement an arbitrary distributed state machine.  As an illustration, I used the simplest example of a distributed system I could think of--a distributed mutual exclusion algorithm. 
> 
> This is my most often cited paper.  Many computer scientists claim to have read it.  But I have rarely encountered anyone who was aware that the paper said anything about state machines.  People seem to think that it is about either the causality relation on events in a distributed system, or the distributed mutual exclusion problem.  People have insisted that there is nothing about state machines in the paper.  I've even had to go back and reread it to convince myself that I really did remember what I had written.

My experience matches Lamport's: the stuff about state machines is not the part of the paper that most people who have read it seem to remember!  Why do you think it is that what Lamport said was the essential idea in this paper is not actually what most readers remember about it?

(You can [read the rest of Lamport's commentary if you like](http://lamport.azurewebsites.net/pubs/pubs.html#time-clocks), but it's not necessary to answer this question.)

#### Discussion summary for Q3

(to be filled in by scribes)

**Group 5 Notes**
We think this is primarily because he doesn't highlight the state machine content in the abstract or give it a very front facing role in the paper. Furthermore, in our opinion it seems like the Lamport clocks were simply a more useful idea than the state machine ideas, even if Lamport thought differently.

**Group 10 Notes**
We also agree what Group 5 has said, and we think the way he explains everything is showing the state machine and mutex as an entire application, so the focus of the paper is shifted because of that.
## Errata

Running list of typos / issues found in the paper:

  * (to be filled in by scribes, if any)
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * (to be filled in by scribes, if any)