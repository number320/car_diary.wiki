Let's collect here the ideas and provide some structure.

# Base structure

Main components:
* Data input
* Data model
* Data output

# Definition of main components

## Data input
Following input elements are required:
* fuel consumption calculation
* * fuel quantity (double l or gal) (I want to have an option to change the currency and dimensions type in option screen in the future - metric or imperial)
* * distance from the last refueling (double, km or ml)
* * total distance (double, km or ml)
* * price per litre or gallon (double, lv\eur)
* * total price (double, lv\eur)
* vehicle information
* * producer (String)
* * modell (String)
* * VIN id (String)
* * engine info (type of fuel, volume, others) in progress
* * tank volume (int, l)
* owner information
* * name (String, fname + lname or nickname)
* * e-mail address (String, if you want to recive an e-mail reminder or report) in progress

## Data output
* owner + vehicle information (producer, model, VIN...) + actuall date is a header in all types
* list of all refuling or last 3 refueling (tables? suitable for sending to the e-mail and printing)
* diagram with bars (x axis - actuall range + date of refuel, y axis - consumption)
* diagram with curls (Като синусоида)
* options to share in social media (all types results)

## Data model
See [Data Model](https://github.com/number320/car_diary/wiki/Data-Model)

## Screens
Start screen:  
![Start screen](https://github.com/number320/car_diary/blob/master/documents/pictures/FirstScreen.jpg)  
Car details screen:  
![Car details](https://github.com/number320/car_diary/blob/master/documents/pictures/SecondScreen.jpg)  
Owner details screen:
![Owner details](https://github.com/number320/car_diary/blob/master/documents/pictures/PersonScreen.jpg)
Engine info screen:
![](https://github.com/number320/car_diary/blob/master/documents/pictures/EngineScreen.jpg)
Tyre info screen:
![](https://github.com/number320/car_diary/blob/master/documents/pictures/TyreScreen.jpg)
Refuel screen:
![](https://github.com/number320/car_diary/blob/master/documents/pictures/RefuelScreen.jpg)
Result screen:
![](https://github.com/number320/car_diary/blob/master/documents/pictures/ResultScrren.jpg)