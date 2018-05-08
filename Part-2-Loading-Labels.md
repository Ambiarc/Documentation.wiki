**Basic coding required: Javascript**

In Part 1, you added labels to your map and exported them to a GeoJSON file. In part 2, you will initialize your map and load up your labels.

Here’s what you’ll need to get started:

* <a href="https://drive.google.com/file/d/1KwmHPqSKB520HB9MhDBQIYO5eLWF8aqY/view?usp=sharing" target="_blank"><i class="fas fa-external-link-alt"></i>&nbsp;The Nelson-Atkins demo project</a> 
* The GeoJson file you exported in Part 1 (or use the file included in demo project)
* A local test server
  * One of the easiest ways to do this is with Python’s SimpleHTTPServer module  
  * Follow the instructions for “Running a simple local HTTP server” <a href="https://developer.mozilla.org/en-US/docs/Learn/Common_questions/set_up_a_local_testing_server" target="_blank"><i class="fas fa-external-link-alt"></i>&nbsp;here</a>
* A text editor to modify code

Extract your base map project to the directory of your choice. The example project is structured like this:

![Tutorial 7](http://ambiarc.com/images/tutorial_7.png)

Deploy the project onto your localhost. Using the Python Simple Server method, open command line and navigate to the project’s directory. Run the command “python -m http.server”.

![Tutorial 8](http://ambiarc.com/images/tutorial_8.png)

Navigate to <a href="http://localhost:8000/" target="_blank"><i class="fas fa-external-link-alt"></i>&nbsp;http://localhost:8000/</a> and you’ll see your blank map load up. If you explore it, you won’t find any labels. We’ll add those soon.

![Tutorial 9](http://ambiarc.com/images/tutorial_9.png)

Back in your project directory, open up GettingStarted.js in the editor of your choice. 

Find the function “onAmbiarcLoaded” and add the following lines of code:
```javascript
//retrieve the Ambiarc object 
var ambiarc = $("#ambiarcIframe")[0].contentWindow.Ambiarc;


//get full path to our labels file
var full = location.protocol + '//' + location.hostname + (location.port ? ':' +   location.port : '') + (window.location.pathname ? window.location.pathname.substring(0,  window.location.pathname.lastIndexOf("/")) : '');
 
//load our labels GeoJSON file into the map
ambiarc.loadRemoteMapLabels(full + "/tutorial_map_labels.json").then((out) => {});
```

Diving a bit deeper into the code above:
```javascript
var ambiarc = $("#ambiarcIframe")[0].contentWindow.Ambiarc;
```
This demonstrates how to access the ambiarc object from a javascript file. The next two lines are setting up the URL that points to your GeoJson file. 
```javascript
ambiarc.loadRemoteMapLabels(full + "/tutorial_map_labels.json").then((out) => {});
```
This line is calling the loadRemoMapLabels function from the SDK. The loadRemoMapLabels accepts a URL pointing to a GeoJson file created in the Ambiarc Web Tool, and renders those map labels onto the map. loadRemoMapLabels returns a promise that resolves to a list of map labels that you can reference in your own application.

To load your map labels, add them to the root project directory, and replace  "/tutorial_map_labels.json" with your label file. Reload the project, navigate to the upper floor, and you'll see your labels appear!

![Tutorial 10](http://ambiarc.com/images/tutorial_10.png)
