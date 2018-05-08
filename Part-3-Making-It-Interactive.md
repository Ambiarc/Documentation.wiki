**Basic coding required: HTML & Javascript**

In part 2, you set up your Ambiarc project and loaded labels into the scene. In part 3, you will create a simple user interface that interacts with the map. 

To accomplish this, we’ll add five buttons to the user interface with HTML, one for each label on the map (Japanese, Chinese, South Asian, American, and American Indian). When a button is clicked, the map will translate to the location of that label. When a label on the map is clicked, the corresponding button within the UI will be highlighted. 

Open up the project’s index.html and find the following HTML code at line 37:
```javascript
<div class="tab" style="pointer-events: all">
          <!--***Set id and second argument of adjustMapFocus to map label ID***-->
          <button id="" class="tablinks" onclick="adjustMapFocus(event.currentTarget, 0)">Japanese</button>
          <button id="" class="tablinks" onclick="adjustMapFocus(event.currentTarget, 0)">Chinese</button>
          <button id="" class="tablinks" onclick="adjustMapFocus(event.currentTarget, 0)">South Asian</button>
          <button id="" class="tablinks" onclick="adjustMapFocus(event.currentTarget, 0)">American</button>
          <button id="" class="tablinks" onclick="adjustMapFocus(event.currentTarget, 0)">American Indian</button>
</div>
```

This creates a vertical list of tab buttons, one for each label on the map. Now it’s time to make the buttons take action when selected. 

In your GeoJSON file, find the **mapLabelId** for each label and add them to our HTML tabs as a second parameter to the onclick function and as an id to the HTML element. The HTML id is set to the map label id so we can reference it when a label is clicked, more on this later on. Your HTML should now look like this:
```javascript
<div class="tab" style="pointer-events: all">
          <!--***Set id and second argument of adjustMapFocus to map label ID***-->
          <button id="1023" class="tablinks" onclick="adjustMapFocus(event.currentTarget, 1023)">Japanese</button>
          <button id="-402" class="tablinks" onclick="adjustMapFocus(event.currentTarget, -402)">Chinese</button>
          <button id="931" class="tablinks" onclick="adjustMapFocus(event.currentTarget, 931)">South Asian</button>
          <button id="637" class="tablinks" onclick="adjustMapFocus(event.currentTarget, 637)">American</button>
          <button id="623" class="tablinks" onclick="adjustMapFocus(event.currentTarget, 623)">American Indian</button>
</div>
```
_Note: You can also view your map label’s IDs by accessing the mapLabelId property._

When clicked, the buttons now call **adjustMapFocus** and pass in the button clicked and the map label ID. Open up GettingStarted.js to view the function.

We’ve stubbed it out to look like this:

```javascript
// Tells Ambiarc to focus on a map label id
function adjustMapFocus(target, mapLabelId) {
  // Declare all variables
  var i, tablinks;

  // Get all elements with class="tablinks" and remove the class "active"
  tablinks = document.getElementsByClassName("tablinks");
  for (i = 0; i < tablinks.length; i++) {
    tablinks[i].className = tablinks[i].className.replace(" active", "");
  }

  // Show the current tab, and add an "active" class to the button that opened the tab
  if (target != undefined) target.className += " active";

  /**Ambiarc Specific Code**/

}
```
Right now, all this function does it ensure the correct tab is highlighted in the UI. Now it’s time to make it transition the map to the correct label on a button click.

To do this, we’ll add the following Ambiarc code to the end of the adjustMapLabel function:

```javascript
// Retrieve ambiarc object
var ambiarc = $("#ambiarcIframe")[0].contentWindow.Ambiarc;

// call the focusOnMapLabel with the map label id
ambiarc.focusOnMapLabel(mapLabelId);
```
This code retrieves the Ambiarc object and calls [focusOnMapLabel](#Camera-and-Transitions) to transition the map to the label’s location.

Refresh the project; clicking on the buttons will now move the camera to each label!

![Ambiarc heatmap](http://ambiarc.com/images/tutorial_11.gif)

Next, we will want to make the UI responsive to interaction with the map. For example, when we click on the “American” map label, we want the “American” UI button to be highlighted. To do this, we’ll subscribe to Ambiarc’s [event listener](#Events) for MapLabelSelected.

Add the following code to OnAmbiarcLoaded (after the ambiarc object is declared) in GettingStarted.js and refresh the page:
```javascript
ambiarc.registerForEvent(ambiarc.eventLabel.MapLabelSelected, (event) => {
    adjustMapFocus($("#" + event.detail)[0], event.detail)
  });
```
This code will now listen for interaction with map labels and calls adjustMapFocus on a click or tap. As we saw above, adjustMapFocus will highlight the button that corresponds to the map label, and transition the camera to focus on it.

RegisterForEvent is how your application can register for any of the events the Ambiarc SDK supports. It accepts the event as the first parameter and a callback as the second parameter. The callback is usually called back with relevant information regarding the event, in this case the id of the label that was clicked. 

Now our project has two way communication between our user interface and map labels!
<p>&nbsp;</p>
<p>&nbsp;</p>