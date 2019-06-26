

     this.UpdateHandicapLevel = function(handicapLevel)
    UpdateHandicapLevel will force getDirections to use only accessible routes. Valid values are 'Full' and 'None'

 

    this.getCameraRotation = function (callback) 
    getCameraRotation gets the current absolute rotation of the camera where 0 is north. 

 

    this.setCameraRotation = function (degrees, duration)
    Sets the current absolute rotation of the camera. Accepts a float value for degrees and float value for duration in seconds. 




## Get Directions
getDirections will draw directions between two points on the map. Accepts starting and ending positions and a callback to return a set of turn by turn instructions.

`getDirections(startingBuilding, startingLevel, startingLatitude, startingLongitude, endingBuilding, endingLevel, endingLatitude, endingLongitude, callback ) `

| Field | Required | Type | Description | 
| ----- |:--------:|:----:| ----------- | 
| startingBuilding| `Required` | string | The building ID for the starting point |
| startingLevel| `Required` | string| The level ID for the starting point |
| startingLatitude| `Required` | float | The latitude value for the starting point  |
| startingLongitude| `Required` | float | The longitude value for the starting point |
| endingBuilding| `Required` | string | The building ID for the ending point |
| endingLevel| `Required` | string| The level ID for the ending point  |
| endingLatitude| `Required` | float | The latitude value for the ending point  |
| endingLongitude| `Required` | float | The longitude value for the ending point |
| callback | `Required` | function | This function will be called with the directions.|

## Clear Directions

clearDirections removes the current rendered onscreen navigation.
 clearDirections() 
`clearDirections()`

## Destroy Heatmap
This method will destroy the existing heatmap.
`destroyHeatmap()`

## Add Raindrop
This method will create a raindrop at the specified point

`addRaindrop(Latitude, Longitude, BuildingID, FloorID, {r: Red(0-1), g: Green(0-1), b: Blue(0-1)}, DurationInSeconds)`
