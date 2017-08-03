
`(require '[graphitic :as g]`
         `'[greenwood.atomic-structure-output :as out]`
         `'[clojure.string :as cstr])`



`(def ggc (g/biphenylene-carbon "C" "C" 1.485 1.476 1.365))`
`;(def g (porous-graphene "B" "N" "H" 1.421 1.09))`
`(def tube (g/create-rolled-nanotube 4 2 ggc))`
`(spit "/Users/chadjunkermeier/Desktop/greenwood.xyz" (out/write-xyz-string (:mol tube) (:lvs tube)))`


