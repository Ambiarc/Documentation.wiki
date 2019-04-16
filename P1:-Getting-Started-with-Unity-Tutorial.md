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

This concludes the map setup portion of the tutorial. Next we will be moving onto using Ambiarc’s bootstrap scenes to start up your newly configured map scene. For further information on setting up the building and floors see the demo scene and reference at the end of this tutorial.
