## Get All Buildings
This method returns an array of all buildings in the map.

`getAllBuildings(Callback)`

#### Callback
The callback will be executed with an array of strings that denote the BuildingID's of all buildings.

## Get All Floors
This method retrieves a list of floors found within the building that has the matching buildingId. Floors are returned in the callback as a parameter.

`getAllFloors(BuildingId, Callback)`

#### Parameters

| Field | Required | Type | Description |
| ----- |:--------:|:----:| ----------- |
| BuildingId | `Required` | string | The ID that specifies the building.
| Callback | `Required` | function | A callback function that is called with the floors returned.

#### Floors
| Field | Required | Type | Description | Notes |
| ----- | -------- | ---- | ----------- | ----- |
| id | *Required* | string | The ID of the floor | This value is provided by the SDK |
| positionIndex | *Required* | int| The ordinal position of the floor | This value is provided by the SDK |
| positionName | *Required* | string | The typed name of the ordinal position | This value is provided by the SDK |

## Get Current Floor
This method returns the current buildings currently focused floor if applicable in the callback.

`getCurrentFloor(Callback)`

#### Callback
The callback will be executed with the current floor as a parameter.

## Get Map Position At Cursor

This method will return the world position thats under the cursors current position. This can be used to position MapLabels dynamically.

`getMapPositionAtCursor(CoordType, Callback)`

| Field | Required | Type | Description |
| ----- |:--------:|:----:| ----------- |
| CoordType | `Required` | string | Specify the type of coordinates to return to callback. `gps` vs `world` .
| Callback | `Required` | int | This function will be called with the coordinates.

#### Example
```
    // ambiarc.getMapPositionAtCursor((vector3) => {
    ambiarc.getMapPositionAtCursor(ambiarc.coordType.gps, (latlon) => {

        var mapLabelInfo = {
            buildingId: mainBldgID,
            floorId: currentFloorId,
            latitude: latlon.lat,
            longitude:latlon.lon,
            label: 'Ambiarc Text Label: ' + poisInScene.length,
            fontSize: 24,
            category: 'Label',
            showOnCreation: true,
            type: 'Text',
            showToolTip: false,
            tooltipTitle: '',
            tooltipBody: ''
        };
```

## Hide Loading Screen
Hides the loading screen.

`hideLoadingScreen()`

## Set Map Asset Bundle URL
Sets the base location of the where the map files are located.

`setMapAssetBundleURL(AssetBundleURL)`

## Load Map
Loads the specified map.

`loadMap(MapName)`


## Get Canvas Position At World Position
Get the pixel position of a point on the map.

`getCanvasPositionAtWorldPosition(latitude, longitude, callback)`


## Get Canvas Position At World Position Indoor
Get the pixel position of a point on the map.

`getCanvasPositionAtWorldPositionIndoor(latitude, longitude, buildingID, floorID, callback) `



