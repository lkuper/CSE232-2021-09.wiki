# Discussion for: Jeffrey Dean and Sanjay Ghemawat, "MapReduce: Simplified Data Processing on Large Clusters" (OSDI 2004)

## Paper overview

This paper outlines the internals of the Map and Reduce programming model meant to process large datasets. The report addresses the problem of building applications that tackle large datasets, typically those that require some form of processing to gain insights. The paper's essential contribution is the development of a simple interface(MapReduce library) that allows for automatic parallelization and distribution of large-scale computations. The computations run on regular/commodity PC appliances. 
## Discussion questions

### Q1

*(Inspired by questions asked by multiple people)*

Section 3.3 of the paper discusses how MapReduce handles crash faults.  When discussing master failure, the authors claim that "given that there is only a single master, its failure is unlikely".  Why does this make sense?  Doesn't it contradict what we've said about fault tolerance up until now in the course?

#### Discussion summary for Q1

One way of looking at this statement is from a simple probability perspective -- if we assume each node has the same low rate of failure, since there is only a single master the chance of of master failure at any given time is low. However for the worker nodes, since there are many, the chance of failure of at least one node at any given time is much greater.  

As there is nothing about MapReduce that is decentralized, we do not need to worry about redundancy for the master and can avoid the associated complexity with choosing one amongst multiple nodes like we see in Paxos.

### Q2

*(Contributed by [@nileshnegi](https://github.com/nileshnegi))*

Section 4.3 of the paper says that use of a combiner function "significantly speeds up certain
classes of MapReduce operations".  What are some examples of applications that would benefit from executing combine operations locally on the map workers in MapReduce?

#### Discussion summary for Q2

Combiner functions are local executions of the user-defined Reduce functions at the Map nodes before the Shuffle. So, they can only be executed for Reduce functions that are associative and commutative. 
Examples include:
Counting the number of words in documents
Removing duplicate occurrences of words in documents
Finding the maximum or minimum in a large list of numbers

An example of a Reduce function that cannot be applied as Combiner is the average of elements, i.e., sum of all elements, divided by the total no. of elements.
With the Combiner, if the first Map worker computes the average of $1, 2, 3$ =>$ $average = (1+2+3)/3 = 2$$, while the second Map worker computes the average of $4, 5$ => $$average = (4+5)/2 = 4.5$$, which will result in intermediate results $2$ and $4.5$ at the Reduce worker => $$final average = (2+4.5)/2 = 3.25$$.
But if there is no Combiner stage, the final average would be $$(1+2+3+4+5)/5 = 3$$, which is not equal to $3.25$.

### Q3

Sorting with MapReduce seems to require very little code.  The paper explains that a MapReduce sort implementation was able to beat a well-known benchmark for sorting a terabyte of data, using a very short map function and a reduce function that is merely the identity function.  How is this possible, and by what mechanism in MapReduce does the sorting actually get done?

#### Discussion summary for Q3

A crucial point in Google’s implementation of the TeraSort benchmark is the Map function that “extracts a 10-byte sorting key from a text line” and the Shuffle function that “has built-in knowledge of the distribution of keys”, which it uses to order and sort the intermediate key-value pairs.


Running list of typos / issues found in the paper:

  * N/A

## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * (to be filled in by scribes, if any)
