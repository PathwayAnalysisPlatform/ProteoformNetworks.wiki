# Analysis of disease module overlap in gene and proteoform interaction networks

## Analysis steps:

* [Get disease gene sets](#get-disease-gene-sets)
* [Create disease modules](#Create-disease-modules)

## Get disease gene sets

* Get list of genes from the Reactome<sup>[\[1\]](#references)</sup> graph database in NEO4J console:
~~~~
MATCH (ewas:EntityWithAccessionedSequence{speciesName:'Homo sapiens'})-[:referenceEntity]->(re:ReferenceEntity{databaseName:'UniProt'})
WITH re.identifier as protein, re.geneName as genes
WHERE size(genes) > 0  
UNWIND genes as gene
RETURN DISTINCT gene
~~~~
Note: Delete the header line of the file.

* Download disease - gene association data from PheGenI<sup>[\[2\]](#references)</sup> from [here](https://www.ncbi.nlm.nih.gov/projects/gap/eqtl/EpiViewBE.cgi?type=dl.tab).  

* Filter records using a genome wide cutoff (p-value < 5 x 10<sup>-8</sup>).

* Read gene sets for each Trait (disease or Phenotype) from the PheGenI data and filter to only those genes also in the Reactome database.
  * Compile:
  ~~~~~
  g++ src/Cpp/main.cpp src/Cpp/overlap.cpp src/Cpp/bimap.cpp src/Cpp/phegeni.cpp src/Cpp/utility.cpp -o Debug/analysis -std=c++17
  ~~~~~
  * Execute: 
  ~~~~
  ./Debug/analysis.exe
  ~~~~

# References

\[1\] [Fabregat, A. et al. The Reactome Pathway Knowledgebase. Nucleic acids research 46, D649-d655, doi:10.1093/nar/gkx1132 (2018).](https://academic-oup-com.pva.uib.no/nar/article/46/D1/D649/4626770)<br>
\[2\] [Ramos, Erin M., et al. "Phenotype–Genotype Integrator (PheGenI): synthesizing genome-wide association study (GWAS) data with existing genomic resources." European Journal of Human Genetics 22.1 (2014): 144.](https://www.nature.com/articles/ejhg201396)<br>
\[3\] [Menche, Jörg, et al. "Uncovering disease-disease relationships through the incomplete interactome." Science 347.6224 (2015): 1257601.](https://science.sciencemag.org/content/347/6224/1257601)<br>
