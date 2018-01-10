Describe the rationale behind the choice of data for the given scenario.

Describe in specific terms the data component of the SDSS:

* type of data used
* input format
* data (structure) requirements
* output format
* functions created for data handling
* other packages and functions used for data handling (if any)

***

### Data types used

To reach to desired functionality, certain data is required. The specific data for **SPARK** to operate sufficiently is listed below. Data types and fields are also mentioned.

**1. Road network**
   * Rotterdam road network data downloaded from BrightSpace (OpenStreetMap).
   * ESRI shapefile named Rotterdam_roads, type:Vector.
   * Contains the following data:
      * Road names
      * Road locations
      * Road section distances

**2. Traffic data**
   * Traffic data extracted from NDW. File contains travel time per moment of the day per road section.
   * XLS/XMS(?) file named Traffic, type:Vector(?).
   * Contains the following data:
      * Travel time data on main roads

**3. Charging station location data**
   * Parking data is used. The quantity of charging stations in the parking areas are used for giving amounts of available charging spots.
   * ESRI shape file named Rotterdam_parking, type: Point.
   * Contains the following data:
      * Parking spot locations
      * Number of EV charging spots per location
      * Parking charges per hour

### Data generated

**SPARK** logs the user data on a general database. This data is to be used and analysed by decision makers to determine where EV charging stations are most desired, or where they may even be redundant. The following data is logged by **SPARK** and saved in a CSV file:

- User information:
   - Name [string]
   - HomeAddress [string]
   - HomeEVAvailability [integer, 0=Yes, 1=No, 2=Shared]
   - WorkAddress [string] 
   - WorkEVAvailability [integer, 0=Yes, 1=No, 2=Shared]
- User input:
   - Departure location coordinates [integer]
   - Destination coordinates [integer]
   - Selection coordinates [integer]
- User rating
   - Grade [integer]
   - Reasons:
      - Location [boolean]
      - Quantity [boolean]
      - Accessibility [boolean]
      - Condition [boolean]

### Data model

Our general data model is shown below. Sequentially, the 3 databases and user input are processed to generate a route for the user and the overall input of the user is stored in the **SPARK** database.

![SPARK Datamodel](https://github.com/basvantol/2017_Group13_Spark/blob/master/Data%20model.png)