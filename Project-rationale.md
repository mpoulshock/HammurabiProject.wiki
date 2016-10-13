### Motivation

There are **millions of pages of law** - constitutions, statutes, regulations, case law, and interpretive decisions - with which Americans are expected to comply.  This mass of material is logically complicated, difficult to contextualize, and based on an inaccessible vocabulary.  Aside from the ethical issues caused by this complexity, it is grossly inefficient as an information system.  The capital required for someone to understand a legal right or obligation is a wasted resource that creates drag on individual, corporate, and social progress.

Though not often thought of this way, **law is inherently computational**.  It is a set of algorithms that prescribe how various computations are to be carried out.  What is my standard (tax) deduction?  Am I eligible for family and medical leave?  On what day did I become liable for unemployment taxes?  Determinations such as these are like mathematical functions: given various inputs, they produce corresponding outputs.  

This is not to say that the law is entirely mechanical.  It's not.  It's rife with vagueness, ambiguity, and inconsistency.  However, a large part of what makes the law inaccessible is its logical complexity: the way different facts and concepts relate to each other.  And this aspect of law can (and has) been represented computationally.

The Hammurabi Project provides a vehicle for representing portions of the law in an **executable format**, so that the process of logical inference can be offloaded from human to machine.  Once executable, it can be embedded into our computing infrastructure where it can drive other applications.

### Uses

Hammurabi is very much an experimental project: an attempt to see what's possible, and not necessarily something that's ready for consumption by an external information system.

Nonetheless, here are some ideas about **how Hammurabi might someday be used**:

* As the back end of a system that dynamically interviews users to help them answer basic legal questions.
* As the logic engine of a web service API that helps other computer systems process data about specific transactions.
* As a business logic component of an enterprise IT system, to help keep that organization in compliance with the law.
* As a way for government agencies to publish authoritative, machine-executable versions of the law.
* As the core reasoning module of consumer legal apps.
* To drive policy simulations as a way of experimenting with the effects of hypothetical legal rules.
