# Proteoform interaction network evolution

* Get physical entities participants of a reaction:
~~~~
MATCH (r:ReactionLikeEvent{stId:"R-HSA-8863895", speciesName:"Homo sapiens"})-[:input|output|catalystActivity|physicalEntity|regulatedBy|regulator|hasComponent|hasMember|hasCandidate*]->(pe:PhysicalEntity)-[:referenceEntity]->(re:ReferenceEntity{databaseName:'UniProt'})
RETURN DISTINCT r.stId AS Reaction, pe.stId as Participant, pe.displayName AS DisplayName
ORDER BY DisplayName
~~~~

* Get proteoform participants of a reaction: 
~~~~
MATCH p = (r:ReactionLikeEvent{speciesName: "Homo sapiens"})-[:input|output|catalystActivity|physicalEntity|regulatedBy|regulator|hasComponent|hasMember|hasCandidate*]->(pe:PhysicalEntity{speciesName:'Homo sapiens'})-[:referenceEntity]->(re:ReferenceEntity{databaseName:'UniProt'})
WHERE r.stId = "R-HSA-8863895"
WITH DISTINCT *, relationships(p) as role
WITH DISTINCT r, pe, re, head(extract(x IN role | type(x))) as role ORDER BY role
OPTIONAL MATCH (pe)-[:hasModifiedResidue]->(tm:TranslationalModification)-[:psiMod]->(mod:PsiMod)
WITH DISTINCT r, pe.stId AS physicalEntity,
                re.identifier AS protein,
                re.variantIdentifier AS isoform,
                tm.coordinate as coordinate, 
                mod.identifier as type,
                role
                ORDER BY type, coordinate
WITH DISTINCT r, physicalEntity,
				protein,
                CASE WHEN isoform IS NOT NULL THEN isoform ELSE protein END as isoform,
                COLLECT(type + ":" + CASE WHEN coordinate IS NOT NULL THEN coordinate ELSE "null" END) AS ptms, role
RETURN DISTINCT r.stId as reaction, physicalEntity, (CASE WHEN isoform IS NOT NULL THEN isoform ELSE protein END + ptms) as proteoform, role      
                ORDER BY proteoform
~~~~

* Get physical entity interaction network
~~~~
MATCH (re1:ReferenceEntity)<-[:referenceEntity]-(pe1:PhysicalEntity)<-[:input|output|catalystActivity|physicalEntity|regulatedBy|regulator|hasComponent|hasMember|hasCandidate*]-(r:ReactionLikeEvent)-[:input|output|catalystActivity|physicalEntity|regulatedBy|regulator|hasComponent|hasMember|hasCandidate*]->(pe2:PhysicalEntity)-[:referenceEntity]->(re2:ReferenceEntity)
WHERE r.stId = "R-HSA-8863895" AND re1.databaseName = re2.databaseName = "UniProt" AND r.speciesName = pe1.speciesName = pe2.speciesName = "Homo sapiens" AND re1.identifier <> re2.identifier
RETURN DISTINCT re1.identifier, re1.displayName, r.stId, re2.identifier, re2.displayName
ORDER BY r.stId, re1.displayName, re2.displayName
~~~~

* Get protein interaction network
~~~~
MATCH (re1:ReferenceEntity)<-[:referenceEntity]-(pe1:PhysicalEntity)<-[:input|output|catalystActivity|physicalEntity|regulatedBy|regulator|hasComponent|hasMember|hasCandidate*]-(r:ReactionLikeEvent)-[:input|output|catalystActivity|physicalEntity|regulatedBy|regulator|hasComponent|hasMember|hasCandidate*]->(pe2:PhysicalEntity)-[:referenceEntity]->(re2:ReferenceEntity)
WHERE r.stId = "R-HSA-8863895" AND re1.databaseName = re2.databaseName = "UniProt" AND r.speciesName = pe1.speciesName = pe2.speciesName = "Homo sapiens" AND re1.identifier <> re2.identifier
RETURN DISTINCT re1.identifier, re1.displayName, r.stId, re2.identifier, re2.displayName
ORDER BY r.stId, re1.displayName, re2.displayName
~~~~

* Run script: `src/R/proteoform_intearction_network_evolution.R`
The previous queries are used in the R Script.

* Get full proteoform interaction network
~~~~
~~~~

* Get full proteoform interaction network of the proteoforms that got all its PTM annotations before a date

* Get full proteoform interaction network showing all the proteins with at least a modification before a date

* Get full proteoform interaction network showing all the proteins with at least a modification of a certain type before a date
