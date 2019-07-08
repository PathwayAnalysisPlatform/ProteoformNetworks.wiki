# Analysis of disease module overlap in gene and proteoform interaction networks

We create a gene interaction network from a pathway database (Reactome<sup>[\[1\]](#references)</sup>). Genes are the nodes and the links connect genes whose products participate in the same reactions accross the pathways. 

Having gene sets related to diseases, we can delimit subnetworks by selecting nodes corresponding to genes in the set along with its connecting links. Each of this subnetworks are _disease modules_. 

There are cases when two disease modules overlap (share common nodes) suggesting similarities between the diseases at molecular level. In this analysis we verify what happens when we convert the gene nodes, to proteoform nodes in the proteoform interaction network also created from the reference pathway database.

## Analysis steps:

* [Get disease gene sets](#get-disease-gene-sets)
* [Create disease modules](#Create-disease-modules)
* Convert modules to proteoform modules
* Discard disconnected proteoforms from modules
* [Find pairs of overlapping diseases](#Find-pairs-of-overlapping-diseases)
* Calculate overlapping score for each overlapping pair at gene and proteoform level
* Make a distribution plot of all overlapping scores at gene and proteoform level
* Get the disease module pairs that got the biggest reduction in overlapping score
* Get the disease module pairs that got the biggest increase in overlapping score

## Get disease gene sets

We get the disease to gene associations from [PheGenI](https://www.ncbi.nlm.nih.gov/gap/phegeni). This resources contains association results from multiple genome-wide association study (GWAS) where many single nucleotide polimorphisms (SNPs) were found associated to phenotypes (traits). Among those phenotypes, there are diseases.

The full data set can be downloaded from [here](https://www.ncbi.nlm.nih.gov/projects/gap/eqtl/EpiViewBE.cgi?type=dl.tab).

The data is a tab separated file with columns for _Trait_, _P-Value_, and _Gene Id_ among others. To create the gene sets, we select only genes which have a SNP associated to a trait withing a cuttoff p-value of 5 x 10<sup>-8</sup> for a genome wide significance, in a similar fashion as a reference study<sup>[\[3\]](#references)</sup>.

The number of phenotypes considered are 846 with 3292 genes associated to them.

Details on the implementation [here](https://github.com/PathwayAnalysisPlatform/ProteoformNetworks/wiki/Disease-Module-Overlap-Replication).

Dataset statistics: 
* Number of traits: 790
* Disease pairs with at least one module containing modified proteoforms: __947418__
* Total number of disease pairs: __1378276__
* Disease pairs with at least one module containing 90% modified proteins: __4696__

## Calculate the overlapping score for all pairs of traits

### Overlapping score 1:

The score<sup>[\[3\]](#references)</sup> compares the distances between nodes in the same disease module to the distances between nodes of different modules. Given a pair of disease modules _A_ and _B_ it calculates the average distance between nodes of _A_ and then the distances between nodes in _B_. Afterwards, it calculates the average distance between each node in _A_ to each node in _B_. Finally, it calculates the difference between those averages.

<a href="https://www.codecogs.com/eqnedit.php?latex=s_{AB}&space;\equiv&space;\langle&space;d_{AB}&space;\rangle&space;-&space;\frac{\langle&space;d_{AA}&space;\rangle&space;&plus;&space;\langle&space;d_{BB}&space;\rangle&space;}{2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?s_{AB}&space;\equiv&space;\langle&space;d_{AB}&space;\rangle&space;-&space;\frac{\langle&space;d_{AA}&space;\rangle&space;&plus;&space;\langle&space;d_{BB}&space;\rangle&space;}{2}" title="s_{AB} \equiv \langle d_{AB} \rangle - \frac{\langle d_{AA} \rangle + \langle d_{BB} \rangle }{2}" /></a>

# References

\[1\] [McLaren, W. et al. The Ensembl Variant Effect Predictor. Genome Biology 17, 122, doi:10.1186/s13059-016-0974-4 (2016).
](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0974-4)<br>
\[2\] [Ramos, Erin M., et al. "Phenotype–Genotype Integrator (PheGenI): synthesizing genome-wide association study (GWAS) data with existing genomic resources." European Journal of Human Genetics 22.1 (2014): 144.](https://www.nature.com/articles/ejhg201396)<br>
\[3\] [Menche, Jörg, et al. "Uncovering disease-disease relationships through the incomplete interactome." Science 347.6224 (2015): 1257601.](https://science.sciencemag.org/content/347/6224/1257601)<br>
