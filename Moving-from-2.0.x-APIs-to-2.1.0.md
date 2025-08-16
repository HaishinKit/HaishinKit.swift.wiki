# Package
In this version, we have restructured the module configuration. The RTMP-related features that were previously in HaishinKit have been moved to RTMPHaishinKit.

## Import

### 2.0.x
```swift
import HaishinKit

let connection = RTMPConnection()
```

### 2.1.x
```swift
import HaishinKit
import RTMPHaishinKit

let connection = RTMPConnection()
```

# MediaMixer

## Change in behavior
Since around iOS 18, when attaching a device during capture with AVCaptureMultiCamSession, the application’s UI becomes locked for several seconds. To address this, we have changed the behavior to start capture manually.

### 2.0.x
```swift
import HaishinKit

let mixer = MediaMixer()
// Capture was automatically started under certain conditions.
await mixer.attachVideo(AVCaptureDevice.default(.builtInWideAngleCamera, for: .video, position: .back))
await mixer.addOutput(view)
```

### 2.1.0
```swift
import HaishinKit

let mixer = MediaMixer()
await mixer.attachVideo(AVCaptureDevice.default(.builtInWideAngleCamera, for: .video, position: .back))
await mixer.addOutput(view)

// Calling startRunning() is now required.
await mixer.startRunning()
```

