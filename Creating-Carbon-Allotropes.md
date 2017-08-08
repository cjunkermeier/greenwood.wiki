Much of my research is associated with differing forms of 2-D carbon allotropes.  Thus, I created the file graphitic.clj which contains functions for creating graphenes, graphenes with adsorbates, nanoribbons, carbon nanotubes, and other 1-D and 2-D allotropes of carbon.  With the proliferation of allotropes studied in the scientific literature my routines are nowhere near complete for making any carbon allotrope you want, but it is easy to add a function for a particular 2-D allotrope and then be able to produce 1-D structures or structures with adsorbates on them.

## Graphene and Boron Nitride

The functions which create allotropes are designed so that they create a hash-map that contains the lattice vectors and the atomic coordinates.  To show how this works we'll start with creating a primitive unit cell of graphene.  To do this we'll first require the graphitic namespace, and then use the function graphene-primitive-unit-cell.

<pre><code>
(require '[graphitic :as g])

(g/graphene-primitive-unit-cell "C" "C" 2.461)
</code></pre>

First note that when we told Clojure that we needed the functions in the graphitic namespace we also told it that we would be calling them using the shortened namespace identifier "g"-this not only saves on typing, but has other speed and reliability issues as well.  The function accepts three inputs, two atomic species and the lattice constant.  The output ends up looking like this:


<pre><code>
{:mol [#greenwood.basics.atoms{:species "C", :coordinates [1.4208590124756688 0.0 0N], :charge nil, :neigh nil, :angles nil, :name nil, :pos 0} #greenwood.basics.atoms{:species "C", :coordinates [2.841718024951338 0.0 0N], :charge nil, :neigh nil, :angles nil, :name nil, :pos 1}], :lvs [[2.1312885187135033 1.2305 0] [2.1312885187135033 -1.2305 0] [0 0 15]]}
</code></pre>

Suppose we now want to make a supercell structure, to do so we'll need to employ the supercell namespace.  Within that namespace there are a number of different types of supercell structures that could be made, but we'll go with one of the simplest ones to make a 2-by-2 graphene supercell.


<pre><code>
(require '[greenwood.supercell :as sc])
(def GRunit (g/graphene-primitive-unit-cell "C" "C" 2.461)) ;define the variable GRunit to hold the graphene unit cell
(def GRsuper (sc/supercell (:mol GRunit) (:lvs GRunit) 2 2 1)) ; GRunit holds graphene supercell
</code></pre>


In the example above we used to carbon atoms to create graphene but we could have easily made boron nitride:

<pre><code>
(def BNunit (g/graphene-primitive-unit-cell "B" "N" 2.558)) 
(def BNsuper (sc/supercell (:mol BNunit) (:lvs BNunit) 2 2 1)) 
</code></pre>

The result of which when written out is
<pre><code>
#greenwood.basics.cell{:lvs [[4.430585965761187 2.558 0] [4.430585965761187 -2.558 0] [0 0 15]], :mol (#greenwood.basics.atoms{:species "B", :coordinates [1.4768619885870624 0.0 0N], :charge nil, :neigh nil, :angles nil, :name nil, :pos 0} #greenwood.basics.atoms{:species "N", :coordinates [2.9537239771741253 0.0 0N], :charge nil, :neigh nil, :angles nil, :name nil, :pos 1} #greenwood.basics.atoms{:species "B", :coordinates [3.692154971467656 -1.279 0N], :charge nil, :neigh nil, :angles nil, :name nil, :pos 2} #greenwood.basics.atoms{:species "N", :coordinates [5.169016960054719 -1.279 0N], :charge nil, :neigh nil, :angles nil, :name nil, :pos 3} #greenwood.basics.atoms{:species "B", :coordinates [3.692154971467656 1.279 0N], :charge nil, :neigh nil, :angles nil, :name nil, :pos 4} #greenwood.basics.atoms{:species "N", :coordinates [5.169016960054719 1.279 0N], :charge nil, :neigh nil, :angles nil, :name nil, :pos 5} #greenwood.basics.atoms{:species "B", :coordinates [5.90744795434825 0.0 0N], :charge nil, :neigh nil, :angles nil, :name nil, :pos 6} #greenwood.basics.atoms{:species "N", :coordinates [7.384309942935312 0.0 0N], :charge nil, :neigh nil, :angles nil, :name nil, :pos 7})}
</code></pre>

We can write the supercell atoms to a .xyz format text file using the following commands:
<pre><code>
(require '[greenwood.atomic-structure-output :as gout])

(spit "/SOMEDIRECTORY/BNsuper.xyz (gout/write-xyz (:mol BNsuper)))
</code></pre>



## Adsorbates on Graphene

Suppose now that we want to add two fluorine atoms to the graphene supercell.  We'll choose to add them such that they are in para positions.

<pre><code>
(require '[greenwood.xyz :as xyz])

(def C4F (g/top-site-adsorption (:mol GRsuper) (xyz/xyz-str->atoms "F 0 0 0") [1 6] 1.44))
</code></pre>

If we spit the C4F structure that we just made into an .xyz file and view it in our favorite molecular viewer we'll find that the F atoms are a distance of 1.44 Å from the C atoms.  We'll also notice that the C atoms are all within a plane.  We can fix this with a little bit of by-hand pre-optimization.

<pre><code>
(require '[greenwood.neighbors :as neigh])
(def C4F-pre-opt (-> (neigh/neighbors C4F 0.1 1.9)
                   (g/pre-optimize-adatom "F" [0 0 0.2])))
</code></pre>

This fluorinated graphene structure based 2-by-2 graphene supercell is great, but many times we are interested in creating a supercell inside a rectangular cuboid periodic box.  To simplify that process we will turn to a different function; make-armchair-graphene-supercell.


Now that we have a C4F structure we can turn it into a larger supercell inside of a rectangular cuboid periodic box.
<pre><code>
(require '[clojure.core.matrix :as cmat])

(def GRarmchair (make-armchair-graphene-supercell "C" "C" "C" "C" 1.42 2 2 false))

(def C4Farmchair (-> (top-site-adsorption (:mol GRarmchair) (xyz-str->atoms "F 0 0 0") [1 4 8 13] 1.42)
                                (neighbors 0.1 1.8)
                                (pre-optimize-adatom  "F" [0 0 0.2])))

(def C4Fsc (supercell C4Farmchair (:lvs GRarmchair) 4 4 1))
</code></pre>


If you use Greenwood to develop structures with adatoms please cite one (or more) of the following publications:
* [Adsorption of NH2 on Graphene in the Presence of Defects and Adsorbates](http://pubs.acs.org/doi/abs/10.1021/jp309419x) 
* [Highly Fluorinated Graphene](https://arxiv.org/abs/1302.6878) 

## Patchwork Structures
Suppose now that we want to create a sheet of fluorinated graphene where some regions are fully fluorinated and some regions have no fluorine adatoms (see ).  We are now going to make a structure that will look something like a checker board when the view is expanded out to several out past the boundaries of the periodic cell.  This will leave us with a structure where the total fluorine coverage will be ~50%.  To do this we will make a periodic supercell of graphene, GRarmchair, but with the approximate atomic distances between carbon atoms in fully fluorinated graphene (the C-C distance comes from ). We'll also build a fully fluorinated graphene supercell.

Side note: The reason that we are using the same C-C bond length for both the graphene and the fluorinated graphene is that otherwise there will be a lattice mismatch when we try to combine them, which we don't want right now. 

<pre><code>
(def GRarmchair (g/make-armchair-graphene-supercell "C" "C" "C" "C" (/ 2.6058 (cmat/sqrt 3)) 2 2 false))
(def CFarmchair (-> (:mol GRarmchair)
                    (g/top-site-adsorption  (xyz/xyz-str->atoms "F 0 0 0") [0 2 4 6 8 10 12 14] 1.42)
                    (g/top-site-adsorption  (xyz/xyz-str->atoms "F 0 0 0") [1 3 5 7 9 11 13 15] -1.42)))

(def CFsc  (sc/supercell CFarmchair (:lvs GRarmchair) 4 4 1))
(def GRsc (sc/supercell (:mol GRarmchair) (:lvs GRarmchair) 4 4 1))
</code></pre>


Because of the way that the function four-square? is defined we need to, at least temporarily, move the supercells so that they are centered on the origin.  To do this we are going to define the function shifted that will move the structures.
                
<pre><code>
(use 'clojure.core.matrix.operators)
(:refer-clojure :exclude [* - + == /])

(defn shifted
  [x]
  (mol/shift (* -0.5 (apply + (drop-last (:lvs x))))  (:mol x)))


(def CF-graphene-checkerboard (-> (sc/patchwork-supercell (shifted CFsc) (shifted GRsc) #(g/four-square? %) 2)
                                   (neigh/neighbors  0.1 1.9)
                                   (g/pre-optimize-adatom "F" [0 0 0.2])))


(require '[greenwood.empirical-data :as ed])

(spit  "/SOMEPATH/CF-graphene-checkerboard.pdb" (gout/write-pdb CF-graphene-checkerboard [(ffirst (:lvs CFsc))  (second (second (:lvs CFsc))) (last (last (:lvs CFsc))) (* 0.5 ed/pi) (* 0.5 ed/pi) (* 0.5 ed/pi)] "P 1"))
</code></pre>


In order to check that the structure that we just made works well, we can expand the supercell, write it out to a pdb file and use our favorite molecular viewer to see that there are no issues at the periodic boundaries.               
<pre><code>
(def patchcheck (sc/supercell CF-graphene-checkerboard (:lvs CFsc) 2 2 1))

(spit  "/SOMEPATH/patchcheck.pdb" (gout/write-pdb (:mol patchcheck) [(ffirst (:lvs patchcheck))  (second (second (:lvs patchcheck))) (last (last (:lvs patchcheck))) (* 0.5 ed/pi) (* 0.5 ed/pi) (* 0.5 ed/pi)] "P 1"))
</code></pre>




If you use Greenwood to develop structures using the function patchwork-supercell please cite one (or more) of the following publications:

* [Engineering graphene mechanical systems](http://pubs.acs.org/doi/abs/10.1021/nl3018059)
* [Structural transformations in chemically modified graphene](http://www.sciencedirect.com/science/article/pii/S0038109812002578)


## Nanoribbons

There are a couple of ways that we can make nanoribbons.  The first, simplest way, is to use either make-armchair-nanoribbon or make-zigzag-nanoribbon.  See if you can tell what the difference is between GNR-one and GNR-two defined below.

<pre><code>
(def GNR-one (g/make-armchair-nanoribbon "C" "C" "C" "C" 1.421 3 2 false))
(def GNR-two (g/make-armchair-nanoribbon "C" "C" "C" "C" 1.421 3 2 true))

(spit  "/SOMEPATH/GNR-one.xyz" (gout/write-xyz (:mol GNR-one)))
(spit  "/SOMEPATH/GNR-two.xyz" (gout/write-xyz (:mol GNR-two)))
</code></pre>

The second way is to follow the steps found in ([PRB v47 p5485](https://journals.aps.org/prb/abstract/10.1103/PhysRevB.47.5485)) to get part way to making a nanotube.

<pre><code>
(def fourtwoGNR (-> (unrolled-nanotube 4 2 GRunit) 
                    (neigh/neighbors 0.1 1.8)
                    (add-H)))
</code></pre>

The above method has the problem that you will likely have to delete the H atoms on the periodic ends of the nanoribbon.  That said, it is a small price to pay for creating nanoribbons that aren't zigzag, armchair, or even based on graphene.  Below is a nanoribbon based on a gamma-graphyne unit cell.

<pre><code>
(def fourtwoGNR (as-> (gamma-graphyne "C" "C" 1.42 1.4 1.22 1) x
                    (unrolled-nanotube 4 2 x) 
                    (neigh/neighbors x 0.1 1.8)
                    (add-H x)))
</code></pre>

## Unit Cells of Other Carbon 2-D Allotropes

There has been a steady increase in the number and type of 2-D carbon allotropes that are discussed in the literature.  We by no means have a complete listing of all of the allotropes that are out there, but we have made it simple to create 1-D and 2-D models using several of the allotropes.  Currently, we have the following motifs:

* alpha-, beta-, and gamma-graphyne (citations: [1](http://pubs.acs.org/doi/abs/10.1021/jp5062804), [2](http://aip.scitation.org/doi/abs/10.1063/1.4818616))

<pre><code>
(g/alpha-graphyne "C" 1.417055  1.4 1.244)
(g/beta-graphyne "C" "C" 1.43 1.4 1.2)
(g/gamma-graphyne "C" "C" 1.42 1.4 1.22 1)
</code></pre>

* biphenylene-carbon (graphenelyne) (citations: [3](http://pubs.acs.org/doi/abs/10.1021/jp211300n),[4](http://pubs.acs.org/doi/abs/10.1021/jp502119y),[5](http://pubs.rsc.org/en/Content/ArticleLanding/2013/TC/c3tc30302k#!divCitation))

<pre><code>
(g/biphenylene-carbon "C" "C" 1.485 1.476 1.365)
(g/biphenylene-carbon "B" "N" 1.485 1.476 1.365)
</code></pre>

* cyclic-3naphthylene (citations: [6](https://benthamopen.com/ABSTRACT/TOOCJ-5-117))

<pre><code>
(g/cyclic-3naphthylene "B" "N" 1.485)
</code></pre>

* foureighteight-archimedean-tile (citations:[6](https://benthamopen.com/ABSTRACT/TOOCJ-5-117))

<pre><code>
(g/foureighteight-archimedean-tile "C" 1.485 1.476)
</code></pre>

* kagome (Trihexagonal tiling) (citations:[7](https://en.wikipedia.org/wiki/Trihexagonal_tiling))
  These may not work as materials.
<pre><code>
(g/simple-kagome "C" 1.421)
(g/kagome "C" 1.42 1.4)
</code></pre>

* triazine-based-graphitic-carbon-nitride

<pre><code>
(g/triazine-based-graphitic-carbon-nitride "N" "C" 1.455)
</code></pre>

* Octafunctionalized-Biphenylenes (citations: [8](http://www.sciencedirect.com/science/article/pii/S0009261414006939),[9](http://pubs.acs.org/doi/abs/10.1021/ja961065y),[10](http://onlinelibrary.wiley.com/doi/10.1002/anie.201309324/full))

<pre><code>
(g/Octafunctionalized-Biphenylenes "B" "N" 1.4995052857142857  1.465623 1.49851875  1.51432575)
(g/Octafunctionalized-Biphenylenes-type2 "C" "C" 1.539807 1.415841  1.394072  1.450921 1.436087 1.441179 1.443518)
</code></pre>

* porous-graphene (citations: [3](http://pubs.acs.org/doi/abs/10.1021/jp211300n))

<pre><code>
(g/porous-graphene "C" "C" "H" 1.421 1.421 1.09 1.09)
(g/porous-graphene "B" "N" "H" 1.506590 1.460214 1.219986 1.047633)
</code></pre>



## Carbon Nanotubes

The simplest way to make a carbon nanotube based on the rolling of a graphene sheet is through the use of the create-nanotube function.  For example we can make a (6,0) zigzag nanotube using the command:

<pre><code>
(g/create-nanotube 6 0 (g/graphene-primitive-unit-cell "C" "C" 2.461))
</code></pre>

We can use the same process on any 2-D material that has the same lattice vectors structure as graphene.  Thus, we could make either of the following tubes using this method
<pre><code>
(g/create-nanotube 6 0 (g/porous-graphene "C" "C" "H" 1.421 1.421 1.09 1.09))
(g/create-nanotube 6 0 (g/biphenylene-carbon "C" "C" 1.485 1.476 1.365))
</code></pre>

<pre><code>
(def ggc (g/biphenylene-carbon "C" "C" 1.485 1.476 1.365))
(def tube (g/create-rolled-nanotube 4 2 ggc))
(spit "/SOMEPATH/Graphenylene_tube4x2.xyz" (out/write-xyz (:mol tube)))
</code></pre>