# Discussion for Felix C. Gärtner, "Fundamentals of Fault-Tolerant Distributed Computing in Asynchronous Environments" (ACM _Computing Surveys_, 1999)

## Paper overview

(to be filled in by scribes)

## Discussion questions

### Q1

*(Contributed by [@gshen42](https://github.com/gshen42))*

Section 2.2 of the paper mentions several fault models.  How do these differ from the fault models we discussed in class?  Can we arrange them in a hierarchy like we did for the ones we discussed in class?

#### Discussion summary for Q1

(to be filled in by scribes)

### Q2

*(Based on questions contributed by several people)*

In section 4 of the paper, Gärtner explains that in _nonmasking_ fault tolerance, safety properties may be violated, but at least liveness properties hold.  (Contrast with masking fault tolerance, in which both safety and liveness hold, and fail-safe fault tolerance, in which only safety holds.)  Gärtner does not seem to be a big fan of nonmasking fault tolerance.  He calls it an "ugly duckling" and writes that "application scenarios for this type of fault tolerance are not readily visible".

Let's suppose that masking fault tolerance is infeasible or impossible, and so nonmasking and fail-safe are the only options.  What are some real-life situations in which you would opt for nonmasking fault tolerance instead of fail-safe?  Conversely, what are some real-life situations in which you definitely _wouldn't_ opt for nonmasking fault tolerance?

#### Discussion summary for Q2

(to be filled in by scribes)

### Q3

Section 7.2 of the paper discusses how it can be difficult to determine whether a global predicate holds in a distributed system. Gärtner writes, "In fact, settings can easily be constructed in which two nodes observe the same computation but arrive at different decisions on whether a global predicate held or not."  Can you come up with such an example?  (If your group has trouble constructing an example on your own, you could try looking at the two papers Gärtner cites to support this point.)

#### Discussion summary for Q3

(to be filled in by scribes)


## Errata

Running list of typos / issues found in the paper:

  * (to be filled in by scribes, if any)
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * (to be filled in by scribes, if any)
