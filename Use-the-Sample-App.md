To become familiar with the ButterflyMX iOS SDK, review our demo app with basic functionality implemented.

## To get started with the sample app
_Compatible with Xcode >= 11.2.1_

1. Update the bundle identifier of the demo target
2. Provide the ButterflyMX development team with your VoIP Services Certificate ([how to configure VoIP Push Notifications](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/EnergyGuide-iOS/OptimizeVoIP.html))
3. Get `ClientID` and `SecretID` from the ButterflyMX development team

## Use the Sample App
1. Download the sample app from the current repository
2. Run `pod install` from the project folder
3. Open `ButterflyMX Demo.xcworkspace`
4. Select `ButterflyMX Demo` project and set your bundle identifier
5. In AppDelegate.swift replace `secret` and `clientID` with your ids:
```
let auth = BMXAuthProvider(secret: "your secret id", clientID: "your client id")
```
6. Setup the environment using BMXEnvironment objects (development or production).
```
let env = BMXEnvironment(backendEnvironment: .development)
```
7. Run the project!