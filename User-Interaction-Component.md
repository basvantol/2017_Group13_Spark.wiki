Describe all the features related to user interface and user workflow. It should include:

* Description of one Use Case for the selected scenario
* Diagram of the user experience workflow
* Explanation of the GUI concept, using sketches and diagrams
* Screenshots of the actual GUI and application window in its various states, to demonstrate specific features

***

### Use case
Freddy Jupyter lives in Amsterdam and works in Rotterdam. Because of the responsible nature of his firm combined with his recent promotion, his company has provided him with an electric BMW i3. Today is a Friday, and because of the regular Friday afternoon drinks, a lot of people showed up at the firm. All parking spots that are equipped with charging stations were taken, but Freddy will still need some additional power to secure his drive back home.

Freddy realises that the municipality of Rotterdam has had the ambition to install many charging stations and to improve facilities for electric vehicles in the city centre and he is considering to combine his problem with going shopping after work on a Friday evening. Unfortunately, Rotterdam is very busy, making Freddy fear that he might run out of power while stuck in a traffic jam or when looking all over the city for an available spot with charging station. While stressing his case to its colleagues at the end of the day, his supervisor introduces the Smart Parking app, **"SPARK"**, a user-friendly EV parking application that will estimate the optimal route for anyone who is looking for a parking spot, taking multiple parameters into account. Most importantly, besides helping the user to find a desired charging station, the user contributes to the municipality's planning process by providing realtime information. It uses the departure, destination and preferences data of each user to determine deficiencies and hot-spots concerning EV charging stations and designated parking spaces. Freddy likes the convenience of having an app to find a charging station, and would happily contribute in making Rotterdam even more EV-friendly! Freddy happily installs the new app and puts it to work.

**SPARK** will find charging stations nearby your desired destination and provides additional data that helps the user to pick a suitable spot. Primarily, after installing, the user creates an account and fills in primary information:
* Home address
* Availability of private charging availability (Yes/No/Shared)
* Work address
* Availability of private charging availability (Yes/No/Shared)

After creating an account, the app tracks the user's destination and shows the area. To navigate, Freddy selects the search bar and enters "Markthal" as his destination. The app shows a map of the area around the Markthal, indicating all parking spots equipped with charging stations. Freddy can now see all spots and the app shows which are occupied and which are available. He picks the nearest charging station at the end of the street _Zijl_ and views the information that is provided by the app: 
* Free parking spots: 1
* Travel time: 15 minutes
* E.T.A.: 18:10
* Max parking duration: -
* Costs: 3,80 €/hour

The travel time of 15 minutes is well within his range and the location is fine, but Freddy will look further, for he might find cheaper spots available. After scanning a few spots, he finds another available station at the _Pannekoekstraat_. The spot is cheaper and just a few minutes away! 
* Free parking spots: 1
* Travel time: 20 minutes
* E.T.A.: 18:15
* Max parking duration: 2 hours
* Costs: 3,10 €/hour

Since Freddy doesn't need more than 2 hours, the travel time is still within his range and the spot is cheaper, he selects this spot instead! The app generates the route and Freddy sets off. He arrives well in time at the charging station, and at that moment, the app prompts the user to evaluate (rate) the spot on a 1 to 5 star scale according to his primary wishes. Freddy is satisfied enough, but would've liked a spot closer to his destination even more, so he rates the spot with 4 stars. He connects his vehicle and walks, relaxed and satisfied, towards the Markthal.

After taking his time to buy everything he needs to prepare a lovely meal later at home, Freddy arrives at his sufficiently charged car and drives back home.

### User experience workflow
In the figure below, the user experience workflow is shown. The user line shows the input of the user and how this influences the apps calculations. The Databases that are used by **SPARK** are also indicated as _GEO Database_, _PARK Database_ and the _TRAFFIC Database_. The _GEO Database_ is the geographical database, which provides roads data. The _PARK Database_ provides parking data that is used to find open parking spots with charging stations. The _TRAFFIC Database_ provides data about estimated travel times per road section per moment of the day.

![SPARK User experience workflow](https://raw.githubusercontent.com/basvantol/2017_Group13_Spark/master/UXWv3.png)

### GUI concept
The GUI concept focusses on usability and simplicity. Aesthetically, it is intended to be welcoming and non-distracting. There are 3 main views: _Account-_, _Selection-_, _Routing-_ and _Rating-view_. The _Account-view_ is where the user initially provides his personal data (home and work addresses and corresponding charging facilities). The _Selection-view_ is for selecting a destination. The user can insert his or her desired destination and the app will show the nearest charging stations, which can be selected by the user. The _Routing-view_ is for selecting a spot and to help navigate to that spot. The _Rating-view_ is to store the user experience ratings, which can be used for decision makers to provide information for future investments.

From left to right: _Start screen_, _Account-view_, _Selection view_, _Routing-view_ and _Rating-view_.
![SPARK Screenshots](https://github.com/basvantol/2017_Group13_Spark/blob/master/GUI%20Sketches/GUI%20Screens.png)

### Actual GUI and application windows

figures