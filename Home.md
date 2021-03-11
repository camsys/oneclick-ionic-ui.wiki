Welcome to the oneclick-ionic-ui wiki!<br>
# Initial setup 
This will help ensure a developer has all the NPM packages necessary to create a new project or start a new project.

## Install NodeJs 
Test if you already have NodeJs by running <br>
`node -v`<br>
At the time of writing you should have at least `v6.9.2`(current version `v6.15.1`)<br> 
If that doesn't return a result [install NodeJS](https://nodejs.org/en/download/) <br>
If you NodeJs is out of date then run the following <br>
`npm cache clean -f` <br>
`sudo npm install -g n` <br>
If NPM is not installed follow the instructions below then update node and npm again to ensure you are on the latest version.

### Optional: Install NVM
If you have multiple projects running varying versions of Node already, then installing a Node Version Manager maybe useful. See below for links:
- [nvm-sh](https://github.com/nvm-sh/nvm)
- [nvm-windows if you don't have WSL(Windows Subsystem for Linux)](https://github.com/coreybutler/nvm-windows)


## Install Node Package Manager (NPM)
Test if you already have npm by running <br>
`npm -v`<br>
At the time of writing you should have at least `3.10.9` (current version `v3.10.10`)<br>
If npm is out of date or not installed run
`npm install npm -g`

## Install Apache Cordova
Test if you already have Cordova by running <br>
`cordova -v`<br>
At the time of writing you should have at least `6.4.0` (current version `v8.0.0`)<br>
If Cordova is out of date or not installed run <br>
`npm install -g cordova` or `sudo npm install -g cordova`

## Install Ionic
Test if you already have Ionic by running <br>
`ionic -v`<br>
At the time of writing you should have at least `2.1.18`(current version `v5.4.16` as of 2021/03/11)<br> 
If Ionic is out of date or not installed run <br>
`npm install -g ionic` or `sudo npm install -g ionic`

## Install Other Dependencies
Run `npm install`

## Running the application
Run in the browser: <br>
`ionic serve`<br>
**BE SURE TO ALWAYS RUN THE SERVER WHILE TRYING TO TEST THE EMULATORS OR THEY WON'T RENDER ANYTHING**

***FIXME:*** Emulation instructions out of date (wilsonj806 2021/03/11)
Quick run on an emulator with logged resulst to the console:<br>
`ionic cordova emulate [platform] -l -c` ios, android, 

Run on a device or simulator:<br>
`ionic cordova run ios`<br>
If that fails with an error "“Error: Cannot read property ‘replace’ of undefined”" try the following: <br>
`cd platforms/ios/cordova/`<br>
`npm install ios-sim` <br>

`ionic cordova run android`<br>
If that fails with an error "“Error: Cannot read property ‘replace’ of undefined”" try the following: <br>
`cd platforms/android/cordova/`<br>
`npm install android`<br>
`cordova platform update android`
If that continues to fail go to: platfgorms/android/cordova/lib/emulator.js and change line 203 from `var num = target.split('(API level ')[1].replace(')', '');` to `var num = target.match(/\d+/)[0];`

To start a new ionic project the command should be <br>
`ionic start <APP NAME> --type=ionic-angular` <br>
From there you will have a variety of templates to use. This project is based on the side menu.


