The following guide will explain how to build a widget for the NodeRed Dashbored project.

# General Knowledge
* Each widget is contained within a node module in the `widgets` folder.
* To include a widget in the project it needs to be added to the `widgets/widgets.js` file with the correct structure specified below.

## Properties / Methods
The following are the properties / methods relevant to the widget functionality.

### `configHTML: string`
The HTML to add to the configuration dashbored on the NodeRed flow. See [Node Properties](https://nodered.org/docs/creating-nodes/properties)