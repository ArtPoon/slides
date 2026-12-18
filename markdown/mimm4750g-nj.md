# MBI 4750G
## Distance-based trees
<img src="https://imgs.xkcd.com/comics/herpetology.png"/>

---

# What is a phylogeny?

* A tree-based hypothesis about how populations are related by common ancestors.
* Each population (species/infection) is represented by a tip of the tree.
* Connected by branches to common ancestors (nodes).

<img width="400px" src="/img/phylogeny-crop.png"/>

---

# Nodes

* A node represents a common ancestor of one or more descendants.
  * If a node has two descendants, then it is a *binary* or *bifurcating* node.
* A node with more than two descendants is a *polytomy* (not a dichotomy).
  * A polytomy is *soft* if there is not enough data to resolve it into binary nodes (*i.e.*, is A more related to B or to C?).
  * Otherwise it is *hard* polytomy (a true simultaneous split).

---

# Branches

* A branch connects a descendant node to its immediate ancestral node.
  * A <u>terminal</u> branch ends at a tip (observed).
  * An <u>internal</u> branch connects unobserved ancestors.
* The length of a branch *may* represent:
  * genetic distance
  * elapsed time
  * nothing at all (unscaled trees)

---

# Distance-based methods

* Building a tree can be viewed as a clustering problem!
* We've already talked about:
  * how to calculate genetic distances between pairs of sequences
  * how to use these distances to cluster sequences that are highly similar
* Agglomerative (hierarchical) clustering means we group the most similar pair of sequences and progress from there.

---

# UPGMA

* Unweighted Pair Group Method with Arithmetic mean
* Every sequence starts out as a cluster of one ($n_{\scriptsize X}=1$).
   1. Join clusters $X$, $Y$ with the shortest mean distance:
   `$$d(X,Y)=\sum_{x\in X} \sum_{y\in Y} d(x,y) / (n_X n_Y)$$`
   2. Replace $X$ and $Y$ with cluster $X\cup Y$ and determine its distance every other cluster:
   `$$d(X\cup Y, Z) = \frac{n_{\scriptsize X} d(X,Z) + n_{\scriptsize Y} d(Y,Z)} {n_{\scriptsize X} + n_{\scriptsize Y}}$$`
   3. Go to step 1 until only one cluster remains (the root).

---

### UPGMA
An example from Nei's (1987) *Molecular Evolutionary Genetics*:

<div style="display: flex; align-items: center; justify-content: space-around; font-weight: 500; font-size: 18pt;">
  <div style="flex: 1;">
    <table>
      <thead>
      <tr><th></th><th>H</th><th>C</th><th>G</th><th>O</th></tr>
      </thead>
      <tbody>
      <tr><td>H</td><td>0</td><td>8.8</td><td>10.3</td><td>16.0</td></tr>
      <tr><td>C</td><td>8.8</td><td>0</td><td>10.6</td><td>17.0</td></tr>
      <tr><td>G</td><td>10.3</td><td>10.6</td><td>0</td><td>16.6</td></tr>
      <tr><td>O</td><td>16.0</td><td>17.0</td><td>16.6</td><td>0</td></tr>
      </tbody>
    </table>
    <ol>
    <li>Shortest distance is $d(H,C)=8.8$.<br/>
    Branch length from H or C to HC is $8.8/2=4.4$</li>
    <li>Update distances:<br/>
    $d(HC,G) = \frac{10.3+10.6}{1+1}\approx 10.4$ <br/>
    $d(HC,O) = \frac{16+17}{1+1}=16.5$</li>
    </ol>
  </div>
  <div style="flex: 1;">
    <table>
      <thead>
      <tr><th></th><th>HC</th><th>G</th><th>O</th></tr>
      </thead>
      <tbody>
      <tr><td>HC</td><td>0</td><td>10.4</td><td>16.5</td></tr>
      <tr><td>G</td><td>10.4</td><td>0</td><td>16.6</td></tr>
      <tr><td>O</td><td>16.5</td><td>16.6</td><td>0</td></tr>
      </tbody>
    </table>
    <ol start=3>
    <li>Shortest distance is $d(HC,G)=10.4$.<br/><br/>
    Branch length from G to HCG is $10.4/2=5.2$<br/><br/>
    Branch length from HC to HCG is $5.2-4.4=0.8$.
    </li>
    </ol>
  </div>
  <div style="flex: 1;">
    <ol start=4>
    <li>Update distance:<br/>
    $d(HCG,O)=\frac{2(16.5)+1(16.6)}{2+1}\approx 16.53$</li>
    <li>Branch length from O to HCGO is $16.53/2 \approx 8.27$<br/><br/>
    Length from HCG to HCGO is $8.27-5.2=3.07$.
    </li>
    <li>Draw the tree:
    <img src="/img/upgma.svg"></li>
    </ol>
  </div>
</div>

---

### UPGMA
# Pros and cons of UPGMA

* UPGMA produces rooted trees that are ultrametric.
  * Every tip is the same distance from the root.
  * Akin to assuming that sequences were sampled at the same time, and a constant rate of evolution (molecular clock).
* Fast to compute!
  * Occasionally used to quickly generate an initial tree that is "good enough"
  * Less accurate than other methods.

---

# Neighbor-joining trees

* Another distance-based clustering method for making trees
* Start with a "star" phylogeny: every tip directly descended from the root
* Add a node ancestral to $i$ and $j$ that minimizes the total branch length of the tree
* Remove rows and columns for $i$ and $j$ from the distance matrix, and update matrix with new row/column for node $ij$.


---

<section data-state="nj-slide">
    <h1>Neighbor-joining</h1>
    <br/>
    <div id="nj" class="fig-container"
         data-fig-id="fig-nj"
         data-file="/include/njtree.html"
         style="height:800px">
    </div>
</section>

---

# Why use NJ?

* Neighbor-joining is provably&ast; [consistent](https://en.wikipedia.org/wiki/Consistency_(statistics)) &mdash; as you add more data, it converges to the true answer.
* Unlike UPGMA, NJ is robust to changing rates of evolution.
* Distance-based methods are faster than likelihood-based methods.
  * Well suited to enormous data sets.

<small><small>
&ast; Gascuel O. (1997). [Concerning the NJ algorithm and its unweighted version](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.4.1112&rep=rep1&type=pdf).  Mathematical hierarchies and biology (AMS).
</small></small>

---

# Limitations of NJ

* Need to store a potentially massive distance matrix (increases with $N^2$ for $N$ sequences).
* Ambiguous about how to resolve ties (step 3).
* NJ can assign negative branch lengths, *e.g.*, $u_j > d_{ij} + u_i$
  * Common practice is to set these to zero length.
* Distance-based methods do not handle rate variation as well.

---


* Distance-based methods compare pairs of sequences:

<img src="/img/variation-among-sites.png"/>

* These methods cannot detect variation among sites because there is no way of storing information about where differences were observed.
  * Remember, a genetic distance maps a pair of sequences to a single number.
* As we will see later, likelihood methods can fit a model of rate variation to the entire alignment, not just pairs of sequences.

---

# Software for NJ

* [MEGA](https://www.megasoftware.net/) - cross-platform GUI application
* [RapidNJ](http://birc.au.dk/software/rapidnj/) - command-line program (source code)
* [NINJA](http://nimbletwist.com/software/ninja/) - Java-based command-line program
* [R package ape](https://rdrr.io/cran/ape/man/nj.html) - not recommended, slow
* [DecentTree](https://github.com/iqtree/decenttree) - a more recent implementation of distance-based tree reconstruction methods.

---

# Writing trees

* How do we record a tree into a plain text file?
* [Serialization](https://en.wikipedia.org/wiki/Serialization) is the process of converting a data structure into a format that can be stored as a bitstream.
  * Serialization and deserialization requires a standard format.
* Parentheses or brackets are a common way of serializing nested data structures.
  * For example, [JSON]() uses `{}` and `[]` to store nested associative lists and arrays, respectively.

---

# The Newick format

<table>
  <tr>
    <td>
      <ul>
        <li>The Newick&ast; format uses parentheses to represent the nested structure of trees.</li>
        <li>The tree to the right is written as:
          <code>(((t1:0.15,t2:0.20):0.49,(t3:0.93,t5:0.55):0.03):0.57,t4:0.94);</code>
        </li>
        <li>Nodes that directly descend from a common ancestor are separated by commas: <code>(t1,t2)</code></li>
        <li>The length of the branch terminating in node <code>t1</code> is prefixed by a colon: <code>t1:0.15</code></li>
        <li>Internal nodes can be labeled, <i>e.g.,</i>: <code>(t1:0.15,t2:0.20)ancestor:0.49</code></li>
      </ul>
    </td>
    <td width="35%">
      <img src="/img/newick-tree.svg" height="350px"/>
    </td>
  </tr>
</table>

<small><small>
&ast; The format is named after [Newick's Lobster House](https://www.newicks.com/), where it was developed and the authors had dinner.
</small></small>

---

# Uncertainty about the tree

* There is an enormous number of possible trees relating your sequences.
* How do we quantify how uncertain we are about different parts of the tree?
  * For example, for more complex organisms we could sequence additional genes.
  * What if we can't collect any more data?  <i>e.g.,</i> already used full length genomes.

---

# Bootstrapping&ast;

* If you can't collect any more data from the world, then make your data the world.
  * Take random samples of data from your new world, <i>with the same sample size</i>.
  * Since sampling without replacement would simply be a [permutation](https://en.wikipedia.org/wiki/Permutation) of your data, bootstrapping samples *without* replacement.
  * In other words, the same measurement may appear twice or more times!

<small><small>
&ast; The name derives from the popular saying of "pulling yourself up by your own bootstraps".
</small></small>

---

# Bootstrapping alignments

* Sample columns of the alignment *at random with replacement* until you have a new alignment (with the same dimensions as the original).
<img src="/img/bootstrapping.png" height="120px"/>
<img src="/img/bootstraps.png" height="220px"/>

---

# Bootstrap trees

* Go through the same process of building a tree from each alignment, *e.g.,* by neighbor-joining.
  * This is the unavoidable linear cost of bootstrapping!
* Internal nodes are identified by the tips that descend from them.
  * *e.g.*, subtrees `((A,B),C)`, `((B,C),A)` and `((A,C),B)` all count towards the frequency of node `ABC`.
  * If these subtrees appear in 950 of 1000 bootstrap trees, then the support for `ABC` is 95%.

---

# Interpreting support values

* What does a bootstrap support of 90% mean?
  * some interpret it as the chance that the clade would be observed if the experiment was repeated with *new data*
  * others as the probability that the clade is present in the *true tree* (probably not statistically valid).
* If the support value at a branch fall below some threshold, then it is collapsed into a polytomy.

---

<section data-background="#333" style="color:white">

<h1 style="color:white">Key points</h1>

* A tree is a hypothesis about how populations are related by common ancestors.
* UPGMA is a hierarchical clustering method that yields a rooted, ultrametric tree.
* Neighbor-joining is another distance-based method that is more robust to variation in rates of evolution.
* Uncertainty about parts of a reconstructed tree can be measured by bootstrap sampling.

</section>
