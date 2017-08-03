The following example comes from the paper ["ReaxFF molecular dynamics simulations of intermediate species in dicyanamide anion and nitric acid hypergolic combustion"](http://iopscience.iop.org/article/10.1088/0965-0393/23/7/074007) which used a pre-release version of Greenwood. The code given here is updated to work with the current version Greenwood.

First load the needed name spaces.
<pre><code>
(require '[greenwood.solution :as gsol])
(require '[greenwood.xyz :as gxyz])
(require '[greenwood.atomic-structure-output :as gout])
(require '[clojure.string :as cstr])
(require '[greenwood.utils :as gutils])
</code></pre>

The function xyz-str->atoms-readable is one of several methods available in greenwood.xyz for inputting atomic coordinates.
<pre><code>
(def DCAH (gxyz/xyz-str->atoms-readable "N   12.32170  13.00473  11.78595
C   13.29902  13.45354  12.74665
N   14.10215  13.81901  13.53892
C   11.73234  11.80858  12.05561
N   11.18361  10.64494  12.34951
H   10.63120   9.81316  12.43579"))
</code></pre>

The vector of 3-tupes, lvs defines a cube that is 25 Å on a side.   The function solution from the greenwood.solution namespace places 35 DCAH molecules, each with a random, non-overlapping position and random orientation.  The write-xyz function from the greenwood.atomic-structure-output namespace creates a string that is written to the the file /somepath/DCAH-gas.xyz.

<pre><code>
(def DCAHlvs [[25 0 0] [0 25 0] [0 0 25]]) ; define a set of lattice vectors
(def gas-phase-single-component-DCAH (gsol/solution [] DCAHlvs [0 0 0] 35 DCAH)) ; create a box of 35 DCAH molecules
(spit "/somepath/DCAH-gas.xyz" (gout/write-xyz gas-phase-single-component-DCAH))  ;output the results into a xyz file
</code></pre>

This paper used the reactive force field package ReaxFF, so let's output the file into a format that can be used by ReaxFF.  While ReaxFF can use several different geometry input formats the ones that are used most often by the [van Duin group](https://www.mri.psu.edu/materials-computation-center/methods/reaxff-method) are the [BIOGRF and XTLGRF record formats](http://wag.caltech.edu/home/duin/reax_um.pdf).  Included in the **Greenwood** repository is a file that has a few functions for working with ReaxFF inputs and outputs (I mainly use it for creating geo files). To use this code the user will have to load the namespace:

<pre><code>
(use 'reaxff)
</code></pre>


XTLGRF records use keywords to specify a large number of geometry and run time options.  As such, I have found it more convenient to create a new function to output the records each time I start a new project.  Thus, in this case I am going to create the function write-XTLGRF which creates a vector of strings and uses the clojure.string/join function to concatenate them into the XTLGRF format that can be read by ReaxFF (as well as Cerius2, Jaguar). 

<pre><code>
(defn write-XTLGRF
"This function takes two inputs, mol and v.  mol is a vector of atoms in 
 the system and v is the length of the side of a cubic box."
[mol v]
(cstr/join "\n"
["XTLGRF 200"  ;Keyword specifying the start of a new periodic record
"DESCRP DCAHgas" ;Keyword and value to name the record DCAHgas
(write-crystx v v v 90.00 90.00 90.00)  ;specifies the periodic box the system is in
(write-reac-HETATM mol) ; specifies the positions of all of the atoms in the system
"END"]))  ;signifies the end of the record
</code></pre>

Using the function write-XTLGRF that we just defined we can now write out the box of 35 DCAH atoms.
<pre><code>
(spit "/somepath/DCAH-gas.geo" (write-XTLGRF gas-phase-single-component-DCAH 25.0))  ;output the XTLGRF record into a file
</code></pre>


We'll now check to make sure that our system of DCAH molecules has the density of 0.25 g/ml
<pre><code>
(gsol/sol-density DCAH-lvs [] gas-phase-single-component-DCAH)
</code></pre>


