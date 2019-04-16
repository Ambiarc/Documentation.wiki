* **Floor Selector Available**: Informs Ambiarc if the building should display the floor selector view. Recommended to only be used when the map is just an isolated floor.
* **Floor Selector Distance Offset**: Sets the distance between floors when in the floor selector view.
* **Floor Selector Offset Tween Length In Seconds**: The time it will take to tween to an isolated floor from the floor selector view.
* **Additional Distance Between Floors When Isolated**: The additional distance, on top of the distance already added when entering the floor selector view, that the floors will move apart from when entering an isolated view of a floor.
* **Floor Selector View**: A transform that can be set that Ambiarc will move the camera to when entering the floor selector.
* **Roof**: If the building has a roof, a floor that is not isolatable, this will make it so the roof moves and hides when entering a floor selector view or isolating to a floor.
* **Id**: The unique id set by you that Ambiarc will use to access the building through it's many methods.
* **Use Floor Selector View Transform**: If true this will cause the **Floor Selector View** transform to be used instead of calculating where the camera should go when entering the floor selector view.
* **Floor Selection Camera Angle**: The x-axis angle of the camera when in the floor selector view.
* **Camera Distance Above Center Of Floor**: The camera distance above the focused floor when in the floor selector view.
* **Camera Distance Back From Center Of Floor**: The camera distance back from the center of the floor when in the floor selector view
* **Camera Rotation Around Center Of Floor:** The orbit location the camera will move to around the building when in the floor selector view.
* **Scroll Wheel Sensitivity**: How much scrolling is required to change the focused floor when in the floor selector view.
** Example: Scrolling up on the scroll wheel a certain amount will cause the focused floor to go up a level in the floor selector view.
* **Floor Selector POI Distance Offset**: How high above the floor when in the floor selector view the POIs will appear at.
* **End of Zoom Distance From Top Of Building**: Sets how much distance is there between the top of the building and the camera when fully zoomed in.
* **Floor Selector POI Fade Distance**: How much a focused floor has to move before the POIs of that floor fully disappear.
* **Size Of Center Floor Selector Selection Area**: When in the floor selector view the screen essentially becomes 3 invisible buttons, where clicking any area of the top of the screen will change the focused floor to the next level of building, clicking any area of the bottom of the screen will change the focused floor to preceding floor, and selecting the center area of the screen will select the focused floor as the floor to isolate to. This adjusts how much screen space the center area takes up.
* **Default Floorselector Floor**: The default floor to focus to when entering the floor selector view.
* **Building Label**: The text that will appear before the building has been selected.