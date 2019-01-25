To become familiar with the SDK you can review our demo app with basic functionality implemented.

1. Download the sample app
2. Run `pod install` from the project folder
3. Open `ButterflyMX Demo.xcworkspace`
4. Select `ButterflyMX Demo` project and set your bundle identifier
5. In AppDelegate.swift replace `secret` and `clientID` with your ids:
``` let auth = BMXAuthProvider(secret: "your secret id", clientID: "your client id")```
6. Run the project!