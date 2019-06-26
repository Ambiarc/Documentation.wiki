## Focus on Map Label

This method will transition to the current context of the specified the MapLabel.

`focusOnMapLabel(MapLabelID, CameraMotionId)`

#### Parameters

| Field | Required | Type | Description |
| ----- |:--------:|:----:| ----------- |
| MapLabelId | `Required` | string | The MapLabelID returned from `createMapLabel`
| CameraMotionId | `Optional` | string | This value can be used to track when the camera has completed its motion to the MapLabel. Subscribe to `CameraMotionCompleted` to be notified of the completion.

## Focus on Floor
This method brings the camera to the context of the giving floor.

`focusOnFloor(BuildingId, FloorId, CameraMotionId)`

#### Parameters

| Field | Required | Type | Description |
| ----- |:--------:|:----:| ----------- |
| BuildingId | `Required` | string | The ID that specifies the building. |
| FloorId | `Required` | string | The ID that specifies the floor. |
| CameraMotionId | `Optional` | string | This value can be used to track when the camera has completed its motion to the MapLabel. Subscribe to `CameraMotionCompleted` to be notified of the completion. |

## Exit Building
Exits a the current building, if building is selected.

`exitBuilding(CameraMotionId)`


## View Floor Selector
Enters the floor selector for the specific building.

`viewFloorSelector(BuildingId, CameraMotionId)`

#### Parameters

| Field | Required | Type | Description |
| ----- |:--------:|:----:| ----------- |
| BuildingId | `Required` | string | The ID that specifies the building.
| CameraMotionId | `Optional` | string | This value can be used to track when the camera has completed its motion to the MapLabel. Subscribe to `CameraMotionCompleted` to be notified of the completion.

## Rotate Camera
Rotates the camera.

`rotateCamera(rotationAmountInDegrees, Duration)`

## Set Camera Rotation
Rotates the camera to an absolute degrees.

`setCameraRotation(degrees, duration)`


## Get Camera Rotation
Gets the camera absolute rotation.

`getCameraRotation(callback)`

## Zoom Camera
Zooms the camera.

`zoomCamera(NormalizedZoomIncrement, Duration)`

## Get Current Normalized Zoom Level
Gets the current normalized zoom level.

`getCurrentNormalizedZoomLevel(callback)`


## Focus On LatLon And Zoom To Height
Moves the camera to a position and sets its height above the ground. 

`focusOnLatLonAndZoomToHeight(buildingId, floorId, lat, lon, heightAboveFloor)`

## Track Map Label
Pins the camera to a Map Label and follows it.

`TrackMapLabel(MapLabelId, Height, FollowSpeed)`

#### Parameters

| Field | Required | Type | Description |
| ----- |:--------:|:----:| ----------- |
| MapLabelId | `Required` | string | The ID that specifies the Map Label to track.
| Height | `Optional` | int | The height above Map Label the camera should be.
| FollowSpeed | `Optional` | int | The speed at which the camera will follow the Map Label.

## Stop Tracking Map Label
Stops tracking the current Map Label.

`StopTrackingMapLabel()`
