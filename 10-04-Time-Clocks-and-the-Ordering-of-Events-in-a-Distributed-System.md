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

**Group 7 Notes:**
Our group came up with the following titles:
- Why do we need ordering?
- Using ordering to solve the mutual exclusion problem
- Algorithm

**Group 10 Notes (scribe originally from group 6)**
- clock condition
- Distributed Algorithm (the main logic) 
- Mutual Exclusion
- Statement Machines

**Group 4 Notes: **
- Clock Conditions
- Total vs Partial Ordering
- Mutual Exclusion
- State Machine
- Shortcomings of Logical Clocks

### Q1

This paper defines the happens-before relation on *events*, which is the same definition of happens-before that we talked about in class.  However, one can also define a happens-before relation on *messages*.  There's a clue about this in the paper ("we identify a message with the event of sending it"), but not a complete definition.  How could one define a happens-before relation on messages?  (Hint: There should be three parts to the definition, just like for events.)

#### Discussion summary for Q1

(to be filled in by scribes)

**Group 5 Notes**
We came up with the following rules:
1. On a process P, if a message M1 is sent before M2, M1 -> M2.
2. On a process P, if a message M1 is received before P sends M2, M1 -> M2.
3. If M1 -> M2 and M2 -> M3, then M1 -> M3.

**Group 7 notes:**
We started by breaking down send and receive messages into events themselves which then follow
the rules setup for the 'happened before' relationship. However, during the class discussion we 
agreed on similar rules to what group 5 posted.

**Group 10 Notes**
The rules we have are more generic, but they share similar logic as what has been discussed in class:
1. A send-receive pair
2. Time counts = Receive time - send time + delay
3. Current msg start time must happen after the previous msg end time

**Group 4 Notes**
1. For a given process P, if a message M1 is sent before M2, then M1 -> M2 (or) send(M1) -> send(M2).
2. For a given process P, if a message M1 is received before Message M2 is sent, then M1 -> M2.
3. If Message M1 is sent before Message M2 (M1 -> M2) and Message M2 is sent before Message M3 (M2 -> M3), then M1 -> M3.


### Q2

*(Contributed by [@Donnie-Stewart](https://github.com/Donnie-Stewart))*

The first paper reading in this class by Waldo et al. covered several fundamental differences between local and distributed systems. Which of these differences were also highlighted in this paper and accounted for in Lamport's proposed algorithms (for logical clocks, mutual exclusion, etc.)? Which were left out? How do the problems that were left out affect how Lamport's proposals can be implemented in practice?

#### Discussion summary for Q2

(to be filled in by scribes)

**Group 5 Notes**
We thought that Lamport didn't really consider partial failure or shared memory, but definitely addressed latency and concurrency. As for why he left out partial failure or shared memory, this was more of a theory paper which aimed to present one solution to solving latency and concurrency. It doesn't pretend to have a solution to partial failure, as that's simply not the point of the paper. The idea instead is that one could use Lamport's logical clocks along with some other solution for partial failure and come up with a better overall system. As for shared memory, that was a concern that we think was especially applicable to people interested in developing real world applications, especially object oriented ones, like Waldo et al.

**Group 7 notes**
We discussed that partial failure is completely ignored in the algorithm even though a partial failure in the system would result in
a catastrophic failure of the algorithm. In our opinion, even memory access and latency aren't really considered. To us, it appears that  the consideration offered to latency is that it is not included as a possibilty and memory access isn't really even a part of the algorithm at all. Concurrency however is touched on due to the definiton of the 'happens before' operation. 
We feel that the largest part left out that would impact the algorithm would be failure as the algorithm falls apart in the event of failure. Perhaps (in context of the mutual exclusion problem) with an additional step that grants a resource to a process that requests it if it's the first one in the queue or if no other request has been received and or is in queue, this could be worked around. 

**Group 10 Notes**
We also thought the partial failure is not addressed algorithmically, and mutual exclusion will simply no longer work if encounter failures. This looks more like a total failure to us. Lamport also ignores the Memory access part, but put more focus on concurrency issue happening in the mutual exclusion part.

**Group 4 Notes**
During our discussion, we agreed that Partial Failure and Shared Memory is not talked about by Lamport. The paper discusses about Latency and Concurrency implicitly while discussing about Partial Ordering, existence of multiple processes and ways to achieve serialization. We felt that a section dedicated to dealing with Partial Failure could help as the algorithms mentioned in the paper are indeed susceptible to failure and in cause a failure occurs, it could lead to entire collapse of the system.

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

**Group 7 Notes**
In the discussions in group 7 we concluded that perhaps the order in which the paper is structured is what leads the average reader away from what Lamport claims to be the point of the paper. Lamport does not help the cause by not including the 'state machines' in the summary, introduction or the title. We feel that since the concept of logical clocks is introduced and then a problem which could potentially be solved using the logical clocks is introduced, it may be that the reader infers that the purpose of introducing the concept was to solve the problem. However, this was not the author's intent. The problem was simply introduced as an example of one which could be solved (although not ideally and not perfectly) using the concept of logical clocks.

**Group 10 Notes**
We also agree what Group 5 has said, and we think the way he explains everything is showing the state machine and mutex as an entire application, so the focus of the paper is shifted because of that.

**Group 4 Notes**
Our group had similar views to that of Group 5 and 7 as we felt that the focus was not on State Machines as they were not even mentioned in the abstract. The paper felt like it more concerned with explaining the working of Logical Clocks and how it solves problems and Mutual Exclusion and State Machine were just the applications of logical clocks. In fact, in one of his talks, Lamport himself says that some people though that the main idea of the paper was to discuss about partial ordering and some people though that the paper was about distributed mutual exclusion, but almost nobody thought that it was about state machines. 
Link to Lamport's talk: https://www.youtube.com/watch?v=nfRouGH0oMg

## Errata

Running list of typos / issues found in the paper:

  * (to be filled in by scribes, if any)
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * (to be filled in by scribes, if any)