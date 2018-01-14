## Use case
Freddy Jupyter lives in Amsterdam and works in Rotterdam. Because of the responsible nature of his firm combined with his recent promotion, his company has provided him with an electric BMW i3. Today is a Friday, and because of the regular Friday afternoon drinks, a lot of people showed up at the firm. All parking spots that are equipped with charging stations were taken, but Freddy will still need some additional power to secure his drive back home.

Freddy realises that the municipality of Rotterdam has had the ambition to install many charging stations and to improve facilities for electric vehicles in the city centre and he is considering to combine his problem with going shopping after work on a Friday evening. Unfortunately, Rotterdam is very busy, making Freddy fear that he might run out of power while stuck in a traffic jam or when looking all over the city for an available spot with charging station. While stressing his case to its colleagues at the end of the day, his supervisor introduces the Smart Parking app, **"SPARK"**, a user-friendly EV parking application that will estimate the optimal route for anyone who is looking for a parking spot, taking multiple parameters into account. Most importantly, besides helping the user to find a desired charging station, the user contributes to the municipality's planning process by providing realtime information. It uses the departure, destination and preferences data of each user to determine deficiencies and hot-spots concerning EV charging stations and designated parking spaces. Freddy likes the convenience of having an app to find a charging station, and would happily contribute in making Rotterdam even more EV-friendly! Freddy happily installs the new app and puts it to work.

**SPARK** will find charging stations nearby your desired destination and provides additional data that helps the user to pick a suitable spot. Primarily, after installing, the user creates an account and fills in primary information:
* Name
* Home address
* Availability of private charging availability (Yes/No/Shared)
* Work address
* Availability of private charging availability (Yes/No/Shared)

After creating an account, the user can enter his name each time on startup to skip the registration process. To navigate, the app shows Freddy the Destination screen. The app canvas shows the map of the Rotterdam city centre, indicating all available and occupied charging stations. First he needs to tell the app where he is by selecting _starting point_ and clicking on his current location on the canvas. He wants to go to the "Markthal", so he selects _Destination_ and clicks on the nearest, best available charging location, indicated by a green symbol. Freddy picks the available station at the _Pannekoekstraat_ and the app shows the quickest route to the spot. He sets off to follow the indicated route. 

Freddy arrives well in time at the charging station, and at that moment, the app prompts the user to evaluate (rate) the spot on a 1 to 5 star scale according to his primary wishes. Freddy is satisfied enough, but would've liked a spot closer to his destination even more, so he rates the spot with 4 stars and selects location as a reason. He connects his vehicle and walks, relaxed and satisfied, towards the Markthal.

After taking his time to buy everything he needs to prepare a lovely meal later at home, Freddy arrives at his sufficiently charged car and drives back home.

## User experience workflow
In the figure below, the user experience workflow is shown. The user line shows the input of the user and how this influences the apps calculations. The Databases that are used by **SPARK** are also indicated as _GEO Database_, _PARK Database_ and the _ROADS Database_. The _GEO Database_ is the geographical database, which provides base map data. The _PARK Database_ provides parking data that is used to find open parking spots with charging stations. The _ROADS Database_ provides data about roads and is used to generate the route.

![SPARK User experience workflow](https://raw.githubusercontent.com/basvantol/2017_Group13_Spark/master/UXD.png)
**Figure 7 - SPARK User experience workflow**

## GUI concept
The GUI concept focusses on usability and simplicity. Aesthetically, it is intended to be welcoming and non-distracting. There are 3 main views: _Account-_, _Selection-_, _Routing-_ and _Rating-view_. The _Account-view_ is where the user initially provides his personal data (home and work addresses and corresponding charging facilities). The _Selection-view_ is for selecting a destination. The user can insert his or her desired destination and the app will show the nearest charging stations, which can be selected by the user. The _Routing-view_ is for selecting a spot and to help navigate to that spot. The _Rating-view_ is to store the user experience ratings, which can be used for decision makers to provide information for future investments.

![SPARK Screenshots](https://github.com/basvantol/2017_Group13_Spark/blob/master/GUI%20Sketches/GUI%20Screens.png)
**Figure 8 - SPARK original GUI concept sketches**

## Actual GUI and application windows
**SPARK** has several tabs that are to be used in different stages. Each time one tab is used and the entries and selections are confirmed, the app automatically switches to the next tab and disables any other tab than the one that represents the next step. An example of the complete programme are shown below:

![SPARK Screenshot Rating](https://github.com/basvantol/2017_Group13_Spark/blob/master/Screenshots/ScrRating.png)
**Figure 9 - SPARK Screenshot**

![SPARK GUI screens](https://github.com/basvantol/2017_Group13_Spark/blob/master/Screenshots/Gui's.png)
**Figure 10 - All GUI input tabs**