## Create Heatmap
This method will create a heatmap with the given dataset and configuration.
`createHeatmap([HeatmapPoint, ..])`

#### HeatmapPoint

| Field | Required | Type | Description | 
| ----- |:--------:|:----:| ----------- | 
| latitude | `Required` | float | The latitude value of the position of this point |
| longitude | `Required` | float | The longitude value of the position of this point |
| intensity | `Required` | float | default is 0.5  |
| radius | `Required` | string | default is 1 |
| buildingId | `Required` | string | The building id of the position of this point.  |
| levelId | `Required` | string | The level id of the position of this point. |

## Update Heatmap

This method will update the existing heatmap with the given dataset and configuration.

`updateHeatmap([HeatmapPoint, ..])`

__See *Create Heatmap* more information on *HeatmapPoint*__

*Heatmap is limited to data points.*

## Destroy Heatmap
This method will destroy the existing heatmap.
`destroyHeatmap()`

## Add Raindrop
This method will create a raindrop at the specified point

`addRaindrop(Latitude, Longitude, BuildingID, FloorID, {r: Red(0-1), g: Green(0-1), b: Blue(0-1)}, DurationInSeconds)`
