## VideoSettings
### 1.4.0
```swift
stream.videoSettings = [
    .width: 640, // video output width
    .height: 360, // video output height
    .bitrate: 160 * 1000, // video output bitrate
    .profileLevel: kVTProfileLevel_H264_Baseline_3_1, // H264 Profile require "import VideoToolbox"
    .maxKeyFrameIntervalDuration: 2, // key frame / sec
]

stream.videoSettings[.bitrate] = 160 * 1000
```

### 1.5.0
```swift
stream.videoSettings = VideoCodecSettings(
  videoSize: .init(width: 854, height: 480),
  profileLevel: kVTProfileLevel_H264_Baseline_3_1 as String,
  bitRate: 640 * 1000,
  maxKeyFrameIntervalDuration: 2,
  scalingMode: .trim,
  bitRateMode: .average,
  allowFrameReordering: nil,
  isHardwareEncoderEnabled: true
)

stream.videoSettings.bitRate = 640 * 1000
```

## AudioSettings
### 1.4.0
```swift
rtmpStream.audioSettings = [
    .bitrate: 32 * 1000,
]
```

### 1.5.0
```swift
stream.audioSettings = AudioCodecSettings(
  bitRate: 64 * 1000,
  format: .aac
)
```