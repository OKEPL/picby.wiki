## Setup 
* Download the repo (duh...)
* Install chocolatey (windows package manager) from [here](https://chocolatey.org/)
* Go to your terminal and install nodejs version: **12.8** (because of bug in metro bundler we can't use the latest node version [https://github.com/facebook/react-native/issues/26598](https://github.com/facebook/react-native/issues/26598). You can use this command: `choco install -y nodejs.install --version 12.8 --force`
* Install yarn (we use it instead of npm) https://yarnpkg.com/lang/en/
* Go to `picby_app` folder and run yarn install
* Go to `picby_graphql_api` and run yarn install
* Install redis: `choco install redis-64`
* Install the latest Android Studio and setup emulator. Refer to: [ReactNative docs](https://facebook.github.io/react-native/docs/getting-started)

## Running the app
* Go to the picby_app folder
* To run the app you need to have two terminal windows open. In one run `yarn start` this will start the [Metro Bundler](https://facebook.github.io/metro/). Keep it open and running
* To start the android app run `yarn android` command. This will attempt to run the app on your phone (if connected) or run the emulator available in Android Studio.

## Running the server
* Go to the picby_graphql_api folder
* Be sure to install postgresql drivers `https://chocolatey.org/packages/postgresql` and download pgAdmin for windows: [pgAdmin](https://www.pgadmin.org/download/).
* using pgAdmin create user "test" with "test" password. Refer to `picby_graphql_api/ormconfig.js` file for all setup values.
* run `yarn start` to start the server
