# Historic progression of PTM annotations

## Show bar plots for the total number of annotations every 3 to 10 years for each of the top 3 most common types of modifications.

* Run script: `src/R/plot_ptm_annotations_year.R`

* Get most common PTM types:
~~~~
// Get number of times a protein has been annotated to be modified in certain PTM type
MATCH (re:ReferenceEntity{databaseName:'UniProt'})<-[:referenceEntity]-(pe:PhysicalEntity{speciesName:"Homo sapiens"})-[:hasModifiedResidue]->(tm:TranslationalModification)-[:psiMod]->(mod:PsiMod)
RETURN DISTINCT mod.identifier as PSI_MOD_ID, mod.displayName as PSI_MOD_NAME, count(re.identifier) as UNIPROT_ACCESSIONS_COUNT
ORDER BY UNIPROT_ACCESSIONS_COUNT DESC
~~~~
Store the file as: "resources\Historic\annotations_per_ptm_type.csv".

* Get year of each annotation of PTMs:
~~~~
// Get creation date of each modification that have a PSIMOD ontology id
MATCH (psimod:PsiMod)<-[:psiMod]-(tm:TranslationalModification)-[:created]-(tmie:InstanceEdit)
RETURN DISTINCT psimod.displayName as psimod, tm.displayName as modification, tmie.dateTime as concreteModDate 
ORDER BY concreteModDate, psimod
~~~~
Store the file as: "resources\Historic\creation_date_by_modification.csv"

* Get dates of PTM annotations:
~~~~
MATCH (pe:PhysicalEntity{speciesName:"Homo sapiens"})-[:hasModifiedResidue]->(tm:TranslationalModification)-[:created]-(tmie:InstanceEdit), (psimod:PsiMod)<-[:psiMod]-(tm)
RETURN DISTINCT count(DISTINCT pe.stId) as num_physical_entities, psimod.identifier as psimod, tm.displayName as modification, tmie.dateTime as concreteModDate 
ORDER BY concreteModDate, psimod
~~~~
Save as: "resources\Historic\ptm_annotations_type_and_date.csv"

* Identify the groups of PTM types:

Hydroxylated: 4328, "00162", "00039", "01914", "00037", "00038", "00036", "01024", "01688", "00465", "00317"
~~~~
// Get times a specific group of PTM types has been annotated to a protein
MATCH (re:ReferenceEntity{databaseName:'UniProt'})<-[:referenceEntity]-(pe:PhysicalEntity{speciesName:"Homo sapiens"})-[:hasModifiedResidue]->(tm:TranslationalModification)-[:psiMod]->(mod:PsiMod)
WHERE mod.displayName =~ ".*hydro.*"
RETURN collect(DISTINCT mod.identifier) as mods, collect(DISTINCT mod.displayName) as names, count(re.identifier) as UNIPROT_ACCESSIONS_COUNT
ORDER BY UNIPROT_ACCESSIONS_COUNT DESC
~~~~

Glycosylated: 2763, "00211", "00068", "00162", "00166", "00167", "00160", "00693", "00168", "00813", "00804", "00812", "00818", "00831", "01638", "00506", "01777", "00134", "00171", "00314", "00503", "00504", "00908", "01625", "00170", "01614", "00097", "00206", "01623"
~~~~
MATCH (re:ReferenceEntity{databaseName:'UniProt'})<-[:referenceEntity]-(pe:PhysicalEntity{speciesName:"Homo sapiens"})-[:hasModifiedResidue]->(tm:TranslationalModification)-[:psiMod]->(mod:PsiMod)
WHERE mod.displayName =~ ".*gluc.*" OR mod.displayName =~ ".*gly.*" OR mod.displayName =~ ".*fucosyl.*" OR mod.displayName =~ ".*(xylosyl|galactos).*"
RETURN collect(DISTINCT mod.identifier) as mods, collect(DISTINCT mod.displayName) as names, count(re.identifier) as UNIPROT_ACCESSIONS_COUNT
ORDER BY UNIPROT_ACCESSIONS_COUNT DESC
~~~~

Phosphorylated: 3577, "00046", "00047", "00696", "00048", "00752", "00159", "01614"
~~~~
MATCH (re:ReferenceEntity{databaseName:'UniProt'})<-[:referenceEntity]-(pe:PhysicalEntity{speciesName:"Homo sapiens"})-[:hasModifiedResidue]->(tm:TranslationalModification)-[:psiMod]->(mod:PsiMod)
WHERE mod.displayName =~ ".*phospho.*"
RETURN collect(DISTINCT mod.identifier) as mods, collect(DISTINCT mod.displayName) as names, count(re.identifier) as UNIPROT_ACCESSIONS_COUNT
ORDER BY UNIPROT_ACCESSIONS_COUNT DESC
~~~~

Acylated: 1505, "01148", "01149", "00064", "01381", "00115"
Carboxylated: 435, "00041"
Methylated: 217, ["00084", "00083", "00085", "00342", "00599", "00076", "00078", "00077", "00239", "00080"

* Get the number of annotations for each PTM type:
~~~~
MATCH (pe:PhysicalEntity{speciesName:'Homo sapiens'})-[:hasModifiedResidue]->(tm:TranslationalModification)-[:psiMod]->(psimod:PsiMod) 
RETURN psimod.identifier as psimod, psimod.displayName as name, count({pe: pe.displayName, modification: tm.displayName}) as times
ORDER BY times DESC
~~~~

* TODO: Show progression of the proteoform network diagram. Use proteoforms of at least one modification. 1934, 1960, 1970, 1985, 2000 and 2018.

* TODO: Show proteoform network progression diagram for the 5 most common types of modifications.
