# Greenwood
A [Clojure](https://clojure.org) library for creating molecular models and processing molecular dynamics simulations.

 ## Introduction and Background

**Greenwood** is a Clojure library for creating molecular models and processing molecular dynamics simulations.  The genesis of this project started with a Fortran 90/95 code xyzSTATS that I wrote as part of a [PhD dissertation](http://scholarsarchive.byu.edu/etd/85/).  I had put a bit of thought in how to design xyzSTATS, but I quickly found that Fortran was not a nimble enough language to allow for quick modifications to the code that enables the one-off types of analysis that I and my coworkers often needed to perform.  Clojure fits many of the requirements I had for a language that would allow the creation of an analysis package that could be easily manipulated to produce the analysis routines needed.   