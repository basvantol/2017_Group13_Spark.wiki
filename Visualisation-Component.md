Describe the rationale behind the choice of visualisation techniques for the given scenario.

Describe in specific terms the visualisation component of the SDSS:

visualisation elements (maps and/or charts)
design characteristics of individual elements
functions created for data visualisation
other packages and functions used for data visualisation (if any)

The main concept of **SPARK** is to provide useful data for urban planners to gain essential insights regarding usage and preferences of electric vehicle owners. To achieve this, **SPARK** functionalities are aimed at the user, the EV-owner. The added value for the user is a map containing all EV charging stations in Rotterdam and the ability to generate the shortest route the a selected position on this map. The visualisations that are provided by the app are all intended to support these functionalities. The following sections represent all visualisation elements that have been used, including the motivation to do so.

## Rotterdam boundaries

The app's target area is Rotterdam and therefore it is important to inform the user of the functional boundaries of the application. A Rotterdam neighbourhoods database has been used to indicate the designated area. All Rotterdam neighbourhoods have been highlighted to provide easy view on the system's boundaries.

## Rotterdam roads

To show the infrastructure of Rotterdam and to allow easy orientation along the map, all roads are mapped on the canvas. 

![SPARK roads](https://github.com/basvantol/2017_Group13_Spark/blob/master/Screenshots/ScrRoads.png)
**Figure 11 - Roads and functional boundaries**

## Charging stations

All possible charging stations should be easily located on the canvas. To achieve this, all spots are indicated on the canvas by using relevant icons. Additionally, the icons are labeled with the number of available charging stations and to allow quick assessment by the user; the icons are shown in red when almost all stations are occupied, green when many are available and yellow for medium availability.

![SPARK icons](https://github.com/basvantol/2017_Group13_Spark/blob/master/Screenshots/ScrStations.png)
**Figure 12 - Charging stations**

## Route

The app allows the user to generate a route from his departure location to his desired destination. To visualise this, the route is calculated by using the roads map and will be brightly highlighted across these roads. To achieve this, _Dijkstra's Algorithm_ is applied to calculate the shortest path, which is subsequently shown along the corresponding roads.

![SPARK route](https://github.com/basvantol/2017_Group13_Spark/blob/master/Screenshots/Display.png)
**Figure 12 - Route indicator**