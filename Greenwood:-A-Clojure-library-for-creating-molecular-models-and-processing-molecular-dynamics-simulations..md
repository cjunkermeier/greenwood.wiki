 ## Introduction and Background

The genesis of **Greenwood** started with a Fortran 90/95 code, xyzSTATS, that I wrote as part of a [PhD dissertation](http://scholarsarchive.byu.edu/etd/85/).  I had put a bit of thought in how to design xyzSTATS, but I quickly found that Fortran95 was not a nimble enough language to allow for quick modifications to the code that enables the one-off types of analysis that I and my coworkers often needed to perform.  Clojure fits many of the requirements I had for a language that would allow the creation of an analysis package that could be easily manipulated to produce the analysis routines needed.   

**Greenwood**, and versions of the code that were produced before it was uploaded to Github, was used to perform  data analysis in a number of papers to date.  These papers include:

* [Adsorption of NH2 on Graphene in the Presence of Defects and Adsorbates](http://pubs.acs.org/doi/abs/10.1021/jp309419x) 
* [Highly Fluorinated Graphene](https://arxiv.org/abs/1302.6878) 
* [Properties of Fluorinated Graphene Films](http://pubs.acs.org/doi/abs/10.1021/nl101437p) 
* [Engineering graphene mechanical systems](http://pubs.acs.org/doi/abs/10.1021/nl3018059)
* [Structural transformations in chemically modified graphene](http://www.sciencedirect.com/science/article/pii/S0038109812002578)
* [Chemical gradients on graphene to drive droplet motion](http://pubs.acs.org/doi/abs/10.1021/nn304267b)
* [Fullerenes generated from porous structures](http://pubs.rsc.org/-/content/articlelanding/2014/cp/c4cp03529a/unauth#!divAbstract)
* [Tunable Adsorbate-Adsorbate Interactions on Graphene](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.111.115502)

A recent article that heavily used Greenwood is:
* [Ground state determination and band gaps of bilayers of graphenylenes and octafunctionalized-biphenylenes](https://www.sciencedirect.com/science/article/pii/S0927025619301879?via%3Dihub)

In the following pages, I will give some examples of how **Greenwood** may be used to create molecular models and perform analysis of molecular dynamics results.

* [How to create a box of 35 DCAH molecules at a density of 0.25 g/ml](https://github.com/cjunkermeier/greenwood/wiki/How-to-create-a-box-of-35-DCAH-molecules-at-a-density-of-0.25-g-per-ml.)
* [Creating Carbon Allotropes](https://github.com/cjunkermeier/greenwood/wiki/Creating-Carbon-Allotropes)