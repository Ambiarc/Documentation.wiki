
#### Demo of Floor Selector and Focusing on Floor
![Gif of Demo Scene](http://ambiarc.com/images/TutorialImages/Demo.gif)

#### Demo of Theme Change
![Gif of Theme Demo](http://ambiarc.com/images/TutorialImages/ColorDemo.gif)
`Assets/AmbiarcSDK/Demo/NativeEnvironmentDemos/ColorThemeDemo.unity`

#### Demo of Heatmap
![Gif of Heatmap Demo](http://ambiarc.com/images/TutorialImages/HeatmapDemo.gif)
`Assets/AmbiarcSDK/Demo/HeatmapDemo/HeatmapDemo.unity`

#### Demo of Navigation
![Gif of Navigation Demo](http://ambiarc.com/images/TutorialImages/NavigationDemo.gif)
`Assets/AmbiarcSDK/Demo/NavigationDemo/NavigationDemo`

#### Demo of Map Label
![Gif of Map Label Demo](http://ambiarc.com/images/TutorialImages/POIDemo.gif)
`Assets/AmbiarcSDK/Demo/POIDemo/POIDemo.unity`

#### Demo of Smooth Update of Map Label Position
![Gif of Smooth Update Demo](http://ambiarc.com/images/TutorialImages/SmoothUpdateDemo.gif)
`Assets/AmbiarcSDK/Demo/SmoothMapLabelUpdateDemo/SmoothMapLabelUpdateDemo.unity`

### Good to Know

#### Navigation
Ambiarc's navigation implementation relies on Unity's underlying AI behavior components. Due to this Ambiarc also needs the map to have a NavMesh generated on it. It can be a pre-baked Navmesh or a `NavMeshSurface` component.

#### Heatmap
When using Ambiarc's heatmap each floor that will be capable of displaying a heatmap needs a `Heatmap.cs` on a child gameObject as that is what Ambiarc will try to access on the floor displaying the heatmap. The child gameObject will also need to have a Plane mesh on it and a 'MeshRenderer' with the Material being 'Heatmap'.


### Reference
#### UnityBuilding.cs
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

#### UnityFloor.cs
* **Position**: An enum that represents the level of the floor within the building.
* **Collider Volume**: The transform that has the `BoxCollider` on it that represents the AABB bounds of the floor.
* **Default Camera Position**: The transform that the camera will move to when entering the isolated view of the floor.
* **Area Of Movement Allowed From Center**: How far the camera can move from the center of the floor.
* **Scene Floors**: Array of transforms containing MeshColliders of Planes that represent the floors of the floor. Since some buildings ahve floors with varying floor height Ambiarc allows an array of floors to be used for accuracy.
* **Scene POIs**: The parent transform that all POIs will be childed to that belong to that floor. This is required for Ambiarc to properly move the pysical positions of POIs so that they're positioned on the UI layer correctly. It also keeps the Unity hierarchy from getting flooded with POIs.
* **Id**: The user set Id of the floor. Used by Ambiarc to access the floor for any methods requiring a floor.
* **End Of Zoom Distance From Top Of Floor**: Sets how much distance is there between the top of the floor and the camera when fully zoomed in.
* **Selectable When Outside**: Allows the floor to be selected without entering the floor selector view.

#### Ambiarc.cs
* **FocusOnLatLonAndZoomToHeight**: Pan to a position and zoom in until it reaches the requested height above the point.
* **ClearDirections**: Clears the navigation directions.
* **UpdateHandicapLevel**: Update the navigation agent's handicap level.
* **UpdateAccessibleLevel**: When true, forces the agent to only use fully handicap accessible navigation.
* **PunchScaleMapLabel**: Animates the map label to inflate and deflate to grab attention.
* **DestroyMapLabel**: Removes the Map Label Completely.
* **ShowMapLabel**: Makes an existing map label visible.
* **HideMapLabel**: Makes an existing map label hidden.
* **ShowMapLabels**: Makes group of given map labels visible.
* **HideMapLabels**: Makes group of given map labels hidden.
* **UpdateMapLabel**: Updates the map label based on the given deltas in the info object.
* **ShowTooltipForMapLabel**: Shows the map label's tooltip that is set in the AmbiarcPOIInfo object.
* **EnableAutoShowPOIsOnFloorEnter**: Ambiarc will automatically display all POIs on a floor upon entering the floor.
* **DisableAutoShowPOIsOnFloorEnter**: POIs will not display until they are told to by the user.
* **SmoothUpdateMapLabelPosition**: Tweens the map label to the given position over the set duration.
* **StartTrackingMapLabel**: Ambiarc will automatically move the camera to follow the map label's position.
* **StopTrackingMapLabel**: Ambiarc will return control of the camera to the user and will no longer follow the map label.
* **CreateMapLabel**: Creates a map label of the given type with the information provided in the Ambiarc POI Info object.
* **FocusOnMapLabel**: Ambiarc will move the camera to the map label's position based on what is in the map label's info.
* **FocusOnFloor**: Ambiarc will transition through any phases necessary to properly enter the given floor.
* **ViewFloorSelector**: Ambiarc will transition through any phases necessary to properly enter the floor selector.
* **ExitBuilding**: Ambiarc will exit the building if it is in one.
* **SetGPSCoordinatesOrigin**: Set's Ambiarc's world origin to the real world GPS coordinates provided.
* **SetMapAssetBundleURL**: Sets the Url for loading maps through asset bundles.
* **LoadMap**: Loads the map by either using the id of the map and using the MapAssetBundleURL or by taking a whole URL itself and using that to load the map.
* **HideLoadingScreen**: Used when in WebGL. Will hide the loading screen once Ambiarc is fully loaded.
* **LoadEmbeddedPOIs**: Loaded POIs based on embedded information in the map.
* **SetColorByCategory**: If parts of the scene have UnitColor on them and have a category set. This can be used to change their color at runtime.
* **SetLightColor**: Sets the global lighting settings gradient colors. Affects how objects look in the scene.
* **SetSkyColor**: Sets the skybox gradient colors.
* **SetColorsByTheme**: Sets the colors of objects in the map that have UnitColor on them based on a provided theme.
* **CreateHeatmap**: Creates a heatmap with initial points.
* **UpdateHeatmap**: Updates the heatmap with new point data.
* **DestroyHeatmap**: Removes the heatmap from the scene.
* **AddRaindrop**: Adds a raindrop to the scene for the set duration at the given location.
* **TweenRotateCamera**: Rotates the camera by the given degrees over time using the given duration.
* **SetCameraRotation**: Rotates the camera by the given degrees over time using the given duration.
* **TweenZoomCamera**: Zooms camera by normalized amount over given duration.
* **EnterOverheadCamera**: Ambiarc will tween the camera into overhead mode, giving the user a top down view of the map.
* **ExitOverheadCamera**: Ambiarc will tween the camera back into it's default orientation.
* **Get**: Returns the active instance of Ambiarc.