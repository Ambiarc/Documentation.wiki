* **Position**: An enum that represents the level of the floor within the building.
* **Collider Volume**: The transform that has the `BoxCollider` on it that represents the AABB bounds of the floor.
* **Default Camera Position**: The transform that the camera will move to when entering the isolated view of the floor.
* **Area Of Movement Allowed From Center**: How far the camera can move from the center of the floor.
* **Scene Floors**: Array of transforms containing MeshColliders of Planes that represent the floors of the floor. Since some buildings ahve floors with varying floor height Ambiarc allows an array of floors to be used for accuracy.
* **Scene POIs**: The parent transform that all POIs will be childed to that belong to that floor. This is required for Ambiarc to properly move the pysical positions of POIs so that they're positioned on the UI layer correctly. It also keeps the Unity hierarchy from getting flooded with POIs.
* **Id**: The user set Id of the floor. Used by Ambiarc to access the floor for any methods requiring a floor.
* **End Of Zoom Distance From Top Of Floor**: Sets how much distance is there between the top of the floor and the camera when fully zoomed in.
* **Selectable When Outside**: Allows the floor to be selected without entering the floor selector view.
