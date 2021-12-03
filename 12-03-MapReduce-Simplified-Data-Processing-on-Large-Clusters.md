# Discussion for: Jeffrey Dean and Sanjay Ghemawat, "MapReduce: Simplified Data Processing on Large Clusters" (OSDI 2004)

## Paper overview

(to be filled in by scribes)

## Discussion questions

### Q1

*(Inspired by questions asked by multiple people)*

Section 3.3 of the paper discusses how MapReduce handles crash faults.  When discussing master failure, the authors claim that "given that there is only a single master, its failure is unlikely".  Why does this make sense?  Doesn't it contradict what we've said about fault tolerance up until now in the course?

#### Discussion summary for Q1

(to be filled in by scribes)

### Q2

*(Contributed by [@nileshnegi](https://github.com/nileshnegi))*

Section 4.3 of the paper says that use of a combiner function "significantly speeds up certain
classes of MapReduce operations".  What are some examples of applications that would benefit from executing combine operations locally on the map workers in MapReduce?

#### Discussion summary for Q2

(to be filled in by scribes)

### Q3

Sorting with MapReduce seems to require very little code.  The paper explains that a MapReduce sort implementation was able to beat a well-known benchmark for sorting a terabyte of data, using a very short map function and a reduce function that is merely the identity function.  How is this possible, and by what mechanism in MapReduce does the sorting actually get done?

#### Discussion summary for Q3

(to be filled in by scribes)

### Bonus question

What was your favorite paper we read this quarter?  What was your least favorite?  Discuss with your group.

## Errata

Running list of typos / issues found in the paper:

  * (to be filled in by scribes, if any)
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * (to be filled in by scribes, if any)
