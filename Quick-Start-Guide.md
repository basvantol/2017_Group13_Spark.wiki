## Setting up SPARK

SPARK is a QGIS plugin and therefore requires a working version of QGIS (preferably version 2.18). To deploy the plugin, the next steps will have it working:

1. Download _2017_Group13_SPARK.zip_ from the GitHub release.
2. Copy the entire unzipped folder (SPARK).
3. Paste the entire folder in your QGIS plugins directory: _User/_qgis2/python/plugins/_.
4. Start QGIS.
5. Go to _Plugins > Manage and Install Plugins... > Settings_ and select _Show also experimental plugins_.
5. Go to _Plugins > Manage and Install Plugins... > Installed_ and make sure **SPARK** is checked.
6. Start **SPARK** by clicking its Icon in the toolbar or via the Plugins dropdown menu.

## Login or Register account

Upon startup, **SPARK** will always show the _Login_ tab first, along with the map. The map shows all the roads in Rotterdam, the cities boundaries and the parking locations. The colours and numbers represent the availability of charging stations: The number of available spots are shown and for easy spotting, locations with many available stations left have a green symbol, whereas low numbers are represented by a red symbol. The _Login_ tab is the area where you can insert an already existing username to bypass the Account form. However, the app does require each unique user to register so upon first startup, click _Register_ instead to go to the _Account_ tab. Fill out the form to register yourself and to provide your personal information. Your data will be saved and for each future usage of the app, you will be able to login by entering your name at the _Login_ section on startup.

**SPARK** will enable buttons and tabs only when all information is provided, so don't worry about providing errors! Also upon logging in, you will notice not to be able to login when entering a non existing username.

![SPARK Login](https://github.com/basvantol/2017_Group13_Spark/blob/master/Screenshots/ScrLogin.png)
**Figure 2 - Login screen**

![SPARK Register](https://github.com/basvantol/2017_Group13_Spark/blob/master/Screenshots/ScrAccount.png)
**Figure 3 - Account screen**

## Routing

After having completed the previous steps, you will arrive at the _Destination_ tab. Here you can assign the application to create a route to your desired destination. Routing goes according to the following steps:

1. Click the _Starting point_ button.
2. Click on your current location (Departure) on the map.
3. Click the _Destination_ button.
4. Click on your desired destination on the map.
5. Click the _Show route_ button to generate the shortest route to your desired location.
6. Upon arrival, continue with Rating by clicking the _Rate spot_ button.

Again, these steps will become more self-explanatory upon usage. The app will only enable the next buttons when the previous step is completed, meaning you cannot show a route when you have not selected your destination yet. Additionally, the _Destination_ tab provides the opportunity to re enter your user info when you want to edit your account.

![SPARK Routing](https://github.com/basvantol/2017_Group13_Spark/blob/master/Screenshots/ScrDestination.png)
**Figure 4 - Destination screen**

## Rating

The _Rating_ tab is fairly simple. When arrived at the location, rate your experience on a scale of 1 to 5, where 5 represents the user being perfectly satisfied and 1 represents the user to be completely disappointed. To complement your rating, checkboxes are added to select relevant reasons of your judgement. These checkboxes represent the following criteria:

- Accessability: The charging station(s) at the chosen destination are very easy to find (5) or very much hidden (1).
- Location: The exact location of the spot was exactly where you wanted to go (5) or far from your desired destination (1).
- Quantity: There are more than enough charging stations available to cope with the corresponding demand (5) or there are way too little (1).
- Condition: The charging stations function very well and are in great state (5) or they are broken (1).

After completing the survey, click the _Confirm_ button to save your evaluation.

![SPARK Rating](https://github.com/basvantol/2017_Group13_Spark/blob/master/Screenshots/ScrRating.png)
**Figure 5 - Rating screen**