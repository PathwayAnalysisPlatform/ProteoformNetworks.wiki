## Study of the topological characteristics of biological interaction networks across all granularity levels

# Replication

1. [Set up](https://github.com/PathwayAnalysisPlatform/ProteoformNetworks/wiki/Set-Up-Graph-Database) Neo4j and the Reactome Graph database.

1. Create gene list

In the Neo4j interface run the next query to get the genes participating in the Pathways of Reactome<sup>[\[1\]](#references)</sup> graph database in NEO4J console:
~~~~
MATCH (ewas:EntityWithAccessionedSequence{speciesName:'Homo sapiens'})-[:referenceEntity]->(re:ReferenceEntity{databaseName:'UniProt'})
WITH re.identifier as protein, re.geneName as genes
WHERE size(genes) > 0  
UNWIND genes as gene
RETURN DISTINCT gene
~~~~
Delete the header line of the file.

2. Create protein list

~~~~
MATCH (pe:PhysicalEntity{speciesName:"Homo sapiens"})-[:referenceEntity]->(re:ReferenceEntity{databaseName:"UniProt"})
RETURN DISTINCT re.identifier as PROTEIN
~~~~
Delete the header line of the file.

3. Create proteoform list

~~~~
MATCH (pe:PhysicalEntity{speciesName:'Homo sapiens'})-[:referenceEntity]->(re:ReferenceEntity{databaseName:'UniProt'})
WITH DISTINCT pe, re
OPTIONAL MATCH (pe)-[:hasModifiedResidue]->(tm:TranslationalModification)-[:psiMod]->(mod:PsiMod)
WITH DISTINCT pe,
                re.identifier AS PROTEIN,
                CASE WHEN re.variantIdentifier IS NOT NULL THEN re.variantIdentifier ELSE re.identifier END AS ISOFORM,
                tm.coordinate as COORDINATE, 
                mod.identifier as TYPE 
ORDER BY TYPE, COORDINATE
WITH DISTINCT pe, PROTEIN, ISOFORM,
                COLLECT(TYPE + ":" + CASE WHEN COORDINATE IS NOT NULL THEN COORDINATE ELSE "null" END) AS PTMS
RETURN DISTINCT PROTEIN, ISOFORM + PTMS as PROTEOFORM
~~~~
Delete the header line of the file.

Then convert the proteoform format from NEO4J to SIMPLE. Use PathwayMatcher class called ProteoformFormatConverter.
~~~~
java -cp PathwayMatcher.jar no.uib.pap.pathwaymatcher.tools.ProteoformFormatConverter reactome/ all_proteoforms_neo4j.csv all_proteoforms.csv
~~~~

* Find out the gene, protein and proteoform members of each pathway. For this we execute PathwayMatcher and get the whole search result.

Genes:
~~~~
java -jar PathwayMatcher.jar -t gene -i reactome/all_genes.csv -o reactome/all_genes/
~~~~

Proteins:
~~~~
java -jar PathwayMatcher.jar -t uniprot -i reactome/all_proteins.csv -o reactome/all_proteins/
~~~~

Proteoforms:
~~~~
java -jar PathwayMatcher.jar -t proteoform -i reactome/all_proteoforms.csv -o reactome/all_proteoforms/ -m strict
~~~~

## Get disease gene sets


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

* Follow Python notebook: src/Python/network_topology.ipynb

It contains functions to perform these steps:

  1. Download PathwayMatcher from: https://github.com/PathwayAnalysisPlatform/PathwayMatcher/releases/latest/download/PathwayMatcher.jar
  1. Create PathwayMatcher files
  1. Create gene list from , protein and proteoform interaction networks



# References