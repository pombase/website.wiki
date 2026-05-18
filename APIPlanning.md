## API planning

### Genes

Given an ID return useful basic information:
 - symbol
 - product
 - location
 - characterisation status
 - type
 - product size
 - synonyms
 - biological process overview (GO slim)
 - number of annotations?
 - viability status
 - list of (systematic) allele IDs ([issue 986](https://github.com/pombase/pombase-chado/issues/986))
 - taxonomic conservation
 - transcripts
   - IDs
   - coordination, introns, exons
 - protein sequence
 - mRNA sequence
 - external IDs?
    - UniProtKB
    - BioGRID
    - SPD / RIKEN

ID mapper:
 - example: submit some UniProt IDs and return pombe IDs (or vice versa)

GO annotation by gene ID?

Phenotype annotation by gene ID?

Given an ontology term, return the IDs, evidence and references of the genes annotated with the term
