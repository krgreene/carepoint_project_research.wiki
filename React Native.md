## What is React Native and how does it differ from Flutter and Ionic?

React Native is a library for building native mobile apps in JavaScript. It adds native components such as views to React, allowing apps to access native APIs. The JavaScript code runs in a Virtual Machine and connects to native modules via the React Native bridge. 

Flutter is developed by Google and based on the Dart language. It is a UI toolkit for developing cross platform applications. Flutter has built-in Material and Cupertino widgets for Android and iOS respectively. Apps developed in Flutter compiles to native machine code. Flutter and Dart can be integrated in existing applications written in native code and is supported by the platform IDEs.

Ionic is framework for UI development which renders content on mobile platforms in Web Views. Ionic uses HTML, CSS and JavaScript to compose cross-platform, interactive UIs. It can also be integrated with React and Angular. However, Ionic creates hybrid web apps rather than native apps and uses Capacitor or Cordova plugins to gain access to native APIs.

Sources:

https://flutter.dev/

https://ionicframework.com/docs

https://reactnative.dev/docs/

https://www.reactnative.guide/3-react-native-internals/3.1-react-native-internals.html

https://blog.logrocket.com/react-native-vs-ionic/

https://nevercode.io/blog/flutter-vs-react-native-a-developers-perspective/



## Differences between React Native CLI and Expo

Expo generally makes building and testing React Native apps simpler. Expo can port the app to multiple devices simultaneously during testing, including over WiFi. It also includes a browser interface for debugging the app and several features such as a mobile app to facilitate deployment and sharing the app over the internet. Apps can be published to Expo servers. Expo focuses on simplicity while React Native CLI gives more control over the development process. Expo apps are generally larger in size than apps built with Native CLI due to bundled modules. You are also limited to the React Native version supported by Expo as well as the supported native APIs.

React Native CLI uses different build systems for Android and iOS. Android Studio and XCode can be used to test and build apps for each respective platform. Expo provides built-in utilities for building both Android and iOS apps.

While React Native CLI allows the use of platform native code, Expo does not. To regain this advantage, the app must first be ejected from Expo. 

Note: `react-native-webview-leaflet` only works with `expo`.

Sources:

https://xencov.com/blog/react-native-expo-vs-react-native-cli

https://techstacker.com/react-native-expo-vs-react-native-cli-whats-the-difference/

https://apiko.com/blog/expo-vs-vanilla-react-native/

https://programmingwithmosh.com/react-native/expo-or-not-building-react-native-apps/



## Steps to publish a React Native app

### Play Store

1. Generate a signed app bundle using Android Studio. Also choose to export the key to be used with Google Play App Signing.
1. Test the app before uploading the bundle to Play Store. 
1. App Signing needs to be configured in the Google Play Console. Also provide the app description, screenshots and other details necessary for Play Store.

### App Store with Expo CLI

1. Configure the `app.json` file.
1. Build the app using `expo build: ios`.
1. Download the archive.
1. Create a new app in iTunes Connect.
1. Use XCode to submit the app.

Sources:

https://reactnative.dev/docs/signed-apk-android

https://docs.expo.io/distribution/building-standalone-apps/

https://codeburst.io/how-to-deploy-a-create-react-native-app-to-the-appstore-229a8fa36fb1

