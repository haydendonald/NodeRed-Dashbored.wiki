The following are utility functions available for use.

# In the dashbored (web)
#### `addOnLoadFunction: function(fn)`
Add a function to call when the page loads
* `fn: ()`
The function to execute
#### `addOnMsgFunction: function(fn)`
Add a function to call when a message is received from NodeRed
* `fn: (msg)`
The function to execute
### `print: function(type, message)`
Print to the console
#### `formatAMPM: function(date): returns string`
Format a date object to 12:00 pm
#### `hideShowElement: function(id, show, sec=0.2)`
Hide or show an element
* `id`
The id of the element to hide or show
* `show`
Should it be shown? true = yes
* `sec`
How long should it take to fade in/out
#### `message: function(type, title, description, closeAfterSec=3)`
Show a message at the top of the dashbored
* `type`
The type of message (`info, error, warning, success`)
* `title`
The title of the message
* `description`
The description of the message
* `closeAfterSec`
How long should the message be open. (`true closes the message, false will not close the message`)



# In the node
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
#### `randString: function() return string`
Generate a random string
#### `formatAMPM: function(date): returns string`
Format a date object to 12:00 pm