Freddy Jupyter lives in Amsterdam and works in Rotterdam. Because of the responsible nature of his firm combined with his recent promotion, his company has provided him with an electric BMW i3. Today is a Friday, and because of the regular Friday afternoon drinks, a lot of people showed up at the firm. All parking spots that are equipped with charging stations were taken, but Freddy will still need some additional power to secure his drive back home.

Freddy realises that the municipality of Rotterdam has had the ambition to install many charging stations and to improve facilities for electric vehicles in the city centre and he is considering to combine his problem with going shopping after work on a Friday evening. Unfortunately, Rotterdam is very busy, making Freddy fear that he might run out of power while stuck in a traffic jam or when looking all over the city for an available spot with charging station. While stressing his case to its colleagues at the end of the day, his supervisor introduces the Smart Parking app, **"SPARK"**, a user-friendly EV parking application that will estimate the optimal route for anyone who is looking for a parking spot, taking multiple parameters into account. Most importantly, besides helping the user to find a desired charging station, the user contributes to the municipality's planning process by providing realtime information. It uses the departure, destination and preferences data of each user to determine deficiencies and hot-spots concerning EV charging stations and designated parking spaces. Freddy likes the convenience of having an app to find a charging station, and would happily contribute in making Rotterdam even more EV-friendly! Freddy happily installs the new app and puts it to work.

**SPARK** will find charging stations nearby your desired destination and provides additional data that helps the user to pick a suitable spot. Primarily, after installing, the user creates an account and fills in primary information:
* Home address
* Availability of private charging availability (Yes/No/Shared)
* Work address
* Availability of private charging availability (Yes/No/Shared)



 Freddy enters "Markthal" and the app shows a map of the area around the Markthal, indicating all parking spots. It shows all parking spots, but Freddy spots some EV charging stations between them! To clear this all up, he selects settings and checks the box _EV_. The app now shows charging stations only! Freddy picks the nearest charging station at the end of the street _Zijl_ and the app finds the quickest route to the spot. The route bypasses most of the heavy traffic, but indicates some traffic intensity on a few sections and estimates how long it would take him to get to the parking spot. The duration and distance are well within Freddy's range and just to be sure, he quickly checks the additional info that is provided. When selecting a spot, **SPARK** pops up a small box that indicates the _nr of free parking spots_, the _route duration_, the _E.T.A._, the _max park time_, and the _parking costs per hour_. He finds out that the costs of this parking spot are quite high and he wants to know if there is a cheaper alternative nearby. He browses through the options and finds one slightly cheaper just a few minutes away at the _Pannekoekstraat_. Since this still remains well within his range, this spot will be the one. Freddy follows the route and he arrives well in time at the charging station, connects his vehicle and walks, relaxed and satisfied, towards the Markthal.

After taking his time to buy everything he needs to prepare a lovely meal later his wife and himself, Freddy arrives at his sufficiently charged car and drives back home.

### User experience workflow
In the figure below, the user experience workflow is shown. The user line shows the input of the user and how this influences the apps calculations. The Databases that are used by **SPARK** are also indicated as _GEO Database_ and _PARK Database_. The _GEO Database_ is the geographical database, which provides map and (live) traffic data. The _PARK Database_ provides live parking data that is used to find open parking spots and to distinct charging stations from normal parking spots.

![SPARK User experience workflow](https://raw.githubusercontent.com/basvantol/GEO1005-Bas-Freek/master/UXW.png)


# EDIT:
Urban planning aspect:
1. Collaborative planning
2. Users share personal data by creating account:
* Home address
* Availability of private charging station at home
* Work address
* Availability of private charging station at work
3. When used, users primarily add information:
* Destination --> Is used to gather data about desired destinations, creating "hotspots" et cetera.
* Charging station choice
* When nothing found (or undesirably far away): suggest desired location
4. "Post" journey:
* Rating of parking experience (1 tot 5)
* IF rating < 3 --> ask if the issue is QUANTITY at that location.
* IF NO --> suggest location for charging spot.