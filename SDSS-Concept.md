### Scenario Introduction

Commuting is a very common thing in the Netherlands. The fine road conditions and current vehicle designs make it easy to do so and distances are relatively short, resulting in many people driving from city to city every day. Electric Vehicles (EVs) are increasing in popularity and due to affordable leasing offers, more and more employers are equipped their employees with these sustainable cars. EVs, however, have a limited range compared to conventional vehicles and this is currently the main reason not to prefer an electric car over a petrol-powered one. The most significant difference in usability for EVs that can be made by decision makers is by providing sufficient charging facilities to cope with the rising demand. A Spatial Decision Support System (SDSS) is highly suitable to help these decision makers determine what is the right amount and what are the right locations for charging stations in a city or along the roads. The urban planning tool **SPARK** is developed to assist EV owners in finding a charging station on a desired location, which logs all user data and user evaluations which can, in its turn, be used by decision-makers to substantiate their decision-making process. The application promotes community-involvement in the decision-making process and contributes to more data-driven policy making. The target user for the app is the average EV-owner, but the eventual purpose is to store and provide decision-makers with user data and user evaluations.

### User Interaction

The target user of our SDSS is an average EV owner that prefers not to be limited by his EV's range. Take Freddy Jupyter, who lives in Amsterdam, works in Rotterdam and owns a BMW i5 (EV). Freddy's car has a range that is not sufficient to comfortably drive to work and back again on a single charged battery. His office has many charging stations, but because of the sustainable policy many employees have an EV, resulting in a small deficiency in charging stations. This means that every day there is a chance that Freddy can't charge his car at work, making him unable to make the drive back home after work. Freddy also finds it hard to find available EV charging stations in Rotterdam, but would like it to be easier and would gladly contribute to the optimisation of the charging station infrastructure in Rotterdam. If finding a charging station would be easier and if more can be available, it would make driving an EV more comfortable and more attractive.

An SDSS should be able to visually inform Freddy where he can find available charging stations nearby, or near a desired location. This SDSS will ideally store his preferences and opinions to realise an effective source of information to optimise the EV charging station infrastructure.

### Data

The SDSS model contains many combined sources of data to give the user the information he needs. The following data layers are used as input or output:

- Roads: network of traffic routes attainable to navigate
- Base map: city boundaries and map area to highlight the working area
- Parking: parking locations and availability numbers to indicate charging station locations
- Routing: shortest path to desired destination
- Account: user data including work and home address and facilities to serve as useful output for decision makers.
- Rating: user evaluation data including grade and reasons. Rating dataset also stores user name and destination point to be able to filter and group output.

### Analysis

The analysis component involves two aspects: the app usage and the future analysis. The apps functionality includes the usage side only, so we will elaborate this aspect only. Analysing the best route to a desired location is a compilation of the data listed above. The main calculations are as follows:

* Routing: ... algorithm is executed onto the roads dataset to calculate the fastest route from departure location to the destination. 
* Logging: User input is stored in separate shape-files. Logging data contains HomeAddress, HomeChargeAvailability, WorkAddress, WorkChargeAvailability, Name, Destinationpoint and Reasons.

The logging data is explicitly relevant to be used by decision-makers in the future.

### Visualization

The SDSS interface is an interactive map that shows the map of the designated area. When selecting a spot, a route will be shown to lead the user to his chosen destination. Additionally, two "questionnaires" are included in the app that will provide useful user data for decision-makers. On startup, the user has to provide personal data such as home and work addresses. After using the app, the user is asked to rate his experience, which can be specified by selecting reasons for their judgement, such as location or quantity of EV charging station(s). An example of the GUI and the display is shown below:

![SPARK Screenshot destination tab](https://github.com/basvantol/2017_Group13_Spark/blob/master/Screenshots/ScrDestination.png)
**Figure 6 - SPARK Screenshot**

### Reporting

The output of the SDSS is, at usage, locations of charging stations and the fastest route to a selected one and additional info regarding the selection is also provided. Secondly, the output is a log of the users interaction with the application and his opinion about the selected charging station and/or charging stations in the designated area. The data stores data after each usage, which combined will provide a large dataset that can be analysed by decision-makers. The users cannot interact with this dataset, however they are expected to be aware of their contribution.