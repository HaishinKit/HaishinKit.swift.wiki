> [!IMPORTANT]
> This guide has moved to [Docs.docc](https://github.com/HaishinKit/HaishinKit.swift/blob/main/HaishinKit/Sources/Docs.docc/migration-1.3.x-to-1.4.0.md). Future updates will be made there.
> See the [Migration Guide index](https://github.com/HaishinKit/HaishinKit.swift/blob/main/HaishinKit/Sources/Docs.docc/migration-guide.md) for all available guides.

## CaptureSettings
### 1.3.0
```swift
stream.captureSettings = [
    .fps: 30, // FPS
    .sessionPreset: AVCaptureSession.Preset.medium, // input video width/height
    // .isVideoMirrored: false,
    // .continuousAutofocus: false, // use camera autofocus mode
    // .continuousExposure: false, //  use camera exposure mode
    // .preferredVideoStabilizationMode: AVCaptureVideoStabilizationMode.auto
]
```

### 1.4.0
```swift
stream.frameRate = 30.0
stream.sessionPreset = .medium

stream.videoCapture(for: 0).isVideoMirrored = false
// stream.videoCapture(for: 0).preferredVideoStabilizationMode = AVCaptureVideoStabilizationMode.auto

let device = AVCaptureDevice.default(for: AVMediaType.video) // or stream.videoCapture(for: 0).device
do {
  try device.lockForConfiguration()
  device.exposurePointOfInterest = point
  device.exposureMode = continuousExposure ? .continuousAutoExposure : .autoExpose
  device.unlockForConfiguration()
} catch let error as NSError {
  logger.error("while locking device for exposurePointOfInterest: \(error)")
}
```

## muted
### 1.3.0
```swift
stream.audioSettings[.muted] = true
stream.videoSettings[.muted] = true
```
### 1.4.0
```
stream.hasAudio = false
stream.hasVideo = false
```
## Recording
### 1.3.0
```swift
stream.recordSettings = [
  AVMediaType.audio: [
  ],
  AVMediaType.video: [
  ]
]
stream.startRecording()
```

### 1.4.0
```swift
stream.startRecording([
  AVMediaType.audio: [
  ],
  AVMediaType.video: [
  ]
])
```

## ScreenCapture on iOS
### 1.3.0
```swift
stream.attachScreen(ScreenCaptureSession(shared: UIApplication.shared))
```

### 1.4.0
```swift
screen = IOUIScreenCaptureUnit(shared: UIApplication.shared)
screen.delegate = stream
screen.startRunning()

stream.publish("streamName")
```