# Stucture
#### The general directory structure of the mobile app.

Much of this information is documented better at www.ionicframework.com. This page will focus on files specific to this app.

## Root
* **bower.json-** contains a list of client-side JavaScript plugins that can be installed with ``bower install``
* **package.json-** contains a list of dependencies that ionic and gulp depend on, can be installed with `npm install`
* **config.xml-** a file that ionic uses for meta-data and plugin information when building for Android and iOS


## /www
The actual contents of the app.
### /css
This contains the styling for the ionic app. The `.styl` are edited in development, and then ``gulp`` compiles them into minified `.css` files.
### /js
This directory's files are standard among angular apps.
* **app.js-** initiaties plugins, routing, and configuration for the app
* **controllers.js-** contains all of the individual page controllers (linked to pages via ui-router in app.js)
* **directives.js-** directives are the custom html elements and attributes that angular can use
* **services.js-** code that ties together the different controllers. With this app, **all requests to the API are managed by services.**

### /lib
Bower (http://bower.io) components (JavaScript plugins)
### /templates
Each file contains an invidiual page used by ionic (linked to controller via ui-router in app.js)
