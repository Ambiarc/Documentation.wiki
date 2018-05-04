_no code required_

Navigate to the [Ambiarc Map Manager](#http://ambiarc.com/webtool/1.0.1/base/index.html?map=NelsonAtkins). For this tutorial, we’ll be using the Nelson-Atkins Museum of Art map. Alternatively, add labels to your map with the map manager link provided to you. 

When the tool loads, you’ll see a screen that looks something like this:

![Tutorial 1](http://ambiarc.com/images/tutorial_1.png)

On the left hand side you’ll find two tabs, Points of Interest and Map Colors:

* Points of Interest: Once points of interest are added to the map, this tab will show a sortable list of labels and icons on your map. Clicking on an icon transitions the map to its location and allows you to edit the properties of that label.
* Map Color: This tab allows you to change the color theme of your map.

Let’s go ahead and click on the map to expand floors. You will enter the maps floor selector mode that looks like this:

![Tutorial 2](http://ambiarc.com/images/tutorial_2.png)

Scroll to the upper floor and click on it to bring it into focus. You should now see:

![Tutorial 3](http://ambiarc.com/images/tutorial_3.png)

The right mouse button is your friend. Right click anywhere on the map and a dialog will pop up prompting you to select a label, icon, or label + icon. This is how you add new labels to the map or adjust the position of an existing label.

Let’s go ahead and right click to add a label. You should see a default label that looks like this: 

![Tutorial 4](http://ambiarc.com/images/tutorial_4.png)

You’ll notice a label now appears on the map with a default title and the label has shown up in the Points of Interest tab. Left click on the label (on the map or in the list view). This will focus on your label and reveal its properties.

![Tutorial 5](http://ambiarc.com/images/tutorial_5.png)

Let’s go ahead and change its name. I placed my label on the American Indian gallery location so I will name mine “American Indian”. It’s a bit small, so let’s increase the font size to 32. You should see the label title and size update automatically. 

Let’s click “Back to List” and add a few more labels. I went ahead and added the Japanese, Chinese, South Asian, and American galleries to finish off our floor:

![Tutorial 6](http://ambiarc.com/images/tutorial_6.png)

When you’re done adding labels click “Export” in the upper left hand corner. This will bundle up your labels and download them as a GeoJSON file. 

GeoJSON is the open standard for representing geographic data in a easily managed and human readable file. Each label you added contains information about its location (latitude , longitude, and floor in the building) as well as other properties that define the label. 

You can open it up with your favorite text or code editor. Here is what my “American Indian” label in my GeoJSON export looks like:

```json
        {
            "type": "Feature",
            "properties": {
                "buildingId": "0001",
                "floorId": "0004",
                "label": "American Indian",
                "fontSize": "32",
                "category": "Label",
                "location": "Default",
                "partialPath": "Information",
                "showOnCreation": true,
                "type": "Text",
                "showToolTip": false,
                "tooltipTitle": "",
                "tooltipBody": "",
                "mapLabelId": 623
            },
            "geometry": {
                "type": "Point",
                "coordinates": [
                    -94.58128356933594,
                    39.04481506347656
                ]
            },
            "user_properties": {}
        }
```

Each label is defined in a list with its location and properties. These are the properties the Ambiarc SDK will accept and what you will be loading into your project. For more information on each property, check out the documentation [here](#Labels). In the next section we’ll load your labels into your map project. 
