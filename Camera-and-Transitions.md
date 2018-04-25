## Focus on Map Label

This method will transition to the current context of the specified the MapLabel.

`focusOnMapLabel(MapLabelID, CameraMotionId)`

#### Parameters

| Field | Required | Type | Description | 
| ----- |:--------:|:----:| ----------- | 
| MapLabelId | `Required` | string | The MapLabelID returned from `createMapLabel`
| CameraMotionId | `Optional` | int | This value can be used to track when the camera has completed its motion to the MapLabel. Subscribe to `CameraMotionCompleted` to be notified of the completion.

## Focus on Floor
This method brings the camera to the context of the giving floor.

`focusOnFloor(BuildingId, FloorId, CameraMotionId)`

#### Parameters

| Field | Required | Type | Description | 
| ----- |:--------:|:----:| ----------- | 
| BuildingId | `Required` | string | The ID that specifies the building.
| FloorId | `Required` | string | The ID that specifies the floor. 
| CameraMotionId | `Optional` | int | This value can be used to track when the camera has completed its motion to the MapLabel. Subscribe to `CameraMotionCompleted` to be notified of the completion.

## View Floor Selector
Enters the floor selector for the specific building.

`viewFloorSelector(BuildingId, CameraMotionId)`

#### Parameters

| Field | Required | Type | Description | 
| ----- |:--------:|:----:| ----------- | 
| BuildingId | `Required` | string | The ID that specifies the building.
| CameraMotionId | `Optional` | int | This value can be used to track when the camera has completed its motion to the MapLabel. Subscribe to `CameraMotionCompleted` to be notified of the completion.

## Rotate Camera
Rotates the camera.

`rotateCamera(rotationAmountInDegrees, Duration)`

## Zoom Camera
Zooms the camera.

`rotateCamera(NormalizedZoomIncrement, Duration)`