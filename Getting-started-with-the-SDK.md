## Prerequisites

Before you install the SDK:
1. Create your App ID
2. Prepare your project and provide the ButterflyMX development team with your VoIP Services Certificate ([how to configure VoIP Push Notifications](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/EnergyGuide-iOS/OptimizeVoIP.html))
3. Get `ClientID` and `SecretID` from the ButterflyMX development team

## Installation

### CocoaPods

CocoaPods is a dependency manager for Cocoa projects. For usage and installation instructions, visit their website. 

BMX XCFramework supports the following architectures:
Device - armv7, arm64
Simulator - x86_64

1. To integrate BMXCall and BMXCore XCFrameworks into your Xcode project using CocoaPods, specify it in your Podfile:

```
pod 'BMXCall', '~> 1.0.13'
pod 'Japx/CodableAlamofire', :git => 'https://github.com/runslikebutter/Japx'
```

Until `Japx/CodableAlamofire` BMX dependency original repo is not updated with support of XCFramework you must use our fork with a fix.

2. Add the following to the bottom of your Podfile:

```
post_install do |installer|
    installer.pods_project.targets.each do |target|
      if ['BMXCall', 'BMXCore', 'Alamofire', 'Japx', 'OAuthSwift'].include? target.name
        target.build_configurations.each do |config|
            config.build_settings['BUILD_LIBRARY_FOR_DISTRIBUTION'] = 'YES'
        end
      end
    end
end
```

**MODULE STABILITY WORKAROUND**: You must add this code, because BMXCall and BMXCore support module stability, but it is not directly supported in Cocoapods. This code will manually enable module stability for all of BMX's dependencies.

3. Run `pod install`

**Possible issues:**

1. "No such module `BMXCore` or `BMXCall`" compile error when building for simulator.
Xcode tries to find new arm64 arch for simulators in sdk but for now we do not support it, to fix the error you need to exclude arm64 arch for simulator sdk in the projects target build settings like on the image below.

2. "`BMXCall` does not contain bitcode. You must rebuild it with bitcode enabled"
`BMXCall` does not support bitcode, disable Bitcode target build settings.

3. Module `BMXCore` has no member named `shared`, Module `BMXCall` has no member named `shared`
In xcode 12 a class/struct in the framework can not has the same name as the framework, so
`BMXCore` class was renamed to `BMXCoreKit`
`BMXCall` class was renamed to `BMXCallKit`

## Initialization

**1. Import BMXCore and BMXCall**

**2. Initialize the SDK each time the app starts.**

```
let env = BMXEnvironment(backendEnvironment: .development)

BMXCore.shared.configure(withEnvironment: env)
```

**3. Once the SDK is initialized and configured, you will want to configure call push notifications.**

```
BMXCall.shared.notificationsDelegate = self
```

The SDK is not configured to receive push notifications, so you do need to do that in your app (please use demo app as an example), once you done with that just implement PKPushRegistryDelegate protocol and in a method `pushRegistry(_:didReceiveIncomingPushWith:for:)` call `BMXCore.shared.registerPushKitToken(pushCredentials.token)` to register device's token and in `pushRegistry(_:didReceiveIncomingPushWith payload:for:)` call `BMXCall.shared.processCall(payload: payload)` to process an incoming call push notification ([how to configure VoIP Push Notifications](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/EnergyGuide-iOS/OptimizeVoIP.html)).

Also you need to conform BMXCallNotificationsDelegate to get callbacks functionality.
```
extension AppDelegate: BMXCallNotificationsDelegate {
    func callReceived(_ call: Call) {
        // call is received, now you can preview call using `BMXCall.shared.previewCall` and `call.guid`
    }

    func callCanceled(_ call: Call, reason: CallCancelReason) {
       // call is canceled
    }
}
```

## SDK capabilities

### User

**1. OAuth 2.0 Authorization**
```
let auth = BMXAuthProvider(secret: "", clientID: "")

BMXCore.shared.authorize(authProvider: auth, callbackURL: URL(string: "demoapp://test")!, viewController: self) { result in
    switch result {
    case .error(let error):
    case .success(let user):
    }
}
```

SDK implements OAuth 2.0  protocol for authorization, the arguments you need to pass here is the `BMXAuthProvider ` object, which should include the secret id and client id, callback URL and view controller which will present modal view controller with login form.

If you have your own OAuth 2.0 implementation you can call the method without `callbackURL` and `viewController` arguments, but the BMXAuthProvider object should contain `accessToken` and `refreshToken`.

```
let auth = BMXAuthProvider(secret: "", clientID: "", accessToken: "", refreshToken: "")

BMXCore.shared.authorize(authProvider: auth) { result in
    switch result {
    case .error(let error):
    case .success(let user):
    }
}
```

Once user is logged in, you can fetch user's info using `BMXUser.shared.getUser()` method, otherwise it will return `nil`.

**2. Device registration**

If you do not use your own server to send push notifications you might need to register device tokens on ButterflyMX's server:

** BMXCore <= v1.0.9

Only VoIP token can be registered by calling:
```
let voipToken = "testVoipToken"
BMXCore.shared.registerPushKitToken(voipToken, apnsSandbox: true)
```

** BMXCore > 1.0.9

Both VoIP and/or Alert token can be registered by calling:

```
let alertToken = PushNotificationToken.alert(token: "testAlertToken")
let voipToken = PushNotificationToken.voip(token: "testVoipToken")
BMXCore.shared.registerDevice(with: alert, voip, apnsSandbox: false) { result in }
```
The method receives variadic parameter, so you can pass one or multiple tokens at once.
After tokens are registered, you can updated them by calling:
let newVoipToken = PushNotificationToken.voip(token: "newTestVoipToken")
```
BMXCore.shared.updateDevice(with: voip, apnsSandbox: false) { result in }
```
In this case only the VoIP token will be updated.

**3. Logout an user**
```
BMXCore.shared.logoutUser(completion:)
```
Please note(only with BMXCore version > 1.0.9): calling `logoutUser(completion:)` will deregister all your device tokens so you won't receive any of push notifications.

### Calls

**1. Preview call**

Starts the video preview of a call, so then you can answer or decline it.
```
BMXCall.shared.previewCall()
```

_**NOTE:**_ To be able to see video preview, you need to conform `BMXCallDelegate` protocol using `BMXCall.shared.delegate`

Example:
```
extension IncomingCallViewController: BMXCallDelegate {
    func incomingVideoStarted(video: UIView) {
        self.incomingView = video
    }

    func outgoingVideoStarted(video: UIView) -> UIView? {
        self.selfVideoView.addSubview(video)
        return self.selfVideoView
    }

    func callEnded(_ call: Call) {
        self.dismiss(animated: true, completion: nil)
    }
}
```

**2. Get current call info**

Once you executed preview call, you can get it's info using `BMXCall.shared.activeCall` property.

**3. Answer call**

Before mic/camera enabling you have to answer the call.

```
BMXCall.shared.answerCall()
```

**4. Decline  call**

```
BMXCall.shared.declineCall()
```

**5. Hangup call**

```
BMXCall.shared.hangupCall()
```

**6. Open door**

```
BMXCall.shared.openDoor()
```

**7. Mute/unmute microphone**

```
BMXCall.shared.muteMic()
BMXCall.shared.unmuteMic()
```

**8. Disable/enable camera**

```
BMXCall.shared.hideOutgoingVideo()
BMXCall.shared.showOutgoingVideo()
```

### Call Kit

When using CallKit you need to call `previewCall(autoAccept: true)` instead of `previewCall()` and `answerCall()` for answering, example: 

```
func provider(_ provider: CXProvider, perform action: CXAnswerCallAction) {
   BMXCall.shared.previewCall(autoAccept: true)
   action.fulfill()
}
```

Also, you need to connect/disconnect audio device when audio session is activated/deactivated respectively:

```
func provider(_ provider: CXProvider, didActivate audioSession: AVAudioSession) {
    BMXCall.shared.connectSoundDevice()
}

func provider(_ provider: CXProvider, didDeactivate audioSession: AVAudioSession) {
    BMXCall.shared.disconnectSoundDevice()
}
```