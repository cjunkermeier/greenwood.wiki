Much of my research is associated with differing forms of 2-D carbon allotropes.  Thus, I created the file graphitic.clj which contains functions for creating graphenes, graphenes with adsorbates, carbon nanotubes, and other 1-D and 2-D allotropes of carbon.  With the proliferation of allotropes studied in the scientific literature my routines are nowhere near complete for making any carbon allotrope you want, but it is easy to add a function for a particular 2-D allotrope and then be able to produce 1-D structures.


`(require '[graphitic :as g]`
         `'[greenwood.atomic-structure-output :as out]`
         `'[clojure.string :as cstr])`



`(def ggc (g/biphenylene-carbon "C" "C" 1.485 1.476 1.365))`
`;(def g (porous-graphene "B" "N" "H" 1.421 1.09))`
`(def tube (g/create-rolled-nanotube 4 2 ggc))`
`(spit "/Users/chadjunkermeier/Desktop/greenwood.xyz" (out/write-xyz-string (:mol tube) (:lvs tube)))`

