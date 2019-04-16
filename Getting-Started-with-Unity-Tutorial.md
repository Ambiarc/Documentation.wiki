# Ambiarc Tutorial
### Introduction
Welcome to Ambiarc! We’re glad you’ve chosen us to power your 3D map experience. Using the power of Unity3D Ambiarc makes creating your experience simple and easy. This SDK provides a robust set of classes that will make creating a 3D wayfinding experience simple and fun.

This tutorial is broken into three main parts:

- Importing the SDK and setting up a map
- Getting the SDK and the map to appear in your scene
- Usage examples

We've included a pre-setup scene in the AmbiarcSDK source code to use as a reference in addition to this tutorial. All images in this tutorial are making use of that scene. That scene is located at `/Assets/AmbiarcSDK/Demo/Example.unity`


###  Importing the SDK and setting up a map
When starting from a clean setup the recommended way of setting up Ambiarc is to import the Unity3d export file of the Ambiarc project. Ambiarc contains a lot of tags and layers that need to be setup so to make sure everything required is present we recommend generating an export. An export of the AmbiarcSDK can be created from the Ambiarc project.

![Image of Export Menu](http://ambiarc.com/images/TutorialImages/ExportA.jpg)

![Image of Export File in Assets](http://ambiarc.com/images/TutorialImages/ExportB.JPG)

After importing the AmbiarcSDK you will need to make sure you have your 3D map in it’s own Unity scene file. Ambiarc has multiple ways of loading your map but for this tutorial we will focus on loading a local map included as a scene in your project.

Make sure that your map’s scene is included in the Unity Build settings.

![Image of Unity Build Settings](http://ambiarc.com/images/TutorialImages/1a.JPG)

In your map scene you will need to add a few Monobehaviour components so that Ambiarc will know how to interact with the buildings found within it.

The first component you will need to add to the scene is `AmbiarcWorldOrigin.cs` this class has the `World Origin Latitude` and `World Origin Longitude` fields that will need to be set with the real-world GPS coordinates of your map so that Ambiarc can properly position map label data based on real world information.

![Image of AmbiarcWorldOrigin.cs](http://ambiarc.com/images/TutorialImages/2a.JPG)

The next component is the `UnityBuilding.cs`. This class houses quite a bit of data that will assist Ambiarc in how it interacts with the building and how it lets users interact with the building. The most important field for Ambiarc here is the building’s _**Id**_ field. This field is how map labels, navigation, and camera movements can be associated to the building in the code. The _**Id**_  is a string and can be any random assortment of alphanumeric characters. In our included demo scene, we have it set as `"001"`.

![Image of UnityBuilding.cs](http://ambiarc.com/images/TutorialImages/2b.JPG)

After setting up the UnityBuilding you will need to go to each floor and add a `UnityFloor.cs` component. You want the UnityFloor component on the object that is the parent to all the objects making up the floor. The UnityFloor component controls everything specific to the floor. The UnityBuilding has references to all the UnityFloors within it. The important fields in UnityFloor are setting it’s _**Position**_ and it’s _**Id**_.

![Image of UnityFloor.cs](http://ambiarc.com/images/TutorialImages/2c.JPG)

After adding the UnityFloor component you will need to add some child GameObjects for the floor to work properly.

The first child GameObject needed is the `ColliderVolume`. This is a BoxCollider that will surround the floor and make up it’s AABB (Axis-Aligned Bounding Box) that Ambiarc will use to decide if a floor is selected, if a map label is within the boundaries of the floor or outside, assist in the camera’s bounds, and will add to UnityBuilding’s overall bounds.

![Image of ColliderVolume](http://ambiarc.com/images/TutorialImages/ColliderVolume.JPG)

The second child object needed is the `FloorCollider`. This is a MeshCollider object that can be as large as you want, larger is typically better. This collider is used for click-and-drag and other mouse / touch inputs that would hit the floor.

![Image of ColliderFloor](http://ambiarc.com/images/TutorialImages/ColliderFloor.JPG)

The next object needed is `Scene POIs`. This is just an empty GameObject that will hold the physical location of map labels that appear in the UI layer. Ambiarc uses these locations to correctly adjust where a UI map label appears as the camera pans and zooms the 3D environment.

The last object needed is the `DefaultCameraPosition`. This is an empty GameObject that Ambiarc uses the transform of to position the camera when entering the floor.

![Image of ColliderFloor](http://ambiarc.com/images/TutorialImages/DefaultCameraPosition.JPG)

Each of these children have a field reference that must be set in the UnityEditor on the UnityFloor component.

You will need to repeat these steps for all buildings within the scene.

After all the buildings have had their components set the next component to add to the scene is the `UnityOutsideGrounds.cs` component. This component only needs to be added once to the scene and will be referenced by all the UnityBuilding’s in the scene as the outside grounds is the object that represents the outside world. This is important for outside navigation or in-between building navigation where map labels or navigation points may need to be outside. The UnityOutsideGrounds component doesn’t have any IDs as there should only ever be one in the scene. The UnityOutsideGrounds object also has a `Scene POIs` and `FloorCollider` child transforms. You will also need to set these objects in the field references in the Unity Editor UI.

![Image of OutsideGrounds](http://ambiarc.com/images/TutorialImages/2d.JPG)

This concludes the map setup portion of the tutorial. Next we will be moving onto using Ambiarc’s bootstrap scenes to start up your newly configured map scene. For further information on setting up the building and floors see the demo scene and reference at the end of this turoiral.

### Getting the SDK and the map to appear in your scene
To make the introduction and usage of Ambiarc easier we have included bootstrap scenes which provide you with a pre-setup Ambiarc scene. This scene includes the Bootstrap class that will initialize and load everything Ambiarc requires including your map.

![Image of Loaded Ambiarc Scene](http://ambiarc.com/images/TutorialImages/3c.JPG)

The `Canvas` object which holds all the UI layers that Ambiarc uses to render it’s map labels, navigation lines, tooltips, and more on. The `EventSystem` which is used in conjunction with Unity’s UI system to detect input events. Finally, it includes the `GuidekickCamera` object which is the main camera Ambiarc uses and is the camera that provides the user with the view of the map. The GuidekickCamera object has the `CameraController` class on it which has a wide variety of fields that can change how the camera moves, the angles it views the map at, how far it can move outdoors, and how sensitive it’s zoom is.

![Image of Native Bootstrap](http://ambiarc.com/images/TutorialImages/3a.JPG)

For this tutorial we will be using the native environment bootstrap scene. The native environment is intended to be used when building an Ambiarc experience directly from our C# SDK. We currently also have a WebGL bootstrap scene that can be used when building a WebGL experience that uses HTML and JavaScript to control the UI, leaving Ambiarc to just the 3D experience and POI generation.

On the `Ambiarc` object in the scene we have a `NativeBootstrap` component that has three different MapSource options. Depending on the source option you choose the fields that appear in the component will change.
1. The first option `Asset Bundle` allows you to set a URL and scene name to load a map from a hosting service. This will load the map in as an external Unity scene file and load it additively to the current bootstrap scene.
1. The second option `External Scene` will load the scene name you provided additively into the current bootstrap scene. The scene must be in the project and be a part of the build settings. This is the option we are using for this tutorial.
1. The third option `Embedded` informs Ambiarc that the map is already in the same scene as the bootstrap scene. This will let Ambiarc skip the map loading process and directly initialize.

![Image of Native External Scene](http://ambiarc.com/images/TutorialImages/3b.JPG)


### Usage examples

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
