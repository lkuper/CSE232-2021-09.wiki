# Discussion for: Kenneth Birman, André Schiper, and Pat Stephenson, "Lightweight Causal and Atomic Group Multicast" (TOCS, 1991)

## Paper overview

(to be filled in by scribes)

## Discussion questions

### Q1

*(Contributed by [@Koda98](https://github.com/Koda98))*

CBCAST ensures causal delivery, while ABCAST ensures totally-ordered delivery *and also* causal delivery.  What would be an example of a scenario where we would want to use ABCAST rather than CBCAST?

#### Discussion summary for Q1

(to be filled in by scribes)

### Q2

*(Contributed by [@gshen42](https://github.com/gshen42))*

The ABCAST protocol is an extension of the CBCAST protocol that orders messages totally.  Lamport also described a mechanism to order events (and hence messages) totally using his logical clock (the "=>" relation in his paper).  How do these two approaches compare to each other?

#### Discussion summary for Q2

(to be filled in by scribes)

### Q3

The CBCAST protocol does the "usual vector clock thing" of merging the received vector clock (VC) with the local VC by taking their *pointwise maximum* whenever a message is delivered, and then updating the local VC to this new, merged value.  This happens in step (3) of the protocol in section 5.1, which says that the local VC is updated "in accordance with the vector time protocol from Section 4.3."  Turning to section 4.3, the pointwise maximum computation happens in step (4) of the protocol described there.

However, as we briefly touched on in class, a small optimization to this protocol is possible, so you don't have to take the pointwise maximum.  What is the optimization, and why is it OK to do in CBCAST?

#### Discussion summary for Q3

(to be filled in by scribes)

## Errata

Running list of typos / issues found in the paper:

  * (to be filled in by scribes, if any)
  
## Other

Any interesting points or questions from the group discussion that didn't fit above:

  * (to be filled in by scribes, if any)
