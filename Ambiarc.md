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