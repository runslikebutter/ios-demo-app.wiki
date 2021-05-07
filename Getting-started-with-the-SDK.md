## Prerequisites

Before you install the SDK:

1. Create your App ID
2. Configuire WebHooks and implement calls notifications delivering to your mobile app
3. Get `ClientID` and `SecretID` from the ButterflyMX development team

## Installation

### CocoaPods

CocoaPods is a dependency manager for Cocoa projects. For usage and installation instructions, visit their website.

BMX XCFramework supports the following architectures:
Device - armv7, arm64
Simulator - x86_64

1. To integrate BMXCall and BMXCore XCFrameworks into your Xcode project using CocoaPods, specify it in your Podfile:

```
use_frameworks!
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
            config.build_settings['EXCLUDED_ARCHS[sdk=iphonesimulator*]'] = 'arm64 i386'
        end
      end
    end
end
```

**MODULE STABILITY WORKAROUND**: You must add this code, because BMXCall and BMXCore support module stability, but it is not directly supported in Cocoapods. This code will manually enable module stability for all of BMX's dependencies.

3. Run `pod install`

**Possible issues:**

1. "No such module `BMXCore` or `BMXCall`" compile error when building for simulator.
Xcode tries to find new arm64 arch for simulators in sdk but for now we do not support it, to fix the error you need to exclude arm64 arch for simulator sdk in the projects target build settings.
2. "`BMXCall` does not contain bitcode. You must rebuild it with bitcode enabled"
`BMXCall` does not support bitcode, disable Bitcode target build settings.
3. "Module `BMXCore` has no member named `shared`, Module `BMXCall` has no member named `shared`."
In Xcode 12 a class/struct in the framework can not has the same name as the framework, so
`BMXCore` class was renamed to `BMXCoreKit`

`BMXCall` class was renamed to `BMXCallKit`

## Initialization

**1. Add the following import statement:**

```
import BMXCore
import BMXCall
```

**2. Initialize the SDK each time the app starts.**

This code initializes the SDK when your app launches

```
let env = BMXEnvironment(backendEnvironment: .development)

BMXCoreKit.shared.configure(withEnvironment: env, logger: nil)
```

| Property name        | Description           |
| ------------- |:-------------|
| backendEnvironment     | Service's backend environment. Default value is `.development`. Make sure to use `.production` in your release build (App Store) |
| logger (Optional)      | Will be used default if not set      |

**3. Optional. Conform to BMXCoreDelegate protocol to receive logs from the SDK:**
Set the delegate:
```
BMXCoreKit.shared.delegate = self
```
and implement BMXCoreDelegate's logging method:
```
extension AppDelegate: BMXCoreDelegate {
    func logging(_ data: String) {
        print("BMXSDK Log: \(data)")
    }
}
```

## SDK capabilities

### User

**1. OAuth 2.0 Authorization**

```
let auth = BMXAuthProvider(secret: "", clientID: "")

BMXCoreKit.shared.authorize(authProvider: auth, callbackURL: URL(string: "demoapp://test")!, viewController: self) { result in
    switch result {
    case .error(let error):
    case .success(let user):
    }
}
```

SDK implements OAuth 2.0 protocol for authorization, the arguments you need to pass here is the `BMXAuthProvider` object, which should include the secret id and client id, callback URL and view controller which will present modal view controller with login form.

If you have your own OAuth 2.0 implementation you can call the method without `callbackURL` and `viewController` arguments, but the BMXAuthProvider object should contain `accessToken` and `refreshToken`.

```
let auth = BMXAuthProvider(secret: "", clientID: "", accessToken: "", refreshToken: "")

BMXCoreKit.shared.authorize(withAuthProvider: auth) { result in
    switch result {
    case .error(let error):
    case .success(let user):
    }
}
```

Also, you should pass the final callback url back to BMXCoreKit using `BMXCoreKit.shared.handle(url: URL)` from you app delegate like this:
```
func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey: Any] = [:]) -> Bool {
    BMXCoreKit.shared.handle(url: url)
    return true
}
```

Once user is logged in, you can fetch user's info using `BMXUser.shared.getUser()` method, otherwise it will return `nil`.

**2. Device registration (Optional)**

If you do not use your own server to distribute push notifications you might use ButterflyMX as APNS provider, for that you would need to register device tokens on ButterflyMX's server:
Both VoIP and/or Alert token can be registered by calling:

```
let alertToken = PushNotificationToken.alert(token: "testAlertToken")
let voipToken = PushNotificationToken.voip(token: "testVoipToken")
BMXCoreKit.shared.registerDevice(with: alert, voip, apnsSandbox: false) { result in }
```

The method receives variadic parameter, so you can pass one or multiple tokens at once.
After tokens are registered, you can update them by calling:

```
let newVoipToken = PushNotificationToken.voip(token: "newTestVoipToken")
BMXCoreKit.shared.updateDevice(with: newVoipToken, apnsSandbox: false) { result in }
```

In this case only the VoIP token will be updated.

**3. Logout an user**

```
BMXCoreKit.shared.logoutUser(completion:)
```

Calling `logoutUser(completion:)` will deregister all your device tokens so you won't receive any of push notifications.

### Calls

**1. Process an incomming call**

Once the SDK is initialized and configured, you can start processing incoming calls. 
As soon as you received a call use the following method to process it (it is required to have at least call's guid of the incoming call):

`BMXCallKit.shared.processCall(guid: String, completion: Result<CallStatus, ServiceError>))` 

This method will check the status of a call on BMX server and will prepare the SDK for the next step - previewing video of the call and answering it. In a completion block you can present an incoming view controller, a notification, report incoming CallKit call, etc. For example in the demo app we report an incoming call to CallKit and at the same time present our custom view controller with video view cause CallKit does not support video, so as soon as a user accepts the call on Callkit screen he will be switched to our custom view controller to continue the call with video capabilities.

Also you need to conform BMXCallDelegate protocol to get callbacks functionality.

```
BMXCallKit.shared.delegate = self
```

In this way you will know when the call is Accepted/Started/Ended/Canceled so you can update UI and notify a user.

```
extension AppDelegate: BMXCallDelegate {
   func callAccepted(_ call: CallStatus) {
   	// call is accepted - update accept button state to hangout
	}
   
	func callStarted(_ call: CallStatus) {
	}
   
	func callEnded(_ call: CallStatus) {
		// close call view controller, end CallKit call
	}
	 
   func callCanceled(_ call: CallStatus, reason: CallCancelReason) {
	}
}
```

**2. Preview call**

If a call has been processed and incoming call UI is presented a user can accept it or decline, in case the user accepts it - start previewing by calling:
```
 BMXCallKit.shared.previewCall(autoAccept: true)
```
in case a call is already answered by user on CallKit screen for example, so call will be accepted automatically after video preview is started.

Or
```
 BMXCallKit.shared.previewCall()
```
in case user did not answer the call yet but wanted to see the video preview first (for example user taps on push notification), in this case you will need to accept the call separately.

**NOTE:** To be able to see video preview, you need to conform `BMXCallDelegate` protocol and presend video views as on example:

```
extension IncomingCallViewController: BMXCallDelegate {
    func incomingVideoStarted(video: UIView) {
        self.incomingView = video
    }
		
    func outgoingVideoStarted(video: UIView) -> CGSize? {
        self.selfVideoView.addSubview(video)
        return self.selfVideoView
    }
}
```

**3. Get current call info**

Once you executed preview call, you can get it's info using `BMXCallKit.shared.activeCall` property. 

**4. Answer call**

NOTE: No need to call this method in case you called `BMXCallKit.shared.previewCall(autoAccept: true)` with autoAccept: true

Before mic/camera enabling you have to answer the call.

```
BMXCallKit.shared.answerCall()
```

**5. Decline call**

```
BMXCallKit.shared.declineCall()
```

**6. Hangup call**

```
BMXCallKit.shared.hangupCall()
```

**7. Open door**
NOTE: This will work only when a call is active, if the call in not active to open door use different method `BMXDoor.shared.openDoor()`

```
BMXCallKit.shared.openDoor()
```

**8. Mute/unmute microphone**

```
BMXCallKit.shared.muteMic()
BMXCallKit.shared.unmuteMic()
```

**9. Disable/enable camera**

```
BMXCallKit.shared.hideOutgoingVideo()
BMXCallKit.shared.showOutgoingVideo()
```

### Call Kit

When using CallKit you need to call `previewCall(autoAccept: true)` instead of `previewCall()` and `answerCall()` for answering, example:

```
func provider(_ provider: CXProvider, perform action: CXAnswerCallAction) {
   BMXCallKit.shared.previewCall(autoAccept: true)
   action.fulfill()
}
```

Also, you need to connect/disconnect audio device when audio session is activated/deactivated respectively:

```
func provider(_ provider: CXProvider, didActivate audioSession: AVAudioSession) {
    BMXCallKit.shared.connectSoundDevice()
}

func provider(_ provider: CXProvider, didDeactivate audioSession: AVAudioSession) {
    BMXCallKit.shared.disconnectSoundDevice()
}
```

### Door opening

There are two scenarios when:

**1. Call is active**

As was described above in "Calls" section #7 - call `BMXCallKit.shared.openDoor()` to open door.

**2. No active call**

Pass `tenant` and `panel` that you actually want to unlock to the method:
```
BMXDoor.shared.openDoor(panel:, tenant:, completion: { result in
   switch result {
      case .success():
                
      case .failure(let error):
               
   }
})
```

To get list of tenants and panels use methods respectively:

`BMXUser.shared.getTenants()`

`BMXUser.shared.getPanels(from tenant: TenantModel)`