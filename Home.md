## Welcome to the manual for the epm R package!

**What is the epm package and what can it do?**

The R package `epm` (short for EcoPhyloMapper) allows one to combine individual species' geographic ranges into a self-contained R object that includes a full accounting of which species occur in each grid cell. The epmGrid object also has the ability to contain morphological and phylogenetic data. 

This provides us with the ability to calculate various metrics on a cell by cell basis. These metrics could be taxonomic, using the species occurrence data, morphological and/or phylogenetic. We can also calculate turnover metrics based on neighborhoods of cells by employing a moving window average. 
