## Embedding the Map iFrame
To add an Ambiarc Map to your website, the first step is to embed The `Map.html` into an Iframe contained on your webpage. 
```
      <iframe src="/path to file/map.html" id="ambiarcIframe" style="width:100%; height:100%; border:none; top:
       0; z-index:-1; position:fixed; pointer-events: all;">

       </iframe>
```

## Retrieving the Ambiarc Object
To interact with the map, you need to call SDK methods found in the `API` section. All methods can be called on the Ambiarc object. You can retrieve the Ambiarc by accessing the iFrame:
```
var ambiarc = $("#ambiarcIframe")[0].contentWindow.Ambiarc;
//Call methods on ambiarc
```

## Creating a Map Label
You can now begin to interact with the 3D map. Lets use the `createMapLabel(MapLabelType, MapLabelProperties, Callback)` method to add an annotation to the map.

```
     var ambiarc = $("#ambiarcIframe")[0].contentWindow.Ambiarc;

     var mapLabelProperties = {
        buildingId: 'B00001',
        floorId: 'L001',
        latitude: //latitude,
        longitude: //longitude,
        category: 'Label',
        label:"Hello World!",
        showOnCreation: true
      };

      ambiarc.createMapLabel(ambiarc.mapLabel.Icon, mapLabelProperties, (labelId) => {
        
      });
```