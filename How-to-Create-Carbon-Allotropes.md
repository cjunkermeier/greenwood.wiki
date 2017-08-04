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

(def C4F (g/top-site-adsorption (:mol GRsuper) (xyz/xyz-str->atoms "F 0 0 0") [1 5] 1.44))
</code></pre>










## Nanoribbons






## Graphenylene Tubes

<pre><code>
(def ggc (g/biphenylene-carbon "C" "C" 1.485 1.476 1.365))
(def tube (g/create-rolled-nanotube 4 2 ggc))
(spit "/Users/chadjunkermeier/Desktop/greenwood.xyz" (out/write-xyz-string (:mol tube) (:lvs tube)))
</code></pre>