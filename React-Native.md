## Getting Started
1. read [React Native](https://facebook.github.io/react-native/) Getting Started
2. learn [iOS Human Interface Guidelines](https://developer.apple.com/ios/human-interface-guidelines/) and [Material design](https://material.google.com)
3. check react-native UIExplorer examples
4.
  - iOS: www.raywenderlich.com/127936/submit-an-app-part-1
  - Android: 

### How to deliver beta app to testers
- Exporting Your App for Testing (iOS, tvOS, watchOS)
- http://facebook.github.io/react-native/docs/running-on-device-ios.html#content
- http://hockeyapp.net - more powerfull than testflight
- https://weluse.de/blog/react-native-deployment-with-fastlane.html

### Tips
- Is animation super slow? Check simulator - debug - slow animation toggle
- To set development / production mode, open XCode product - scheme - edit scheme. It sets `process.env.NODE_ENV` as well. Remember to comment right jsCodeLocation in AppDelegate.m
- To distribute app via HockeyApp, archive it with active scheme device set to Generic iOS device.
- Use user registered as Apple developer. Personal xy doesn't work.
- Every device has to be manually added to list of allowed devices, then app must be exported and deployed again.
- Once `.ipa` file is generated, drag and drop it to HockeyApp.
- For some reason, dead code removal for production must be disabled, otherwise tests broke the build.
- Disable device orientation landscape, it's rarely useful and will confuse users.

## Flexbox
- http://facebook.github.io/react-native/docs/style.html
- https://medium.com/@yoniweisbrod/a-mini-course-on-react-native-flexbox-2832a1ccc6#.445ilf1e7

## Links
- https://github.com/aerofs/react-native-auto-updater
- https://medium.com/@spencer_carli/how-to-setup-push-notifications-in-react-native-ios-android-30ea0131355e#.9abxwbi61
- https://blog.nativebase.io/adding-third-party-native-modules-using-react-native-cbcb9e3786ba#.iclri9tot
- https://medium.com/call-stack/login-users-with-facebook-in-react-native-4b230b847899
- https://medium.com/@dabit3/react-native-navigator-navigating-like-a-pro-in-react-native-3cb1b6dc1e30#.o0ciz65hz
- https://github.com/zalmoxisus/remote-redux-devtools
- https://react.parts/native
- https://medium.com/@dabit3/adding-custom-fonts-to-react-native-b266b41bff7f
- https://github.com/alucic/react-native-cheat-sheet (how to add custom font etc.)
- https://medium.com/the-exponent-log/react-native-meets-async-functions-3e6f81111173#.u16t40jsg
- http://www.mattzabriskie.com/blog/adventures-with-react-native
- https://medium.com/@tomgoldenberg/10-things-we-learned-while-building-a-react-native-app-44e22f1c06f

## Graphics and Animation
- https://github.com/oblador/react-native-vector-icons
- https://github.com/oblador/react-native-animatable

Check React Art, it's awesome. We can animate SVG easily via Animated.
- http://browniefed.com/blog/2015/05/03/getting-react-art-running-on-react-native/
- http://browniefed.com
- spring, decay animation explained https://code.facebook.com/posts/234067533455773/introducing-pop-the-animation-engine-behind-paper/

## How to install react-native-fbsdk
Can be tricky, but following installation steps carefully helps :-)
- https://github.com/facebook/react-native-fbsdk
- As for Application Delegate, paste first snippet right before return YES, second anywhere. https://gist.github.com/steida/244173bb957e4d6600bbb38b8ee0ad4a