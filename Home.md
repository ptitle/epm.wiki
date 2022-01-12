## Welcome to the manual for the epm R package!

**What is the epm package and what can it do?**

The R package `epm` (short for EcoPhyloMapper) allows one to combine individual species' geographic ranges into a self-contained R object that includes a full accounting of which species occur in each grid cell. The epmGrid object also has the ability to contain morphological and phylogenetic data. 

This provides us with the ability to calculate various metrics on a cell by cell basis. These metrics could be taxonomic, using the species occurrence data, morphological and/or phylogenetic. We can also calculate turnover metrics based on neighborhoods of cells by employing a moving window average. 

The epm package will ultimately be hosted on CRAN, but for the time being, you can install it from this Github repository by running the following:
`remotes::install_github('ptitle/epm')`

Although not required, the `epm` package is enhanced by the presence of the R packages [`data.table`](https://cran.r-project.org/package=data.table), [`tmap`](https://cran.r-project.org/package=tmap) and [`spdep`](https://cran.r-project.org/package=spdep). It is recommended that you install these as well.

## Table of contents
_**1. Creating epmGrid objects**_
* [Main demo](https://github.com/ptitle/epm/wiki/Creating-epmGrid-objects)
* * [What is an `epmGrid` object?](https://github.com/ptitle/epm/wiki/Creating-epmGrid-objects#what-is-an-epmgrid-object)
* * [Creating an `epmGrid` object from range polygons](https://github.com/ptitle/epm/wiki/Creating-epmGrid-objects#creating-an-epmgrid-object-from-range-polygons)
* * * [Preparing range polygons from SpatialPolygons objects (instead of sf objects)](https://github.com/ptitle/epm/wiki/Creating-epmGrids-from-sp-objects)
* * [A brief description of the options](https://github.com/ptitle/epm/wiki/Creating-epmGrid-objects#a-brief-description-of-the-arguments-in-createepmgrid)
* * [Creating `epmGrid` objects from point occurrences](https://github.com/ptitle/epm/wiki/Creating-epmGrid-objects-from-point-occurrences)
* * [Creating the `epmGrid` object](https://github.com/ptitle/epm/wiki/Creating-epmGrid-objects#creating-an-epmgrid-object)
* * [Adding trait or phylogenetic data](https://github.com/ptitle/epm/wiki/Creating-epmGrid-objects#adding-trait-and-phylogenetic-information)

* [in-depth exploration of options in `createEPMgrid()`](https://github.com/ptitle/epm/wiki/createEPMgrid,-the-options)
* * [polygon-to-grid conversion method](https://github.com/ptitle/epm/wiki/createEPMgrid,-the-options#method-how-is-a-species-range-translated-into-a-set-of-grid-cells)
* * [handling of small-ranged species](https://github.com/ptitle/epm/wiki/createEPMgrid,-the-options#retainsmallranges-how-to-handle-species-with-small-geographic-ranges)
* * [specifying the extent -- multiple options](https://github.com/ptitle/epm/wiki/createEPMgrid,-the-options#extent-how-to-define-the-spatial-extent-of-your-analysis)
* * [providing a cutoff for species inclusion](https://github.com/ptitle/epm/wiki/createEPMgrid,-the-options#percentwithin-provide-a-filter-for-species-inclusion)
* * [matching your epmGrid object to an existing raster object](https://github.com/ptitle/epm/wiki/createEPMgrid,-the-options#template-provide-all-details-via-a-raster)

[_**2. Diversity metrics**_](https://github.com/ptitle/epm/wiki/Grid-metrics)

[_**3. Plotting**_](https://github.com/ptitle/epm/wiki/Plotting)

[_**4. Exporting data**_](https://github.com/ptitle/epm/wiki/Exporting-data-from-an-epmGrid)

[_**5. Saving `epmGrid` objects**_](https://github.com/ptitle/epm/wiki/Saving-an-epmGrid-object)
