
(require '[greenwood.xyz :as xyz] '[greenwood.atomic-structure-output :as out])
(require '[greenwood.mol :as gmol])
(require '[greenwood.math :as gmath])
(require '[greenwood.supercell :as gsc])
(require '[graphitic :as g])
(require '[clojure.string :as cstr])
(require '[greenwood.empirical-data :as ged])
(use 'reaxff)


(def ggc (g/biphenylene-carbon "C" "C" 1.485 1.476 1.365))
;(def g (porous-graphene "B" "N" "H" 1.421 1.09))
(def tube (g/create-rolled-nanotube 4 2 ggc))
(spit "/Users/chadjunkermeier/Desktop/greenwood.xyz" (out/write-xyz-string (:mol tube) (:lvs tube)))



