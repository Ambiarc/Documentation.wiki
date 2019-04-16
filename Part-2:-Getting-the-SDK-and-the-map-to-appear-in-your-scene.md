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