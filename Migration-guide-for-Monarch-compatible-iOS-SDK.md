## Introduction
We updated our SDK with the multiple video call providers support. The provider is chosen based on the software installed on an Intercom. SDK automatically identifies the source of the call and handles the processing for the SDK users. Users only need to a pass the call id retrieved from Push Notification to the SDK just like before.

Below is the steps to migrate to Monarch compatible SDK BMXCall 2.0.0

## Stop using BMXCallKit.delegate
Since BMXCallKit 2.0.0 stops supporting BMXCallDelegate, you need to stop using BMXCallKit.delegate and use IncomingCallUIInputs and CallStatusDelegate instead.

## Use IncomingCallUIInputs and CallStatusDelegate

1. Make the UIViewController which is in charge of the presentation of your video call views conform to BMXCall.IncomingCallUIInputs
2. Implement the BMXCall.IncomingCallUIInputs protocol functions
```Swift
func setupWaitingForAnsweringCallUI()    
    
func getInputVideoViewSize() -> CGSize
func getOutputVideoViewSize() -> CGSize
func displayIncomingVideo(from view: UIView)
func displayOutgoingVideo(from view: UIView)
            
func updateSpeakerControlStatus()
func updateMicrophoneControlStatus()
func updateCameraControlStatus()
```
3. Implement the CallStatusDelegate protocol functions
```Swift
func callConnected()
func callAccepted(from call: Call, usingCallKit: Bool)
func callCanceled(callId: String, reason: CallCancelReason, usingCallKit: Bool)
func callEnded(callId: String, usingCallKit: Bool)
```

### You may need to use IncomingCallUIInputs.delegate for some functions

* for `updateSpeakerControlStatus` function, you need to check `IncomingCallUIInputs.delegate?.speakerEnabled`
* for `updateMicrophoneControlStatus` function, you need to check `IncomingCallUIInputs.delegate?.micEnabled`
* for `updateCameraControlStatus` function, you need to check `IncomingCallUIInputs.delegate?.cameraEnabled`

Please check the demo app for more details.

## Set BMXCallKit.shared.incomingCallPresenter and BMXCallKit.shared.callStatusDelegate
You need to set BMXCallKit.shared.incomingCallPresenter and BMXCallKit.shared.callStatusDelegate before you call BMXCallKit.processCall.

## Call BMXCallKit.processCall
```Swift
public func processCall(guid: String,
                            callType: CallType = .callkit,
                            completion: @escaping (Result<Call, BMXCore.ServiceError>) -> Void)
```
