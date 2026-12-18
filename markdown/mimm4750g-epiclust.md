# MBI 4750G
## Clustering for epidemiology
<img src="https://imgs.xkcd.com/comics/everyones_an_epidemiologist.png" width="600px"/>

---

<table>
  <tr>
  <td style="vertical-align: middle; font-size: 20pt;">
  <h1>Clustering for epidemiology</h1>
  <ul>
    <li>In public health, a cluster of cases in space and time implies a common source.</li>
    <li>For example, the Broad Street cholera outbreak was determined to be caused by contamination of water sources by a failing cesspool.</li>
    <li>Cases were clustered spatially around a water pump on Broad street (right).</li>
  </ul>
  </td>
  <td>
    <img src="/img/broad-street.jpg" width="300px"/>
    <small>
    Brody et al. (2000) Map-making and myth-making in Broad Street: the London cholera epidemic, 1854.  Lancet 356; 64-68.
    </small>
  </td>
</table>

---

# Genetic clusters and epidemiology

* A <u>genetic</u> cluster of infections similarly suggests that they are related by recent and rapid transmission events.
* Sequences can be easier to collect.
  * *e.g.*, sequencing for presence of drug resistance mutations is standard of care for HIV treatment.
* Genetic clustering requires measurable evolution on a similar time scale as transmission.

---

# Genetic clustering

* We place two sequences in the same cluster if their distance falls below some threshold.

* Clusters are often visualized as networks ([graphs](https://en.wikipedia.org/wiki/Network_theory))
  * Each node represents a sequence (infection).
  * Nodes are connected by [edges](https://en.wikipedia.org/wiki/Glossary_of_graph_theory_terms#edge) to indicate their distance is below threshold.
  * Edges are usually *undirected* because genetic distances are symmetric.
  * Edge lengths often do not represent anything, but the graph layout algorithm may try to make lengths proportional to genetic distance.

---

# Anatomy of a graph

* A *subgraph* is any subset of nodes ([vertices](https://en.wikipedia.org/wiki/Glossary_of_graph_theory#vertex)) and their edges in the graph.
* A *connected component* is a subgraph in which every pair of nodes is connected by some [path](https://en.wikipedia.org/wiki/Glossary_of_graph_theory#path).
  * Generally, connected components &mdash; not subgraphs &mdash; are interpreted as genetic clusters.
<img width="450px" src="/img/connected-components.png"/>

---

<table>
  <tr>
  <td style="vertical-align: middle; font-size: 20pt;">
  <h3>Anatomy of a graph</h3>
  <h1>Tuberculosis</h1>
  <ul>
    <li>TB is one of top 10 causes of death worldwide</li>
    <li>Caused by lung infection by <i><a href="https://en.wikipedia.org/wiki/Mycobacterium_tuberculosis">Mycobacterium tuberculosis</a></i>.</li>
    <li>Clustering of whole-genome sequence data can idenfity high-risk groups and detect undiagnosed cases.</li>
  </ul>
  </td>
  <td width="50%">
    <img src="/img/1-s2.0-S1473309912702773-gr4_lrg.png" width="450px"/>
    <small>
    Cluster diagram by TM Walker <i>et al.</i> (2013) Lancet Inf Dis 13: 137.
    </small>
  </td>
</table>

---

<h3>Anatomy of a graph</h3>
<div style="font-weight: 500; font-size: 18pt; margin-top: -1ex;">Anonymized cluster of people living with HIV in British Columbia.</div>
<img src="/img/cluster0.png" height="550px"/>

---

# Pairwise clustering

* Calculate a pairwise distance matrix for a set of sequences.
  * We usually use a multiple sequence alignment, but this is not strictly necessary.
* There are several ways to convert the distance matrix to clusters, *i.e.*, hierarchical clustering.
* The most common method is [single linkage clustering](https://en.wikipedia.org/wiki/Single-linkage_clustering).
  * Any pair of sequences with a distance $d(x,y)$ below a threshold $d_{\mathrm{max}}$ are assigned to the same cluster.

---

### Pairwise clustering
# Choosing thresholds

* There is no general rule about how to select the threshold $d_{\mathrm{max}}$.
* Higher thresholds (further from zero) eventually yield one enormous cluster.
  * A giant component is not that different from the entire population.
* A low threshold (closer to zero) results in many small clusters.
  * When every cluster contains only one infection, there is no information gain.

---

<section data-state="tn93-slide">
  <h3>Pairwise clustering</h3>
  <div id="tn93" class="fig-container"
       data-fig-id="fig-tn93"
       data-file="/include/clustering.html"
       style="width:800px; margin:0 auto; height:700px">
  </div>
</section>

---

### Pairwise clustering
# Thresholds based on convention

* Typical thresholds for TN93 distances range from 0.005 (US CDC) to 0.02 expected substitutions per site.
* TN93 program defaults to 0.015 (1.5%), citing <a href="https://academic.oup.com/cid/article-abstract/55/8/1135/340833">earlier studies</a>.

<div style="display: flex; align-items: center; justify-content: space-around;">
  <div style="flex: 1;">
  <img width="400px" src="https://journals.plos.org/plospathogens/article/figure/image?size=large&id=info:doi/10.1371/journal.ppat.1006000.g001"/>
  </div>
  <div style="flex: 1; font-weight: 500; font-size: 16pt;">
  Distribution of TN93 distances between potential transmission pairs (blue) and random sequences (red), illustrating the separation of groups at 0.02.
  <div style="font-size: 12pt; margin-top: 1em;">
  Image source: Wertheim <i>et al.</i> (2017) <a href="https://journals.plos.org/plospathogens/article?id=10.1371/journal.ppat.1006000">Social and Genetic Networks of HIV-1 Transmission in New York City.</a>  PLOS Pathogens.
  </div>
  </div>
</div>



---

### Pairwise clustering
# Concentrated vs. generalized epidemics

* "Standard" thresholds for TN93 were developed in the context of <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC4228373/">concentrated epidemics</a>, where transmission occurs mostly in defined risk groups.
  * When applied to generalized epidemics (>1% prevalence), we tend to see less clustering at those thresholds because sampled infections are less likely to be closely related.

<div style="display: flex; align-items: center; justify-content: space-around;">
  <div style="flex: 1;">
  <img width="500px" src="/img/jiaa276.png"/>
  </div>
  <div style="flex: 1; font-weight: 500; font-size: 16pt;">
  Distribution of TN93 distances for HIV-1 in Botswana, where HIV-1 prevalence in the adult population is <a href="https://www.unicef.org/botswana/hiv">nearly 21%</a>.<br/><br/>
  Source: <a href="https://academic.oup.com/jid/article/222/10/1670/5850911">Novitsky <i>et al.</i> (2020)</a> J Infect Dis 222(10): 1670-1680.
  </div>
</div>

---

# Tree-based clustering

* Another approach to clustering sequences is to build a phylogenetic tree.
  * A tree is a model of how sequences are related by common ancestors.
* The disadvantage of this approach is that building a tree takes a lot more work.
  * Pairwise distances are invariant (they do not change if we add more sequences), but trees are not.
  * Trees may be more robust to variation in rates of evolution among sites (tend to fit more complex models; use all sequences jointly).

---

### Tree-based clustering
# Tip-to-tip distances

* The tip-to-tip or patristic distance is the total branch length separating two sequences in a phylogeny.

<img src="/img/patristic.png" width="200px">

* Patristic distances are generally highly correlated with other genetic distances.

---

<div style="display: flex; align-items: center; justify-content: space-around;">
  <div style="flex: 2.5;">
  <h3>Tree-based clustering</h3>
  <h1>Subtree clustering</h1>
  <ul>
  <li>A cluster can be the largest subtree where the mean or maximum branch length stays below some threshold.</li>
  <li>A subtree is generally a <a href="https://en.wikipedia.org/wiki/Monophyly">monophyletic group</a> comprising an ancestral node and all of its descendants.</li>
  <li>A subtree cluster may also be selected by the support value of its rooting branch.</li>
    <ul>
    <li>Branch support is the probability (given the data) of a branch that induces a specific partition of tips.</li>
    </ul>
  <ul>
  </div>
  <div style="flex: 1;">
  <img src="/img/rtree.svg" width="300px">
  </div>
</div>

---

# Transmission clusters

* A common technique to study the risk structure of a population from HIV-1 sequences.
  * Risk structure: a population is structured into two or more groups, where each group shares a common risk factor, *e.g.*, injection drug use.
* A genetic cluster implies that a group of infections are related through **recent**, **rapid** transmission events.
  * These are often referred to as "transmission clusters" - *BUT* the edges do *not* represent transmission events!
  * We *should* call these "genetic clusters" or "molecular clusters".


---

# Clusters and risk factors

* A very common technique is to find statistical associations between potential risk factors, and whether or not an infection is "in" a cluster.
  * Note, a connected component of one is still a component, so we are redefining "cluster" as components of two or more nodes.
* The state of being in a cluster is a binary outcome.
* Usually associations with clustering are identified by <a href="https://en.wikipedia.org/wiki/Linear_regression#Simple_and_multiple_linear_regression">multiple</a> <a href="https://en.wikipedia.org/wiki/Logistic_regression">logistic regression</a>.

---

# Logistic regression

<div style="display: flex; align-items: center; justify-content: space-around;">
    <div style="flex: 1.2;">
      <ul>
        <li>Let $p$ be the probability of binary outcome $y$:
        $$\log\left( \frac{p}{1-p} \right) = \beta x + \beta_0 + \epsilon$$</li>
        <li>$\epsilon$ follows a <a href="https://en.wikipedia.org/wiki/Logistic_distribution">logistic distribution</a> instead of a normal one.</li>
        <li>The ratio $\frac{p}{1-p}$ is known as the <i>odds</i>.</li>
        <li>Hence, the logistic regression is a linear model of the log odds.</li>
      </ul>
    </div>
    <div style="flex: 1;">
      <img src="https://upload.wikimedia.org/wikipedia/commons/c/cb/Exam_pass_logistic_curve.svg" width="500px"/>
      <small>
      Image source: Canley, <a href="https://commons.wikimedia.org/wiki/File:Exam_pass_logistic_curve.svg">Wikimedia Commons</a> (CC-BY-SA 4.0).
      </small>
    </div>
</div>

---

### Logistic regression
# Interpreting logistic regressions

* The estimate for the effect $\beta$ of an independent variable $x$ is expressed as an *odds ratio*:
$$\text{OR} = \frac{\text{odds}(x+1)}{\text{odds}(x)} = \frac{\frac{p(x+1)}{1-p(x+1)}}{\frac{p(x)}{1-p(x)}} = \frac{e^{\beta_0+\beta_1(x+1)}}{e^{\beta_0+\beta_1 x}} = e^{\beta_1}$$

* $\beta$ is the expected change in the log odds ratio for every unit increase in $x$; $\beta=0$ means no expected change ($e^0=1$).
  * *e.g.*, a unit increase in $\log_{10}$ viral load increased the log odds by 0.7.

* A [multiple](https://en.wikipedia.org/wiki/Multiple_linear_regression) logistic regression has more than one predictor variable, and their effects ($\beta_1, \beta_2, \ldots$) are reported as *adjusted* odds ratios.

---

### Logistic regression
<img src="/img/nihms-1059399-f3.svg" height="550px"/>

<small>
Image credit: M Ragonnet-Cronin <i>et al.</i> (2019) <a href="https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6887514/">HIV Transmission Networks Among Transgender Women in Los Angeles County: network analysis of surveillance data</a>. Lancet HIV 6: e164-e172.
</small>

---

# Problems with interpreting clusters

* We are implicitly assuming that being "in a cluster" means that an individual belongs to a risk group with a higher transmission rate.
  * Significant effects on log odds can identify risk factors, *e.g.*, drug use.
* Clusters can also result from sampling biases.
  * *e.g.*, Clusters can arise when sequences were collected soon after infection.
<img src="/img/MMPP2.svg" height="250px"/>

---

### Sampling biases
Standard clustering methods preferentially label groups with higher sampling rates, not higher transmission rates

![](/img/ROC.svg)

<small>
Source: Poon AF. Impacts and shortcomings of genetic clustering methods for infectious disease outbreaks. Virus Evolution. 2016 Jul;2(2):vew031
</small>

---

<section data-background="#333" style="color:white">

<h1 style="color:white">Key points</h1>

* A genetic cluster of infections may be related by recent, rapid transmission events.
* Genetic clusters are often identified as connected components in a network (graph).
* Assuming that clusters mean higher transmission rates, many studies use logistic regression to look for risk factors associated with clusters.
* Clusters can be shaped more by variation in sampling rates than variation in transmission rates.

</section>
