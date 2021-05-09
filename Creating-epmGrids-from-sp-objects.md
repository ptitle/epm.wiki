## Creating epmGrid objects from SpatialPolygons

If you are not yet familiar with the `sf` package, the `epm` package can also handle spatial objects of class SpatialPolygons from the `sp` package. The following code does the same as shown in the main demo but without using `sf`. 

```
library(sp)
library(rgdal)
library(rgeos)

# filename and location of IUCN mammals shapefile
IUCNfile <- "MAMMALS_TERRESTRIAL_ONLY/MAMMALS_TERRESTRIAL_ONLY.shp"

mammals <- readOGR(IUCNfile)
```

Some class conversion to avoid issues from 'factor'

`mammals@data$binomial <- as.character(mammals@data$binomial)`

Here we identify all squirrel species
```
allsp <- unique(mammals@data$binomial)
squirrelSp <- grep("Spermophilus|Citellus|Tamias|Sciurus|Glaucomys|Marmota|Cynomys\\s", allsp, value = TRUE, ignore.case = TRUE)
head(squirrelSp)
```
The mammal ranges are currently all combined into a multipolygon object. We will now extract the squirrel species and store them as a list of separate species range polygons.

```
spList <- vector('list', length(squirrelSp))
names(spList) <- squirrelSp

for (i in 1:length(squirrelSp)) {
	ind <- which(mammals$binomial == squirrelSp[i])
	spList[[i]] <- mammals[ind,]
}
```

# for each squirrel species, extract range, and 
# check if it is found in North America
# define a North America bounding box
bb <- rbind(c(-167, 72), c(-48, 13))
bb <- SpatialPoints(bb, proj4string = CRS(proj4string(mammals)))
bb <- gEnvelope(bb)

# For the following step where we test for the intersection between each species range and the 
#above bounding box, we will first project to the North America Albers Equal Area projection,
#as the intersection function is intended for projected coordinates.
EAproj <- '+proj=aea +lat_1=20 +lat_2=60 +lat_0=40 +lon_0=-96 +x_0=0 +y_0=0 +ellps=GRS80 +datum=NAD83 +units=m +no_defs'

# project the bounding box
bbEA <- spTransform(bb, EAproj)

# warnings about planar coordinates are expected and fine.
spList <- list()
for (i in 1:length(squirrelSp)) {
	# message(i)
	ind <- which(mammals$binomial == squirrelSp[i])
	tmp <- mammals[ind,]
	tmp <- spTransform(tmp, EAproj)
	if (any(gIntersects(tmp, bbEA, byid = TRUE))) {
		spList[[i]] <- tmp
		names(spList)[i] <- squirrelSp[i]
	}
}

# drop empty entries
spList <- spList[which(names(spList) != '')]

names(spList) <- gsub(' ', '_', names(spList))

# fix some synonymy issues that will otherwise crop up later
names(spList) <- gsub('Neotamias','Tamias', names(spList))
