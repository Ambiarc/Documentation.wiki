### 1.0.153
* Added method to change a building labels text
* Fixed a bug that made building labels not expand buildings


### Sunday, 29 April 2018 18:23:42 1.0.145
* Added ability to send in your own Mapabel ID's when creating map labels
* Added ability to send in fetch options when using `loadRemoteMapLabels`

### Tuesday, 24 April 2018 18:23:42 1.0.138
* Fixed collisions issues with IconWithText MapLabels

### Monday, 23 April 2018 19:10:01", 1.0.135
* Fix for DestroyHeatmap call. Previously, one point would remain on the heat map after the call.

### Wednesday, 18 April 2018 21:55:27, 1.0.126
* Tooltips visible for 10 seconds
* Tooltips go away o zoom

### Tuesday, 17 April 2018 19:04:37",1.0.120
* Icon Text POI no longer deleting resources

### Tuesday, 10 April 2018 00:00:21, 1.0.113
* Default Icons no longer being destroyed and becoming unusable 

### Monday, 09 April 2018 19:57:39, 1.0.105
* There was memory leak because the icon is loaded on every update map
label call. Th previous texture and Sprite are now destroyed, and the
icon only gets if it differs from previous icons

### Tuesday, 03 April 2018 23:14:50", 1.0.99
* fixed a bug that would incorrectly position MapLabels when going from interior to exterior

### Tuesday, 03 April 2018 03:29:31 Version: 1.0.95
* fixed bug that was occurring when adding POI's to inactive floors
* fixed bug was causing floor selector POI's to show at the wrong time if focusOnLabel traversed floors

### Friday, 30 March 2018 18:40:15 1.0.87
* prevent click action, immediately after drag event on POI's

### Thursday, 29 March 2018 23:54:42 Version: 1.0.83

* `SetColorByCategory` wasn't effecting floors that were disabled

### Thursday, 29 March 2018 21:54:29 Version: 1.0.82
* Updated default icons
* Tooltip positioning

### Thursday, 29 March 2018  1.0.81
* Updated tooltip layout