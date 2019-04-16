
#### Demo of Floor Selector and Focusing on Floor
![Gif of Demo Scene](http://ambiarc.com/images/TutorialImages/Demo.gif)

#### Demo of Theme Change
![Gif of Theme Demo](http://ambiarc.com/images/TutorialImages/ColorDemo.gif)


#### Demo of Heatmap
![Gif of Heatmap Demo](http://ambiarc.com/images/TutorialImages/HeatmapDemo.gif)


#### Demo of Navigation
![Gif of Navigation Demo](http://ambiarc.com/images/TutorialImages/NavigationDemo.gif)


#### Demo of Map Label
![Gif of Map Label Demo](http://ambiarc.com/images/TutorialImages/POIDemo.gif)


#### Demo of Smooth Update of Map Label Position
![Gif of Smooth Update Demo](http://ambiarc.com/images/TutorialImages/SmoothUpdateDemo.gif)


### Good to Know

#### Navigation
Ambiarc's navigation implementation relies on Unity's underlying AI behavior components. Due to this Ambiarc also needs the map to have a NavMesh generated on it. It can be a pre-baked Navmesh or a `NavMeshSurface` component.

#### Heatmap
When using Ambiarc's heatmap each floor that will be capable of displaying a heatmap needs a `Heatmap.cs` on a child gameObject as that is what Ambiarc will try to access on the floor displaying the heatmap. The child gameObject will also need to have a Plane mesh on it and a 'MeshRenderer' with the Material being 'Heatmap'.