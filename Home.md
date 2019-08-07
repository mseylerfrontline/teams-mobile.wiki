# TEAMS Mobile App

#### This repo contains the ionic wrapper for the TEAMS mobile app.

## Installing
1. Install nodejs (www.nodejs.org) . (for mac/brew do: npm install -g node nodejs)
2. Install cordova ``npm install -g cordova``
3. Install ionic ``npm install -g ionic``
4. Install gulp ``npm install -g gulp``  

#### In the repo's directory

1. Install packages ``npm install``
2. Install plugins ``ionic platform add browser``

## Build tools
*  Gulp
   * ``gulp stylus`` compiles .styl files to css (http://learnboost.github.io/stylus/)
   * ``gulp watch`` watches the directory for changes to .styl files and automatically compiles

## Running the app
*  In a browser
  *  ``ionic serve``  
  *  Opens a tab in a browser with a version of the app that automatically reloads when any files are modified.  
  *  I recommend you use Chrome's "emulate" feature for the best testing experience
*  On Android
  *  ``ionic platform add android`` (only needs to be run once)  
  *  ``ionic run android``  
  *  If a valid Android device is connected via adm (Android Device Manager), automatically installs on said device, otherwise opens an emulator.  
  *  You can visit ``chrome://inspect/#devices`` to inspect the app running natively on the device.