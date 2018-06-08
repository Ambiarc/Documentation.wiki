## 1.1

### 1.1
#### Features
* Multi Building Support
* Updated label collision system
* Customizable Sky Color
* Smooth Update Map Label Positions
* Track Map Labels
* Explicit exit building call
* Ability to customize text map labels appearance. 
#### Bug Fixes
* Loading screen does not freeze when loading maps
* Exterior labels no longer require a building ID
* Rotate can't be interrupted by new calls rotate calls anymore
* Positioning map labels during a transition works correctly


## 1.0

### 1.0.153
* Added method to change a building labels text
* Fixed a bug that made building labels not expand buildings

### 1.0.145
* Added ability to send in your own Mapabel ID's when creating map labels
* Added ability to send in fetch options when using `loadRemoteMapLabels`

### 1.0.138
* Fixed collisions issues with IconWithText MapLabels

### 1.0.135
* Fix for DestroyHeatmap call. Previously, one point would remain on the heat map after the call.

### 1.0.126
* Tooltips visible for 10 seconds
* Tooltips go away o zoom

### 1.0.120
* Icon Text POI no longer deleting resources

### 1.0.113
* Default Icons no longer being destroyed and becoming unusable

### 1.0.105
* There was memory leak because the icon is loaded on every update map
label call. Th previous texture and Sprite are now destroyed, and the
icon only gets if it differs from previous icons

### 1.0.99
* fixed a bug that would incorrectly position MapLabels when going from interior to exterior

### 1.0.95
* fixed bug that was occurring when adding POI's to inactive floors
* fixed bug was causing floor selector POI's to show at the wrong time if focusOnLabel traversed floors

### 1.0.87
* prevent click action, immediately after drag event on POI's

### 1.0.83

* `SetColorByCategory` wasn't effecting floors that were disabled

### 1.0.82
* Updated default icons
* Tooltip positioning

### 1.0.81
* Updated tooltip layout
