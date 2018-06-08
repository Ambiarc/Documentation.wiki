## Create Map Label

This method will create a MapLabel based on the provided MapLabelType and properties. The callback will return the MapLabel ID so that it can be referenced and accessed for further Ambiarc actions.

`createMapLabel(MapLabelType, MapLabelProperties, Callback)`

#### MapLabelType
The Ambiarc SDK provides a convenience object that has available MapLabel types already defined (Ambiarc.mapLabel.x).

| Type | Description |
| ---- | ----------- |
| Icon | A MapLabel with an image and no text element. Icon image asset can be defined through either one of the built-in icons, providing a URL to one, or by sending one as a base64 string. |
| Text | A MapLabel with text only. No images are available on this type of map label. |
| IconWithText | A MapLabel that contains both Text and an Icon |

#### MapLabelProperties
The MapLabelProperties specifies properties that determine the labels position and behavior.

| Field | Required | Type | Description | Notes |
| ----- |:--------:|:----:| ----------- | ----- |
| buildingId | `Optional` | string | The ID of the building the map label will appear in. | Must be assigned to position Maplabel indoors |
| floorId | `Optional` | string | The ID of the Floor the MapLabel will appear on. | Must be assigned to position Maplabel indoors |
| latitude | `Optional` | double | The real world latitude position the map label will appear at. | Use if you are not going to use scene_position.
| longitude | `Optional` | double | The real world longitude position of the map label will appear at. | Use if scene_position will not be used. |
| scenePosition | `Optional` | { <br/>&nbsp;x:float, <br/>&nbsp;y:float, <br/>&nbsp;z:float } | Positions the map label based on Ambiarc's coordinates | Use if longitude and longitude will not be used. |
| category | `Required` | string | Used to determine the priority level of the POI. | Category priority levels are defined in AmbiarcPOIPriority.json.
| height | `Optional` | float | Used to position the MapLabel on the y-axis. By default, the MapLabel will be positioned at ground level of the Level. | Only use if you need the MapLabel to appear at a different height than the floor it is on.
| showOnCreation | `Required` | bool | If true the MapLabel will instantly appear on creation. Otherwise, the MapLabel will remain in a hidden state. | |
| showTooltip | `Required` | bool | If true the MapLabel will show the default tooltip when clicked on. |  |
| tooltipTitle | `Optional` | string | The title of the default tooltip. | Required if showTooltip is set to true
| location | `Optional` | string | Determines how Ambiarc will retrieve the Icon asset. `URL` specifies a remote asset, `Default` specifies the use of default assets, `Base64` specifies the asset resource will be provided as a Base64 encoded string  | Further info regarding asset location of the asset within partialPath. |
| partialPath | `Optional` | string | Used to specify the location of the asset. The value should be set according to the asset location type. A URL, Base64 string, or a default icon specifier can be used. |  |
| fontSize | `Optional` | int | Sets text label font size | Currently only used for text MapLabel
| label | `Optional` | string | Sets the text value for the MapLabel | Currently only used for text MapLabel |
| mapLabelId | `Optional` | string | Sets the ID for the label. | Use this if you would like to use your own ID to reference the MapLabel |
| outside | `Optional` | bool | Specifies if this Map Label is outside |  |


#### Callback
The callback will be called the MapLabel has been added. The callback accept one argument being a string the represents the MapLabel's ID and will be needed to make modifications to the MapLabel.

#### Default Icons
Default icons will used based on category within MapLabelProperties.

![](http://ambiarc.com/images/map-icons.jpg)

| Name | Name | Name |
| - | - | - |
| Baggage | Bicycle | Boat |
| Bus | Camera | Campsite |
| Charging | Coat Check | Currency Exchange |
| ATM | Elevator | Entrance |
| Escalator | Exit | Food |
| Gas | Hair | Hiking |
| Information | Mail | Meditation |
| Mothers Room | Parking | Question |
| Restroom | Restroom Mens | Restroom Womens |
| Stairs | Star | Table |
| Telephone | Theater | Tickets |
| Walkway | Water | Artwork |
| Building | Closed | Dog |
| Bidirectional Elevator | Tours |

#### Example
```
     var ambiarc = //...
     var MapLabelProperties = {
        buildingId: 'B00001',
        floorId: 'L001',
        latitude: 37.874,
        longitude: -130.762,
        category: 'Label',
        location: 'URL',
        label: key,
        partialPath: 'http://localhost:8000/img/dot_red@2x.png',
        showOnCreation: true
      };
      ambiarc.createMapLabel(ambiarc.mapLabel.Icon, MapLabelProperties, (labelId) => {
         //store ID for later
      });
```

## Update Map Label

This method will update an existing MapLabel.

`updateMapLabel(MapLabelID, MapLabelType, MapLabelProperties)`

__See *Create Map Label* more information on *MapLabelType* and *MapLabelProperties*__

## Smooth Update Map Label Position

This method will update an existing MapLabels latitude and longitude position only with a smooth visual animation.

`SmoothUpdateMapLabelPosition(MapLabelID, Latitude, Longitude, Duration)`

| Field | Required | Type | Description |
| ----- |:--------:|:----:| ----------- |
| MapLabelId | `Required` | string | The MapLabelID returned from `createMapLabel`
| Latitude | `Required` | double | The latitude position of where the Map Label should animate to
| Longitude | `Required` | double | The longitude position of where the Map Label should animate to
| Duration | `Required` | double | The duration of the animation between the map labels current point and the supplied latitude and longitude

## Hide Map Label
This method will hide a MapLabel without destroying it.

`hideMapLabel(MapLabelId, Immediate)`

#### Parameters

| Field | Required | Type | Description |
| ----- |:--------:|:----:| ----------- |
| MapLabelId | `Required` | string | The MapLabelID returned from `createMapLabel`
| Immediate | `Required` | bool | Indicates weather the MapLabel is hidden without an animation


## Show Map Label

This method will show a hidden MapLabel.

`showMapLabel(MapLabelId, Immediate)`

#### Parameters

| Field | Required | Type | Description |
| ----- |:--------:|:----:| ----------- |
| MapLabelId | `Required` | string | The MapLabelID returned from `createMapLabel`
| Immediate | `Required` | bool | Indicates weather the MapLabel is hidden without an animation

## Destroy Map Label

This method will remove the specified MapLabel. The MapLabel cannot be shown again.

`destroyMapLabel(MapLabelID)`

#### Parameters

| Field | Required | Type | Description |
| ----- |:--------:|:----:| ----------- |
| MapLabelId | `Required` | string | The MapLabelID returned from `createMapLabel`

## Load Remote MapLabels
Loads MapLabels from a remote location and renders them on the map. A promise that will resolve to a list of MapLabels is returned with their Ambiarc ID's set for reference.

`loadRemoteMapLabels(URL, FetchParams)`

#### URL
The URL must point to a GeoJSON formatted file.

#### FetchParams
A set of params that will be passed to [fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch).
