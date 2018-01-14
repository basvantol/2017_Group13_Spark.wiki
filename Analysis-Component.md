Describe the rationale behind the choice of analysis methods for the given scenario.

Describe in specific terms the analysis component of the SDSS:

* analysis workflow from input to output
* spatial analysis algorithms used
* functions created for data analysis
* other packages and functions used for data analysis (if any)

***

## Input Parameters

The Input data for the scenario-city Rotterdam is a QGIS-project that includes the following shapefiles:

- Parking: a point type shape-file with all parking locations and attributed availabilities.
- Roads: a shape-file with polyline roads used for routing cropped around the city
- Base Map: a shape-file with polygons that are cropped around the city and highlighted to indicate the working area.

The remaining input shapefiles of the project are placeholders that will be updated to create the final output (see below).
 
## Output Parameters

The following components of the plugin output are provided after the analysis procedure has been completed- all depending on the chosen input variables:

- Routing: A vector shape-file that temporarily stores departure and destination location to generate a route path.
- Spark log (Account): A point type shape-file that stores user name, home- and work-address, home- and work-EV facilities.
- Spark log (Rating): A point type shape-file that stores user rating, name, destination and reasons data.

## Functions used for data analysis

- Routing: calculates a routing graph from a chosen departure point to a chosen destination point. Dijkstra's algorithm is applied to calculate the shortest path using the Rotterdam roads layer.