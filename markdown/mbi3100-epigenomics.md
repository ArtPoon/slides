# MBI 3100A
## Epigenomics

![](https://imgs.xkcd.com/comics/coronavirus_genome.png)

---

# What is epigenetics?

* Originally coined to describe the effect of genetic mutations on pathways of cell differentiation (*epigenetic landscape*, Waddington, 1935).
  * `*Epi*-' is Latin for 'above'
* The modern definition of epigenetics is the study of molecular modifications that cause the same DNA sequence to have distinctly different functions.
* Genes are silenced by modifications known as **epigenetic marks**:
  * DNA methylation, histone modifications, and non-coding RNA


---

# Environmental interactions

* In many cell types, epigenetic marks respond to environmental cues:
  * *e.g.*, malnutrition, drug exposure, smoking and stress.
* Cellular changes due to environmental factors are reflected as epigenetic changes.

<div style="display: flex; align-items: center; justify-content: space-around;">
  <div style="flex: 1;">
    <img src="/img/identical-twins.png" height=200>
  </div>
  <div style="flex: 1; font-size: 14pt; font-weight: 500;">
  "Although monozygotic twins are epigenetically indistinguishable during the early years of life, older [...] twins exhibited remarkable differences..."<br/>
  Image source: Fraga <i>et al.</i> <a href="https://www.pnas.org/doi/abs/10.1073/pnas.0500398102">Proc Natl Acad Sci</a>.
  </div>
</div>

---

# Epigenetic differences can be associated with disease

* In first five years of human lifespan, the genome undergoes drastic hypermethylation that is concentrated in genes associated with development.
  * Leukocytes undergo major epigenome remodeling, possibly an immunological "window of opportunity".
* Epigenome-wide association studies (EWAS) have found associations between CpGs and breast cancer, chronic kidney disease, ischemic heart disease and diabetes.

<small>
Sources: Pia Campagna <i>et al.</i> (2021) <a href="https://link.springer.com/article/10.1186/s13148-021-01200-8">Clinical Epigenetics 13: 214</a>; Hillary <i>et al.</i> (2023) <a href="https://journals.plos.org/plosmedicine/article?id=10.1371/journal.pmed.1004247">PLOS Medicine 20(7): e1004247</a>.
</small>

---

### Epigenetic marks
# Histone modifications

* The nucleosome is a basic functional unit of chromatin, consists of DNA wrapped around histones.
* Histone tails that project from nucleosomes are targeted for post-translational modification.
  * Including methylation, [acetylation](https://en.wikipedia.org/wiki/Histone_acetylation_and_deacetylation), phosphorylation, and ubiquination.
  * Modifies the positive charge of the histone, reshaping the negatively-charged DNA and creating enzyme recognition sites.
* Hundreds of modifications have been described, but most have unknown function.

---

### Epigenetic marks
# Histone code

* The [histone code](https://en.wikipedia.org/wiki/Histone_code) is a hypothesis that combinations of histone modifications may regulate DNA transcription.
* Thousands of combinations have been described, most unique to a single promoter.
  * Some patterns have been found in thousands of genes.
![](https://upload.wikimedia.org/wikipedia/commons/0/0e/Histone_modifications.svg)

<small>
Image source: Based on Rodriguez-Paredes and Esteller (2011).  <a href="https://commons.wikimedia.org/wiki/File:Histone_modifications.svg">Wikimedia Commons</a> (CC-BY-SA 4.0).
</small>

---

### Epigenetic marks
# Non-coding RNA

* 95% of the human genome is transcribed at some point, but only 2% is protein-coding.
* Non-coding RNA (ncRNA) can induce epigenetic changes that:
  * Activate and repress transcription, reshape chromatin architecture by recruiting/interfering with epigenetic effectors.
* For example, microRNA (miR)-29s downregulate DNA methyltransferases (DNMT3A/B) that modulate tumour suppressor genes.
  * Expression of DNMT3A is elevated in malignant tumours, and is a marker of poor prognosis for lung squamous cell carcinomas ([Fabbri *et al.* 2007](https://www.pnas.org/doi/full/10.1073/pnas.0707628104)). 

---

### Epigenetic marks
# DNA methylation

* The most commonly studied type of epigenetic mark
* Addition of a methyl group to a nucleotide to repress transcription.
  * Can target adenine or cytosine, but cytosine methylation is more common.
* 5-methylcytosine was first isolated in 1925 from *Mycobacterium tuberculosis* as a hypothetical determinent of pathogenesis.

<div style="display: flex; align-items: center; justify-content: space-around;">
<div style="flex: 1.2;">
  <img src="/img/epicytosine.png" height="200px">
</div>
<div style="flex: 1; font-size: 14pt; font-weight: 500;">
  Early observation of "epicytosine" from a paper chromatogram of DNA isolated from calf thymus (Hotchkiss, 1948).
</div>
</div>

---

### Epigenetic marks
# DNA methylation

* Cytosine methylation commonly occurs in the context of CpG sites (~80%).
  * `p` stands for the phosphate group that links two nucleotides.
  * CpGs are less frequent than expected by chance, to prevent extraneous methylation.
* ~28M CpG sites in the human genome clustered into "islands"
  * Strong inverse correlation with gene expression
  * Used to silence [transposable elements](https://en.wikipedia.org/wiki/Transposable_element)
<div style="height: 200px; overflow: hidden;">
<img style="height: 300px; margin-top: -50px;" src="https://upload.wikimedia.org/wikipedia/commons/5/54/DNAme_landscape.svg">
</div>

<small>
Image source: https://commons.wikimedia.org/wiki/File:DNAme_landscape.svg
</small>

---

# Methylation studies

* At a given nucleotide site, a cell is 0%, 50% or 100% methylated.
  * There are two copies of the DNA sequence in each cell (except sex chromosomes in males).
* A bulk methylation measurement averages these values across all cells in the sample.
  * Methylation levels can be highly tissue- and age-specific.
<img src="https://upload.wikimedia.org/wikipedia/commons/5/50/CpG_methylation_in_mouse_development.png" height="270px">

<small>
Image source: Lee, Hore and Wolf (2014) <a href="https://commons.wikimedia.org/wiki/File:CpG_methylation_in_mouse_development.png">Timeline of DNA methylation in the genome of mouse</a> (CC-BY-3.0)
</small>

---

# Bisulfite sequencing

* Bisulfite converts cytosine residues to uracil, leaving 5-mC residues unaffected.
  * C and 5-mC residues can be distinguished at single-nucleotide resolution.

```seq
                        G G T C A G T G A mC G
bisulfite conversion          |            |  
                        G G T U A G T G A mC G
PCR amplification 
                        G G T T A G T G A  C G
```

---

# Whole-genome bisulfite sequencing

* WGBS offers single-base resolution but can be very expensive.
* Following bisulfite treatment, nucleic acids are tagged with unique sequences prior to amplification and NGS library construction.
  * Tagging provides a means of removing amplification bias.
* Sequencing enables direct measurement of methylation.
  * Can detect 5-mC at previously unknown sites.
  * Sufficient read depth can be difficult to attain.
* Usual steps: adapter removal, trimming, and mapping to a reference genome.

---

### Whole-genome bisulfite sequencing
# Deduplication

<img src="/img/deduplication.png" height="200px"/>

* Bisulfite treatment is an additional step that is distinctive of the WGBS workflow.
  * DNA is denatured and unmethylated Cs are converted into Us, resulting in four distinct strands of DNA:
* Deduplication removes reads that map to exactly the same position in the reference genome but on different strands.

<small>
Image source: Morrison <i>et al.</i> (2023) <a href="https://academic.oup.com/bioinformatics/article/doi/10.1093/bioinformatics/btad729/7471870">Bioinformatics 39(12): btad729</a>.
</small>

---

### Whole-genome bisulfite sequencing
# Mappers for WGBS

<ul>
<li>Bisulfite treatment introduces differences that make it difficult to map reads.</li>
</ul>
<div style="display: flex; align-items: center; justify-content: space-around; margin-top: -1em;">
    <div style="flex: 1; font-size: 18pt;">
    <ul>
    <li><b>Three-letter aligners</b> convert all C to T on forward strand, all G to A on reverse strand of reference, prior to mapping.</li>
    <li><b>Wildcard aligners</b> replace all C in reference with Y to match both C and T</li>
    </ul>
    </div>
    <div style="flex: 1.4; margin: 1em;">
      <img src="/img/bismark.png" width="600px">
      <br/>
      <small>
      Image source: Krueger and Andrews (2011) <a href="https://academic.oup.com/bioinformatics/article/27/11/1571/216956">Bioinformatics 27(11): 1571-1572</a>.
      </small>
    </div>
</div>

---

### Whole-genome bisulfite sequencing
# Differential methylation analysis

* Compares methylation levels at each CpG site between two or more groups (*e.g.*, case-control).
  * Differentially methylated cytosines (DMCs) can be identified by Fisher's exact test or the $\chi^2$ test (*e.g.*, [MethylKit](https://bioconductor.org/packages/release/bioc/html/methylKit.html)).
* Clusters of DMCs in the genome can be grouped into a differentially-methylated region (DMR) if they meet specific criteria.
  * Hidden Markov models can infer DMRs, where transition probabilities can account for the distance between adjacent DMCs (*e.g.*, [ComMet](https://github.com/yutaka-saito/ComMet), [HMM-Fisher](https://github.com/xxy39/HMM-Fisher)).

---

Identifying a DMR from methylation on chromosome 2 for cancerous (n=8) and healthy (n=8) colon cancer samples 
<img src="/img/bump-hunting.png">

<small>
Image source: Jaffe <i>et al.</i> (2012) Bump hunting to identify differentially methylated regions in epigenetic epidemiology studies.  <a href="https://academic.oup.com/ije/article/41/1/200/650955">Int J Epidemiol 41(1): 200-209</a>.
</small>

---

<img src="https://upload.wikimedia.org/wikipedia/commons/a/a2/Crawford_Lake_conservation_area%2C_Ontario_%2810283941405%29.jpg" height="550px"/>

<small>
Image source: <a href="https://commons.wikimedia.org/wiki/File:Crawford_Lake_conservation_area,_Ontario_(10283941405).jpg">Crawford Lake Conservation Area, Ontario</a>.  Angus Chan (CC BY 2.0).
</small>

---


# DNA methylation microarray

<div style="display: flex; align-items: center; justify-content: space-around;">
    <div style="flex: 1;">
    <ul>
    <li>Following bisulfite conversion, sample undergoes <a href="https://www.qiagen.com/us/knowledge-and-support/knowledge-hub/technology-and-research/whole-genome-amplification/overview-on-whole-genome-amplification">amplification</a> and fragmentation.</li>
    <li>The amplicon is denatured and allowed to hybridize to probes on a chip.</li>
    <li>Each probe consists of a 50-mer attached to a bead that fluoresces on binding.</li>
     </div>
    <div style="flex: 1; margin: 1em;">
      <img src="https://upload.wikimedia.org/wikipedia/commons/6/68/Illuminamethylationworkflow.png">
      <small>
      Image source: <a href="https://commons.wikimedia.org/wiki/File:Illuminamethylationworkflow.png">Work flow of Illumina Methylation Assay using the Infinium II platform</a>.  Phoebe Lu (public domain).
      </small>
    </div>
</div>

---

### DNA methylation microarray
# Array types

* The Infinium Human Methylation27 bead chip (2008) covered 27K CpG sites in the human genome, primarily within promoter regions.</li>
* Infinium HumanMethylation450 expanded the number of CpG sites to 450K in promoters, coding and intergenic regions (2008)</li> 
* The EPIC array (2016) covered 850K CpGs (over 99% of RefSeq genes), including <a href="https://en.wikipedia.org/wiki/Enhancer_(genetics)">enhancer regions</a>.</li>
* EPICv2 array (2022) covers ~930K CpG sites, covering more enhancers and more diverse ancestry groups.</li>


<small>
Source: Bizet et al. 2022. <a href="https://www.tandfonline.com/doi/full/10.1080/15592294.2022.2135201">Epigenetics 17: 2434-2454</a>.
</small>


---

# Methylation array workflow

1. Import raw IDAT file 
2. Probe and sample level filtering
  * *e.g.*, cross-reactivity: off-target hybridization of probes to polymorphisms or sex chromosomes.
3. Normalization: background correction
4. Visualization: PCA, batch effect screening, outlier removal.
5. Analysis: Identify differentially methylated probes / regions. Pathway and network analysis.

---

### Methylation array workflow
# IDAT files

* The IDAT (Intensity DATa) file format is proprietary, encrypted XML.
* IDAT files are named by the following convention:
  `5859594006_R01C01_Grn.idat`
  * `5859594006` is a unique 12-digit BeadChip barcode
  * `R01` is the row number of the sample on the BeadChip
  * `C01` is the column number of the sample
  * `Grn` indicates the intensities are for the green channel (`Red` for red channel)

---

### Methylation array workflow
# Measuring intensities

* Infinium platforms record two measurements for each CpG: the methylated ($M$) and unmethylated ($M$) intensities.
* These probe intensities may be normalized by overall intensity for the $\beta$-value:
  $$\beta = \frac{M}{M+U+\alpha}$$
  * $\alpha$ is a constant that regularizes $\beta$ when intensities are low.
* Intensities can also be quantified as an M-value:
  $$\text{M-value} = \log_2\left(M/U\right)$$
* $\beta$ ranges from 0 to 1, while an M-value of 0 indicates similar intensities.

---

### Methylation array workflow
# Minfi

* Minfi is a popular Bioconductor R package for analyzing methylation array data.
* Provides functions to convert raw IDAT files to an `RGChannelSet` object.
* Pre-processing converts `RGChannelSet` into a `MethylSet` object for initial QC.
* Converting intensities to $\beta$ and/or M-values and annotating CpG sites with genome coordinates yields `GenomicRatioSet`.

---


### Filtering
# Probes containing common SNPs

* Some CpGs overlap known SNPs, so we need to account for each individual's polymorphisms to correctly interpret their methylation data.
* Polymorphisms at the base before CpGs may also affect intensities due to single base extension used by Illumina type I probes.

| Polymorphism | Type I probes | Type II probes |
|--------------|---------------|----------------|
| C  | 5956 (4.4%) | 29568 (8.4%) |
| G | 5961 (4.4%) | 27944 (8.0%) |
| Base before C | 1429 (1.1%) |  |
| Total probes affected | 12671 (9.4%) | 54206 (15.5%) |

<br/>
<small>
Source: Chen <i>et al.</i> (2013) Discovery of cross-reactive probes and polymorphic CpGs in the Illumina Infinium HumanMethylation450 microarray. <a href="https://www.tandfonline.com/doi/full/10.4161/epi.23470#d1e246">Epigenetics 8(2): 203-209</a>.
</small>

---

### Filtering
# Cross-reactive probes

* A substantial number of probes for autosomal CpG sites will co-hybridize to the sex chromosomes at sites with &ge;94% identity.
  * These probes have significant differences in methylation intensity between sexes due to this cross-reactivity.

| Max nt matched to off-target site | Type I probes | Type II probes |
|-----------------------------------|---------------|----------------|
| 50 | 146 (0.1%) | 462 (0.1%) |
| 49 | 5959 (4.4%) | 7981 (2.3%) |
| 48 | 3390 (2.5%) | 5349 (1.5%) |
| 47 | 1939 (1.4%) | 4007 (1.1%) |
| Total cross-reactive probes | 11434 (8.4%) | 17799 (5.1%) |

<br/>
<small>
Source: Chen <i>et al.</i> (2013) Discovery of cross-reactive probes and polymorphic CpGs in the Illumina Infinium HumanMethylation450 microarray. <a href="https://www.tandfonline.com/doi/full/10.4161/epi.23470#d1e246">Epigenetics 8(2): 203-209</a>.
</small>

---

### Quality control
# Cell-type composition

* A sample contains many different types of cells.  This heterogeneity may result in spurious differences between samples.
* The relative proportions of cell types can be estimated by [deconvolution](https://en.wikipedia.org/wiki/Cellular_deconvolution).
  * We work from a reference database of methylation signatures for each cell type.
  * The observed methylation profile is a mixture of these signatures.
  * Deconvolution attempts to solve for the optimal frequencies of cell types.
* Most commonly applied to samples derived from blood (CD4+, CD8+, NK, monocytes, etc.)

---

Diagram of cell-type deconvolution

![](/img/decomposition.png)

<small>
Modified from Rahmani <i>et al.</i> (2019) Cell-type-specific resolution epigenetics without the need for cell sorting or single-cell biology.  <a href="https://www.nature.com/articles/s41467-019-11052-9">Nat Commun 10: 3417</a>.
</small>

---

# Normalization

* Global methylation levels may vary from one sample to another.
  * Batch effects when samples are processed on different microarrays.
* The two types of probes on the Infinium 450K BeadChip have different signal intensity profiles:

<img src="/img/450k-normalization.png" height="300px"/>

<small>
Image source: Touleimat and Tost (2012) <a href="https://pubmed.ncbi.nlm.nih.gov/22690668/">Epigenomics 4(3): 325-341</a>.
</small>

---

### Normalization
# Quantile normalization
* Forces the empirical distributions of signal intensity to be the same between probe types.

![](/img/quantile-norm.png)

* Subset-quantile within array normalization (SWAN; [Maksimovic *et al.* 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3446316/)) groups probes by number of CpG sites.

<small>
Image source: Zhao <i>et al.</i> (2020) How to do quantile normalization correctly for gene expression data analyses. <a href="https://www.nature.com/articles/s41598-020-72664-6">Sci Rep 10: 15534</a>.
</small>

---

### Visualization
# Quality control: PCA outlier removal

* PCA projects high-dimensional methylation data to a much smaller number of components, reveals outliers.
* Can use PCs as covariates to regress out unknown sources of variability.
<img src="/img/PCA-outliers.png" height="333px"/>

---

### Analysis
# Linear modeling in R

* The dependent variable (*e.g.*, methylation at one probe) is always on the left, and the independent (predictor) variable(s) are on the right.

```R
Call:
lm(formula = height ~ age, data = ageandheight)

Residuals:
     Min       1Q   Median       3Q      Max
-0.27238 -0.24248 -0.02762  0.16014  0.47238

Coefficient
            Estimate Std. Error t value Pr(>|t|)
(Intercept)  64.9283     0.5084  127.71  < 2e-16 ***
age           0.6350     0.0214   29.66 4.43e-11
---
Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

Residual standard error: 0.256 on 10 degrees of freedom
Multiple R-squared:  0.9888,    Adjusted R-squared:  0.9876
```

---

### Visualization
# Volcano plots

<div style="display: flex; align-items: center; justify-content: space-around;">
  <div style="flex: 1;">
  <ul>
  <li>Plots $(-\log_{10})$-transformed P-values ($y$-axis) against $\log_2$-transformed effect size on $x$-axis.</li>
  <li>Identifies the most meaningful changes in a large number of tests.</li>
  <li>Characteristic 'U-shape' occurs because greater fold-changes tend to yield smaller P-values.</li>
  </ul>
  </div>
  <div style="flex: 1;">
    <img src="/img/volcano-plot.png" height="400px">
    <small>
    Image source: kevinblighe, <a href="https://github.com/kevinblighe/EnhancedVolcano/blob/devel/README_files/figure-gfm/ex1-1.png">EnhancedVolcano</a> Bioconductor R package.
    </small>
  </div>
</div>

---

### Analysis
# Gene set enrichment analysis
* A **gene set** is any *a priori* classification of genes into biologically relevant groups:
  * Members of the same biochemical pathway
  * Genes annotated with the same molecular function
  * Transcripts expressed in the same cellular compartments
  * Co-regulated / co-expressed genes
* Generally a pre-curated list of associations, but a user may input their own gene set of interest.

---

### Gene set enrichment 
# GO / KEGG

* Gene Ontology (GO) puts known biological functional roles into overarching terms or categories
  * GO covers three main domains: Cellular Component (CC), Molecular Function (MF), Biological Process (BP)
* [KEGG PATHWAY](https://www.genome.jp/kegg/pathway.html) is a database of biological pathways.
  * A pathways represents a series of actions among molecules that lead to a certain product or change.
  * Main types of pathways are Metabolic, Gene Regulation, and Signal Transduction.

---

### Gene set enrichment
# Application to methylation analysis

<div style="display: flex; align-items: center; justify-content: space-around;">
  <div style="flex: 1.3;">
    <ul>
      <li> <a href="https://en.wikipedia.org/wiki/Gene_set_enrichment_analysis">Gene set enrichment analysis</a> (GSEA) can increase the signal-to-noise ratio and yield more interpretable results.</li>
      <li>This is more difficult for DNA methylation: CpGs can occur anywhere in the genome, not just within a gene.</li>
      <li>Only a few GSEA programs can map from differential methylation results to gene sets (<i>e.g.</i>, ebGSEA, MethylGSA, missMethyl).</li>
    </ul>
  </div>
  <div style="flex: 1;">
    <img src="/img/GOmeth.svg" height="500px">
    <br/>
    <small>
  Modified from Maksimovic <i>et al.</i> (2021) <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC8186068">Genome Biol 22: 173</a>.
    </small>
  </div>

</div>

---

<section data-background="#333" style="color:white">

<h1 style="color:white">Key points</h1>

<ul>
<li>Epigenetic marks are non-heritable genome modifications that can be associated with disease.</li>
<li>CpG methylation is generally measured by bisulfite treatment, followed by whole-genome sequencing or microarray analysis.</li>
<li>Methylation microarray analysis has many steps, including removal of probes containing SNPs, cross-reactive probes; normalization for cell types and probe types; outlier detection; regression; enrichment analysis.</li>
</ul>

</section>
