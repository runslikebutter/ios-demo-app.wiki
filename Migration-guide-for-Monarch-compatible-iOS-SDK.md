Below is the steps to migrate to Monarch compatible SDK BMXCall 2.0.0

## Stop using BMXCallKit.delegate
Since BMXCallKit 2.0.0 stop supporting BMXCallDelegate, you need to stop using BMXCallKit.delegate and use IncomingCallUIInputs instead.

Make IncomingCallViewController conform to BMXCall.IncomingCallUIInputs
Implement the delegate functions

```Swift
func setupWaitingForAnsweringCallUI()    
func handleCallConnected()
func handleCallEnded(guid: String, usingCallKit: Bool)
func handleCallAccepted(from call: Call, usingCallKit: Bool)
    
func getInputVideoViewSize() -> CGSize
func getOutputVideoViewSize() -> CGSize
func displayIncomingVideo(from view: UIView)
func displayOutgoingVideo(from view: UIView)
            
func updateSpeakerControlStatus()
func updateMicrophoneControlStatus()
func updateCameraControlStatus()
```
