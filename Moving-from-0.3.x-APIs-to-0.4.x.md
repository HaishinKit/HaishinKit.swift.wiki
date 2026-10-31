> [!IMPORTANT]
> This guide has moved to [Docs.docc](https://github.com/HaishinKit/HaishinKit.swift/blob/main/HaishinKit/Sources/Docs.docc/migration-0.3.x-to-0.4.x.md). Future updates will be made there.
> See the [Migration Guide index](https://github.com/HaishinKit/HaishinKit.swift/blob/main/HaishinKit/Sources/Docs.docc/migration-guide.md) for all available guides.

## VideoIOView to LFView and GLLFView
* LFView supports preview for AVCaptureSession
* GLLFView supports RTMP playback and CIFilter image.

### 0.3.x
```swift
var rtmpConnection:RTMPConnection = RTMPConnection()
var rtmpStream:RTMPStream = RTMPStream(rtmpConnection: rtmpConnection)

view.addSubview(rtmpStream.view)
```
### 0.4.x
```swift
var lfView:LFView = LFView(frame: view.bounds)
// if you want to use VisualEffect plugin.
// var lfView:GLLFView = GLLFView(frame: view.bounds)
var rtmpConnection:RTMPConnection = RTMPConnection()
var rtmpStream:RTMPStream = RTMPStream(rtmpConnection: rtmpConnection)

lfView.attachStream(rtmpStream)
view.addSubview(lfView)
```

## AVMixer.class static methods are moved to DeviceUtil.class
### 0.3.x
```swift
httpStream.attachCamera(AVMixer.deviceWithPosition(.Back))
```

### 0.4.x
```swift
httpStream.attachCamera(DeviceUtil.deviceWithPosition(.Back))
```