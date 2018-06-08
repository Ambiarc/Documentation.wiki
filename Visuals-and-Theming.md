## Set Color by Category
This method sets the color of all features on the map in a given category.

`setColorByCategory(Category, Color)`

##### Category
Category is a string that specifies a feature, such as 'wall'

| Category | Description |
| ---- | ----------- |
| Wall | The walls of the map |
| Room | The rooms of the map |
| Restroom | The restrooms of the map |
| Walkway | The walkways of the map |
| Stair | The stairs of the map |
| Elevator | The elevators of the map |
| Escalator | The escalators of the map |
| Ramp | The ramps of the map |
| Non-Public | The Non-Public spaces of the map |


##### Color
The indicated color as a hex string.

## Set Map Theme
This method will set the map colors to a preset theme.

`setMapTheme(MapTheme)`

##### MapTheme
There are two themes available: `Ambiarc.mapTheme.dark` and `Ambiarc.mapTheme.light`

## Set Environment Lighting
Set the color of the sky and surrounding area.

`setSkyColor(TopColor, BottomColor)`

#### Parameters

| Field | Required | Type | Description |
| ----- |:--------:|:----:| ----------- |
| TopColor | `Required` | string | A hex string specifying color above.
| BottomColor | `Required` | string | A hex string specifying color below.


## Set Environment Lighting
Updates the environmental lighting.

`setEnvironmentLighting(SkyColor, EquatorColor, GroundColor)`

#### Parameters

| Field | Required | Type | Description |
| ----- |:--------:|:----:| ----------- |
| SkyColor | `Required` | string | A hex string specifying ambient lighting coming from above.
| EquatorColor | `Required` | string | A hex string specifying ambient lighting coming from the sides.
| GroundColor | `Required` | string | A hex string specifying ambient lighting coming from below.
