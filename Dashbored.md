# The Dashbored
Is a "website" served which contains pages, and widgets.

### Options
* `headerImage`: The image "logo" to display in the header
* `headerText`: The text to display in the header
* `showClock`: Should the clock be shown in the header (`yes, no`)
* `showWeather`: Should the weather information be shown in the header (`yes, no`)
* `navMode`: Where should the navigation bar be generated. (`top, left, bottom`)

### Widget
Is an element that can be added to a dashbored or dashboreds which automatically generates itself on the dashbored.

`<widget id=""></widget>`
* `id`: the id of the widget node in NodeRed
* `locked-access`: Should this be accessible if the dashbored is locked (`"yes", "no", "password"`) [Not implemented]
* `always-password`: This will always ask for password regardless of the lock status (`"yes", "no"`)
* `ask`: When clicked should it ask before proceeding (`"yes", "no"`) [Not implemented]
* `ask-text`: The text displayed in the ask popup [Not implemented]

### Page
Is a page within a dashbored with a button on the navigation bar which contains widgets and other elements.

`<page name="" icon=""></page>`
* `name`: The name of the page, this is displayed in the navigation menu
* `icon`: The icon of the page, this is also displayed in the navigation menu (Icons are from [Font Awesome v5](https://fontawesome.com/v5/search))
* `navigation-visibility`: Should this be visible in the navigation menu (`"yes", "no"`)
* `locked-access`: Should this be accessible if the dashbored is locked (`"yes", "no", "password"`)
* `always-password`: This will always ask for password regardless of the lock status (`"yes", "no"`)