# Simplified Process
To generate the dashbored the process is as follows:
1. Original HTML is loaded from `index.html`
2. The HTML specific items are generated
3. The dashbored HTML and CSS is added
4. The pages in the dashbored are generated along with the widgets
5. The page is finalised and sent to the client
6. The websocket is opened by the client

It is expected that the widgets will populate their initial values during the generation stage and will accept updates via the websocket.

# Web Utility Functions
The following functions can be utilized within the dashbored
### `addOnLoadFunction(fn())`
Adds a function to be called when the webpage is first loaded. Here a widget for example can setup it's event handlers (eg adding onclick to a button)
* `fn`: The function to run

### `addOnMsgFunction(fn(msg))`
Adds a function to be called when a message comes from NodeRed through the websocket.
* `fn`: The function to run with parameter `msg` which is the msg sent from NodeRed

### `print(type, message)`
Prints to the console
* `type`: The type of message. `debug` will only print when debug mode is enabled otherwise this will be populated as [`debug`] - `message`
* `message`: The message

### `formatAMPM(date)`
Formats a date object to `12:00 am`
* `date`: The date object

### `sendNodeMsg(id, payload)`
Send a message to NodeRed over the websocket
* `id`: The id of the widget or command
* `payload`: The payload message to be sent

### `hideShowElement(id, show, sec = 0.2)
Hide or show a HTML element and fade it in and out
* `id`: The HTML id to select
* `show`: Are we hiding or showing the element (`true, false`)
* `sec`: The time to take to fade (`Default = 0.2s`)