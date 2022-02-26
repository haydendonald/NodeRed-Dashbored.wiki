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