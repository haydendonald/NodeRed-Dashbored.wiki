The following guide will explain how to build a widget for the NodeRed Dashbored project.

# General Knowledge
* Each widget is contained within a node module in the `widgets` folder.
* To include a widget in the project it needs to be added to the `widgets/widgets.js` file with the correct structure specified below.

## Properties / Methods
The following are the properties / methods relevant to the widget functionality.
### `style: object`
The default styling options for the widget. This effects how the widget is drawn on the dashbored
* `heightMultiplier: number`
Multiplies the default widget height
* `widthMultiplier: number`
Multiplies the default widget height
* `minWidth: number`
The minimum width for this widget
* `minHeight: number`
The minimum height for this widget
* `maxWidth: number`
The maximum height for this widget
* `maxHeight: number`
The maximum height for this widget

### `configHTML: string` (required)
The HTML to add to the configuration on the NodeRed flow. See [Node Properties](https://nodered.org/docs/creating-nodes/properties)
### `configScript: object` (required)
The scripts to be executed by the configuration on the NodeRed flow. See [Node Properties](https://nodered.org/docs/creating-nodes/properties)
* `oneditprepare: string`
Code to execute before the panel is opened.
* `oneditsave: string`
Code to execute when the user hits the save button.
* `oneditcancel: string`
Code to execute when the user hits the cancel button.
* `reset: string`
Code to execute when the user hits the reset configuration button. It is expected this will populate the options with the defaults

### `defaultConfig: object` (required)
The default configuration settings for the widget. See [Node Properties](https://nodered.org/docs/creating-nodes/properties)

### `config: object` (required)
The object to store the current configuration settings in

### `getDefaultValues: function(): returns object` (required)
Expected to return the default values

### `setupWidget: function(config)` (required)
Sets up the widget, for example reading the configuration settings and populating this into the config object
* `config: object`
The config options specified in the NodeRed settings

### `onClose: function()` (required)
When the node closes or redeploys

### `onMessage: function(msg)` (required)
When a message is received from the dashbored
* `msg: object` The msg coming from the dashbored

### `onFlowMessage: function(msg)` (required)
When a message is passed to the node from NodeRed
* `msg: object` The msg coming from the NodeRed input

### `generateCSS: function(htmlId): return string` (required)
Generate and return the CSS for the widget.
* `htmlId`
The HTML id for the element (this is randomly generated and must use this id for example <htmlId>_button)

_Hint: util.generateCSS(id, selector, name, css) can be used to generate the CSS_

## `generateHTML: function(htmlId): return string` (required)
Generate the HTML for the widget
* `htmlId`
The HTML id for the element (this is randomly generated and the widget must use this id for example <htmlId>_button)

_Hint: util.generateTag(id, tagName, name, innerHTML, attributes) can be used to generate the HTML_

_Hint: util.generateCSSClass(id, name) can be used to generate a class name which has been generated using util.generateCSS()_

## `generateOnload: function(htmlId, lockedAccess, alwaysPassword, ask, askText): returns string` (Required)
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

## `generateOnMsg: function(htmlId): returns string` (Required)
Generate the script to execute when a message comes from NodeRed
* `htmlId`
The HTML id for the element

## `generateScript: function(): returns string`
Generate any extra scripts to add to the document

# Useful functions callable within a widget

## `sendToFlow: function(msg)`
Can be called to send a message to the NodeRed flow
## `sendToDashbored: function(id, payload)`
Can be called to send a message to the dashbored
* `id`
The node id to send the message to (can use node.id)
* `payload`
The message object to send
## `setValue: function(name, value)`
Set a value
## `getValue: function(name): returns value`
Get a value