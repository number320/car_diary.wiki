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
* * fuel quantity (double l/km or ml/gal)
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
owner + vehicle information (producer, model, VIN...) is a header in both types


## Data model
Will be defined at later point
