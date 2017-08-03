Much of my research is associated with differing forms of 2-D carbon allotropes.  Thus, I created the file graphitic.clj which contains functions for creating graphenes, graphenes with adsorbates, nanoribbons, carbon nanotubes, and other 1-D and 2-D allotropes of carbon.  With the proliferation of allotropes studied in the scientific literature my routines are nowhere near complete for making any carbon allotrope you want, but it is easy to add a function for a particular 2-D allotrope and then be able to produce 1-D structures or structures with adsorbates on them.

The functions which create allotropes are designed so that they create a hash-map that contains the lattice vectors and the atomic coordinates.  To show how this works we'll start with creating a primitive unit cell of graphene.  To do this we'll first require the graphitic namespace, and then use the function graphene-primitive-unit-cell.

<pre><code>
(require '[graphitic :as g])

(g/graphene-primitive-unit-cell "C" "C" 2.461)
</code></pre>

First note that when we told Clojure that we needed the functions in the graphitic namespace we also told it that we would be calling them using the shortened namespace identifier "g"-this not only saves on typing, but has other speed and reliability issues as well.  The function accepts three inputs, two atomic species and the lattice constant.  The output ends up looking like this:


<pre><code>
{:mol [#greenwood.basics.atoms{:species "C", :coordinates [1.4208590124756688 0.0 0N], :charge nil, :neigh nil, :angles nil, :name nil, :pos 0} #greenwood.basics.atoms{:species "C", :coordinates [2.841718024951338 0.0 0N], :charge nil, :neigh nil, :angles nil, :name nil, :pos 1}], :lvs [[2.1312885187135033 1.2305 0] [2.1312885187135033 -1.2305 0] [0 0 15]]}
</code></pre>


In the example above we used to carbon atoms to create graphene but we could have easily made boron nitride:

<pre><code>
(g/graphene-primitive-unit-cell "B" "N" 2.461)
</code></pre>


<pre><code>
(def ggc (g/biphenylene-carbon "C" "C" 1.485 1.476 1.365))
(def tube (g/create-rolled-nanotube 4 2 ggc))
(spit "/Users/chadjunkermeier/Desktop/greenwood.xyz" (out/write-xyz-string (:mol tube) (:lvs tube)))
</code></pre>