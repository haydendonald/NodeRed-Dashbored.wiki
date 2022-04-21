The following guide will explain how to build a widget for the NodeRed Dashbored project.

# General Knowledge
* Each widget is contained within a node module in the `widgets` folder.
* To include a widget in the project it needs to be added to the `widgets/widgets.js` file with the correct structure specified below.

## Basic Instructions
1. To start it is best to duplicate an existing widget. The toggle button is a good starting point and can be found [here](https://github.com/haydendonald/NodeRed-Dashbored/blob/main/widgets/toggleButton.js)
2. Set the parameters for your widget (* = required):
* `widgetType*` The unique widget type identifier
* `version*` The version of the widget
* `label*` The name of the widget visible to the user from the nodered editor
* `description*` The description of what the widget will do
* `widthMultiplier*` If your widget needs to be larger than the normal widget size it can be multiplied using this value (Default is 1).
* `heightMultiplier*` If your widget needs to be larger than the normal widget size it can be multiplied using this value (Default is 1).
* `minWidth` If your widget needs a minimum width it can be set here.
* `minHeight` If your widget needs a minimum height it can be set here.
* `maxWidth` If your widget needs a maximum width it can be set here.
* `maxHeight` If your widget needs a maximum height it can be set here.

3. Define the node red editor scripts. These will define how your widget's configuration is generated in the nodered editor. (* = required)
* `generateConfigHTML*` is expected to return a HTML string with the elements to be shown in the editor see [Node Properties](https://nodered.org/docs/creating-nodes/properties) for more information.
* `generateConfigScript*` is expected to return an object containing the scripts that will be run by the nodered editor. See [Node Properties](https://nodered.org/docs/creating-nodes/properties) for more information. The following are required `oneditprepare`, `oneditsave`, `oneditcancel`, `reset`.
* `defaultConfig` is an object containing the default values for the widget see [Node Properties](https://nodered.org/docs/creating-nodes/properties) for more information.

_Note: The ids must include the widget name in the format node-config-input-<WIDGETNAME>-<CONFIGNAME> otherwise the values may not be set correctly. For example:_
```
<div class="form-row">
  <label for="config-input-toggleButton-text">Text</label>
  <input type="text" id="node-config-input-toggleButton-text" placeholder="Text">
</div>
```

4. Setup the main functions for the dashbored project. (* = required)
* `getDefaultValues*: function(): returns object`: Returns the default values as a JSON object
* `getValues*: function(): returns object`: Returns the current values as a JSON object
* `setupWidget*: function(config)`: Is called to setup the widget passing the config options
* `onClose*: function()`: Is called when nodered redeploys or closes. Any cleanup can be done here.
* `onMessage*: function(msg)`: Is called when a message comes from the dashbored.
* `onFlowMessage*: function(msg)`: Is called when a message comes from the node red flow.

5. Setup the generation for the dashbored UI (* = required)
* `generateCSS*: function(): returns string`: Expects the CSS for the widget to be returned as a string (will replace any class names with a unique identifier.
* `generateHTML*: function(htmlId): returns string`: Expects the HTML for the widget to be returned as a string
* `generateOnload*: function(): returns string`: Expects a script to be returned that will be executed when the dashbored loads in. Events should be set here.
* `generateOnMsg*: function(): returns string`: Expects a script to be returned that will be executed when a message comes in to the dashbored from nodered. You can update UI elements here for example.


## Useful Methods
#### `sendToFlow: function(msg)`
Can be called to send a message to the NodeRed flow
#### `sendToDashbored: function(id, payload)`
Can be called to send a message to the dashbored
* `id`
The node id to send the message to (can use node.id)
* `payload`
The message object to send
#### `setValue: function(name, value)`
Set a value
#### `getValue: function(name): returns value`
Get a value
#### `util.generateTag: function(id, tagName, name, innerHTML, attributes): returns string`
Generate the HTML required for a DOM element
* `id`
The randomly generated HTML id
* `tagName`
The tag (eg "h1")
* `name`
The name of the element (eg "button")
* `innerHTML`
The inner HTML for the element
* `attributes`
Any extra attributes to add (eg class, style)
#### `util.generateCSS: function(id, selector, name, css): returns string`
Generate the CSS required to style a DOM element
* `id`
The randomly generated HTML id
* `selector`
What type of CSS selector (eg ".", "#")
* `name`
The element name
* `css`
The actual css value (eg "background-color: red")
#### `generateCSSClass: function(id, name): returns string`
Generate a CSS class name
* `id`
The random HTML id
* `name`
The CSS class to select
#### `getElement: function(htmlId, elementName): returns htmlElement`
Get a HTML element
* `htmlId`
The randomly generated HTML id
* `elementName`
The element to select
#### `generateWidgetActions: function(lockedAccess, alwaysPassword, ask, askText, actionYes, actionNo): returns string`
Generate the script for widget actions with locked, ask, etc actions.
* `lockedAccess`: The locked access setting
* `alwaysPassword`: The alwaysPassword setting
* `ask`: The ask setting
* `askText`: The askText setting
* `actionYes`: The actionYes callback
* `actionNo`: The actionNo callback

## Properties / Methods
The following are the properties / methods relevant to the widget functionality.
The default styling options for the widget. This effects how the widget is drawn on the dashbored
#### `heightMultiplier: number` (required)
Multiplies the default widget height
#### `widthMultiplier: number` (required)
Multiplies the default widget height
#### `minWidth: number`
The minimum width for this widget
#### `minHeight: number`
The minimum height for this widget
#### `maxWidth: number`
The maximum height for this widget
#### `maxHeight: number`
The maximum height for this widget

#### `configHTML: string` (required)
The HTML to add to the configuration on the NodeRed flow. See [Node Properties](https://nodered.org/docs/creating-nodes/properties)
#### `configScript: object` (required)
The scripts to be executed by the configuration on the NodeRed flow. See [Node Properties](https://nodered.org/docs/creating-nodes/properties)
* `oneditprepare: string`
Code to execute before the panel is opened.
* `oneditsave: string`
Code to execute when the user hits the save button.
* `oneditcancel: string`
Code to execute when the user hits the cancel button.
* `reset: string`
Code to execute when the user hits the reset configuration button. It is expected this will populate the options with the defaults

#### `defaultConfig: object` (required)
The default configuration settings for the widget. See [Node Properties](https://nodered.org/docs/creating-nodes/properties)

#### `config: object` (required)
The object to store the current configuration settings in



#### `onMessage: function(msg)` (required)
When a message is received from the dashbored
* `msg: object` The msg coming from the dashbored

#### `onFlowMessage: function(msg)` (required)
When a message is passed to the node from NodeRed
* `msg: object` The msg coming from the NodeRed input

#### `generateCSS: function(htmlId): return string` (required)
Generate and return the CSS for the widget.
* `htmlId`
The HTML id for the element (this is randomly generated and must use this id for example <htmlId>_button)

_Hint: util.generateCSS(id, selector, name, css) can be used to generate the CSS_

#### `generateHTML: function(htmlId): return string` (required)
Generate the HTML for the widget
* `htmlId`
The HTML id for the element (this is randomly generated and the widget must use this id for example <htmlId>_button)

_Hint: util.generateTag(id, tagName, name, innerHTML, attributes) can be used to generate the HTML_

_Hint: util.generateCSSClass(id, name) can be used to generate a class name which has been generated using util.generateCSS()_

#### `generateOnload: function(htmlId, lockedAccess, alwaysPassword, ask, askText): returns string` (Required)
Generate the script to execute when the dashbored is loaded. This can be used to setup onclick actions etc
* `htmlId`
The HTML id for the element
* `lockedAccess`
What locked access does the widget have (specified in the dashbored settings)
* `alwaysPassword`
What is the alwaysPassword value of the widget (specified in the dashbored settings)
* `ask`
What is the ask value of the widget (specified in the dashbored settings)
* `askText`
What is the askText value of the widget (specified in the dashbored settings)

_Hint: util.getElement(htmlId, name) can be used to get an element_

_Hint: util.generateWidgetAction(lockedAccess, alwaysPassword, ask, askText, yesCallback, noCallback) can be used to generate the widget action(s)_

#### `generateOnMsg: function(htmlId): returns string` (Required)
Generate the script to execute when a message comes from NodeRed
* `htmlId`
The HTML id for the element

#### `generateScript: function(): returns string`
Generate any extra scripts to add to the document