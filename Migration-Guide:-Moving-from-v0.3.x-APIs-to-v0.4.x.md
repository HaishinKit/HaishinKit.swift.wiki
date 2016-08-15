## VideoIOView to LFView and GLLFView
* LFView supports preview for AVCaptureSession
* GLLFView supports RTMP playback and CIFilter image.

### 0.3.x
```swift
var rtmpConnection:RTMPConnection = RTMPConnection()
var rtmpStream = RTMPStream(rtmpConnection: rtmpConnection)

view.addSubview(rtmpStream.view)
```
### 0.4.x
```swift
var lfView:GLLFView = GLLFView(frame: view.bounds)
var rtmpConnection:RTMPConnection = RTMPConnection()
var rtmpStream = RTMPStream(rtmpConnection: rtmpConnection)

lfView.attachStream(rtmpStream)
view.addSubview(lfView)
```