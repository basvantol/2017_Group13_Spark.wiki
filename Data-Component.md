## User input

When using **SPARK**, the app prompts the user to provide the following input in the corresponding formats, sorted by in-app tabs:

**Login**
   - Name; str

**Account**
   - Name; str
   - HomeAddress; str
   - HomeEV; str (Yes/No/Shared)
   - WorkAddress; str
   - WorkEV; str (Yes/No/Shared)

**Destination**
   - Starting point; pt
   - Destination; pt
   - Route; vector (automatically generated on click)

**Rating**
   - Rating; int
   - Access; bool
   - Quantity; bool
   - Location; bool
   - Condition; bool

## Data types used

To reach to desired functionality, certain data is required. The specific data for **SPARK** to operate sufficiently is listed below. Data types and fields are also mentioned.

**Base Map**
   * Rotterdam Neighbourhoods data used for defining the usable map area.
   * ESRI shapefile named Buurt_rotterdam, type:Polygon.
   * Contains the following data:
      * City boundaries; polygon
      * Map; polygon

**Roads**
   * Roads data used to present the Rotterdam roads network. Also used to calculate the designated route.
   * ESRI shapefile named clipped_wegen, type:Vector.
   * Contains the following data:
      * Roads; vector

**Parking data**
   * Parking data is used. The quantity of charging stations in the parking areas are used for giving amounts of available charging spots.
   * ESRI shape file named Rotterdam_parking, type: Point.
   * Contains the following data:
      * Parking spot locations; pt
      * Parking availability; int

## Data generated
**SPARK** is, for the target user, mainly a routing tool that also helps the user to make a choice. An additional data layer called routing_layer (ESRI shapefile, type: Vector) is generated:

**Routing layer**
   - Route; Vector

Additionally, **SPARK** logs the user data on a general database. This data is to be used and analysed by decision makers to determine where EV charging stations are most desired, or where they may even be redundant. The following data is logged by **SPARK** and saved in new layers (both ESRI shapefiles, type: Point):

**Account**
   - Name; str
   - HomeAddress; str
   - HomeEVAvailability; str
   - WorkAddress; str
   - WorkEVAvailability; str

**Rating**
   - Rating; int
   - Access; bool
   - Quantity; bool
   - Location; bool
   - Condition; bool
   - Name; str
   - Destination; pt

## Data model

Our general data model is shown below. Sequentially, the 3 databases and user input are processed to generate a route for the user and the overall input of the user is stored in the 2 data layers as mentioned above.

![SPARK Datamodel](https://github.com/basvantol/2017_Group13_Spark/blob/master/Datamodel.png)
**Figure 1 - SPARK Data Model**