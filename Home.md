Welcome to the oneclick-ionic-ui wiki!<br>
# Initial setup 
This will help ensure a developer has all the npm packages necessary to create a new project or start a new project.

## Install NodeJs 
Test if you already have NodeJs by running <br>
```
node -v
```

At the time of writing you should have at least `v6.9.2`(current working version `Node@10.13.0` as of 2021/03/22). If that doesn't return a result [install NodeJS](https://nodejs.org/en/download/).

If you NodeJs is out of date then check the [Install NVM Section](#optional-install-nvm) for details on installing a version manager for Node.


If npm is not installed follow the instructions below then update NodeJs and npm again to ensure you are on the latest version.

## Install Node Package Manager (NPM)
Test if you already have npm by running:

```
npm -v
```

At the time of writing you should have at least `3.10.9` (current version `npm@6.4.1`).
If npm is out of date run:

```
npm install npm -g
```

Note that as of NodeJs version 0.6.2, npm comes bundled with NodeJs, so if you don't have npm installed, check your NodeJs version.

### Optional: Install NVM
If you have multiple projects running varying versions of Node already, then installing a Node Version Manager maybe useful. See below for links:
- [nvm-sh](https://github.com/nvm-sh/nvm)
- [nvm-windows if you don't have WSL(Windows Subsystem for Linux)](https://github.com/coreybutler/nvm-windows)

## Install Apache Cordova
Test if you already have Cordova by running <br>
```
cordova -v
```
At the time of writing you should have at least `6.4.0`. If Cordova is out of date or not installed run:
`npm install -g cordova@6.4.0` or `sudo npm install -g cordova@6.4.0`

## Install Ionic
Test if you already have Ionic by running <br>
```
ionic -v
```
At the time of writing you should have at least `2.1.18`(current version `v5.4.16` as of 2021/03/11). If Ionic is out of date or not installed run:
`npm install -g ionic` or `sudo npm install -g ionic`

Note: the `ionic` CLI package that we're using is the predecessor of @ionic/cli`. **Do not** install `@ionic/cli` as this will crash when you try to run the app.

## Install Other Dependencies
Run `npm install`

This should auto-generate or auto-update the package-lock.json so if it doesn't do that, then check the log of your terminal.

## Running the application
Run in the browser: <br>
```
ionic serve
```
**BE SURE TO ALWAYS RUN THE SERVER WHILE TRYING TO TEST THE EMULATORS OR THEY WON'T RENDER ANYTHING**

***FIXME:*** Emulation instructions out of date (wilsonj806 2021/03/11)
- this may require a newer version of NodeJS installed to work(tested with NodeJS@10.13.0 and it works)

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


