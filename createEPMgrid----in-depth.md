On this page, we will look more closely at all of the options that exist in the `createEPMgrid()` function, and provide examples when possible.

## `method`: How is a species range translated into a set of grid cells?

There are two options for determining whether a species range polygon should register in a given grid cell. 
* With method **'centroid'**, a range polygon registers if it intersects the centroid coordinates of the grid cell. 
* With method **'areaCutoff'**, a range polygon registers for a given cell if it covers xx% of that cell, where xx is supplied via the 'coverCutoff' input argument.

The difference between these two approaches is best demonstrated with an example:
<img src="https://raw.githubusercontent.com/wiki/ptitle/epm/images/cellMethod.png" width="600">
