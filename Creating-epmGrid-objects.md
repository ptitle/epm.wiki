### What is an `epmGrid` object?
The core R object in the epm package is an object of class `epmGrid`. 

An `epmGrid` object is a list that contains the following components:
+ a grid made up of either hexagonal or square cells
+ a list of the unique species communities found in these gridcells
+ an indexing vector that links each unique species community to the appropriate gridcells
+ a vector of the unique species found throughout the cell communities
+ the counts of cells that make up each species' geographic range (for calculating range-weighted metrics)
+ ecological / morphological data
+ a phylogeny


`epmGrid` objects can be generated either from species geographic range polygons or from point occurrence records. We will demonstrate how this is done, and what decisions need to be made in choosing from the various options. 
***
## Creating an `epmGrid` object from range polygons

We will present the following demonstration based on mammal range polygons downloaded from [IUCN](https://www.iucnredlist.org/resources/spatial-data-download), but there are of course a variety of ways you might generate or acquire geographic range polygons for a set of species.

_More specifically, we will focus our examples on North American squirrels._ 

### Preparing the range polygons for the epm package

We will handle spatial data in R using the `sf` package. However, if you are not as familiar with `sf` and are more comfortable working SpatialPolygons objects via the `sp` package, that's ok! An alternative script will be linked below that uses SpatialPolygons rather than sf objects. 
```
> library(sf)
> library(epm)

> # filename and location of IUCN mammals shapefile
> IUCNfile <- "MAMMALS_TERRESTRIAL_ONLY/MAMMALS_TERRESTRIAL_ONLY.shp"

> # load the shapefile as a simple features object
> mammals <- st_read(IUCNfile, stringsAsFactors = FALSE)

Reading layer `MAMMALS_TERRESTRIAL_ONLY' from data source `MAMMALS_TERRESTRIAL_ONLY/MAMMALS_TERRESTRIAL_ONLY.shp' using driver `ESRI Shapefile'
Simple feature collection with 12483 features and 28 fields
Geometry type: MULTIPOLYGON
Dimension:     XY
Bounding box:  xmin: -179.999 ymin: -55.97946 xmax: 179.999 ymax: 83.62744
Geodetic CRS:  WGS 84
```

The `binomial` field contains the taxon names. Make sure the taxon field is of mode character and not factor:
```
> class(mammals$binomial)
[1] "character"
```

As we are focusing on North American squirrels, we will identify all the relevant species using a bit of regular expression. Here, any taxon names that contains any of the listed terms will be returned (the `|` implies "or").
```
> allsp <- unique(mammals$binomial)
> squirrelSp <- grep("Spermophilus|Citellus|Tamias|Sciurus|Glaucomys|Marmota|Cynomys\\s", allsp, value = TRUE, ignore.case = TRUE)
> head(squirrelSp)
[1] "Ammospermophilus nelsoni" "Callosciurus adamsi"      "Callosciurus albescens"  
[4] "Callosciurus baluensis"   "Callosciurus caniceps"    "Callosciurus erythraeus" 
```

The mammal ranges are currently all combined into a multipolygon object. We will now extract the squirrel species and store them as a list of separate species range polygons.
```
> spList <- vector('list', length(squirrelSp))
> names(spList) <- squirrelSp
> 
> for (i in 1:length(squirrelSp)) {
+ 	ind <- which(mammals$binomial == squirrelSp[i])
+ 	spList[[i]] <- mammals[ind,]
+ }
```

Although we won't go into detail here as to the how and why, polygons can potentially have geometry issues -- that is, there may be issues with the topology of the polygons, and this can have undesirable effects downstream. We will demonstrate one way to address this potential problem using the lwgeom package. Here, we will test each range polygon for problems, and attempt to repair the polygon if need be.
```
library(lwgeom)

> for (i in 1:length(spList)) {
+ 	if (!any(st_is_valid(spList[[i]]))) {
+ 		message('\trepairing poly ', i)
+ 		spList[[i]] <- st_make_valid(spList[[i]])
+ 	}
+ }
```

In this case, no issues were detected. Good!

These range polygons are unprojected, in longitude/latitude. We would like to work with equal area grid cells, so we will transform these range polygons to an equal area projection. The North America Albers Equal Area projection works well for North America, so we will use the following coordinate system definition:

`> EAproj <- '+proj=aea +lat_1=20 +lat_2=60 +lat_0=40 +lon_0=-96 +x_0=0 +y_0=0 +ellps=GRS80 +datum=NAD83 +units=m +no_defs'`

And we will now transform our range polygons.

`> spListEA <- lapply(spList, function(x) st_transform(x, st_crs(EAproj)))`

We will also make some changes to some of the taxonomy so that it matches with taxonomic and phylogenetic data later on. 

```
names(spList) <- gsub('Neotamias', 'Tamias', names(spList))
names(spListEA) <- gsub('Neotamias', 'Tamias', names(spListEA))
```






