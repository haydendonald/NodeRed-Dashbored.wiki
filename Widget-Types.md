# Toggle Button
![](https://github.com/haydendonald/NodeRed-Dashbored/blob/main/img/widgets/toggleButton.png)

Switches between two states. Useful for on/off applications.

## Properties
* `Text`: The text of the button
* `On Value`: The value where the state of the button is "on"
* `Off Value`: The value where the state of the button is "off"

## Messages
This sends out a payload containing the current `state` which can be one of the on or off values

## CSS
* `.on`: The class added to the button when it's "on"
* `.off`: The class added to the button when it's "off"

# Button Selector
![](https://github.com/haydendonald/NodeRed-Dashbored/blob/main/img/widgets/buttonSelector.png)

This allows for a selection of a value using a simple button layout

## Properties
* `Options`: Add the buttons that can be pressed by the user

## Messages
This sends out a payload containing the current `value`

## CSS
There are no specific CSS classes

# Horizontal Stack
![](https://github.com/haydendonald/NodeRed-Dashbored/blob/main/img/widgets/horStack.png)

Stacks many other widgets horizontally

## Properties
* `Widgets`: The selection of widgets to display in their order

## Messages
None.

## CSS
None.

# Vertical Stack
![](https://github.com/haydendonald/NodeRed-Dashbored/blob/main/img/widgets/vertStack.png)

Stacks many other widgets vertically

## Properties
* `Widgets`: The selection of widgets to display in their order

## Messages
None.

## CSS
None.

# General CSS 
The types all support the following CSS
* `#widget`: Apply styling to the widget container
* `#title`: Apply styling to the title
* `#content`: Apply styling to the content under the title