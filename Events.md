## Register For Event

This method will register the specified callback/delegate to receive notifications for the specified event. See *EventTypes* for more info on events.
`registerForEvent(EventType, Callback)`

#### EventType

The Ambiarc SDK provides a convenience object that has available types already defined (Ambiarc.eventLabel.x).

| Type | Description | Event Parameters |
| ---- | ----------- | ---------------- |
| FloorSelectorEnabled | The map has entered floor selector mode | Event(string), BuildingID(string) |
| FloorSelectorDisabled | The map has exited floor selector mode | Event(string), BuildingID(string) |
| FloorSelected | A Floor was selected | Event(string), BuildingID(string), FloorID(string) |
| FloorSelectorFloorFocusChanged | The floor selector shifted its current focused floor | Event(string), BuildingID(string), PreviousFloor(string), NewFloor(string)|
| MapLabelSelected | A MapLabel was selected | Event(string), mapLabelId(int), customProperties(object) |
| BuildingSelected | A Building was selected | Event(string), BuildingID(string) |
| CameraMotionStarted | The current camera position is starting to shift | Event(string), motionId(int) |
| CameraMotionCompleted | Current movement of the camera has completed | Event(string), motionId(int) |
| CameraRotateStarted | A camera rotate event started | Event(string) |
| CameraRotateCompleted | A camera rotate event ended | Event(string) |
| CameraZoomStarted | A camera zoom event started | Event(string) |
| CameraZoomCompleted | A camera zoom event ended | Event(string) |
| StartedEnteringOverheadCamera | Entering camera into overhead mode started  | Event(string) |
| CompletedEnteringOverheadCamera | Entering camera into overhead mode  completed | Event(string) |
| StartedExitingOverheadCamera | Started exiting camera from overhead mode   | Event(string) |
| CompletedExitingOverheadCamera | Completed exiting camera from overhead mode  | Event(string) |
| FocusAndZoomTransitionStarted | Focus and zoom started  | Event(string) |
| FocusAndZoomTransitionCompleted | Focus and zoom ended  | Event(string) |
| BuildingExitCompleted | The camera has exited a building | Event(string) |
| RightMouseDown | Right mouse click on on the map. | Event(string) |
| AmbiarcAppInitialized | The application has initialized | Event(string)|
| StartedLoadingMap | The map started to load | Event(string)|
| FinishedLoadingMap | The map completed loading| Event(string)|

#### Callback
The callback will be called on every occurrence of the specified events. Some events will provide an event item as a parameter to this callback.

#### Example
```
 var EventHandler = function(event) {
 }
 var ambiarc = //...
 ambiarc.registerForEvent(ambiarc.eventLabel.FloorSelectorEnabled, EventHandler);
```
## Unregister For Event

This method will unregister the specified callback/delegate to receive notifications for the specified event. See *EventTypes* for more info on events.

`unregisterEvent(EventType, Callback)`

__See *Register For Event* for more information on EventType and Callback__

#### Example
```
 var EventHandler = function(event) {
 }
 var ambiarc = //...
 ambiarc.unregisterEvent(ambiarc.eventLabel.FloorSelectorEnabled, EventHandler);
```
