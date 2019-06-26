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
`clearDirections()`

## Update Handicap Level 
UpdateHandicapLevel will force getDirections to use only accessible routes. Valid values are 'Full' and 'None'.

`UpdateHandicapLevel(HandicapLevel)`

#### HandicapLevel

| Field | Required | Type | Description | 
| ----- |:--------:|:----:| ----------- | 
| Full | `Required` | string| Stairs and Elevators will not be traversed |
| None | `Required` | string |  All routes can be traversed |