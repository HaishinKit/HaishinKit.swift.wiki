# Recording
### 1.2.x
```swift
// startRecording
rtmpStream.publish("streamName", .localRecord)

// stopRecording
rtmpStream.publish()
```

### 1.3.0
- You can record without publishing.
```swift
rtmpStream.startRecording()
rtmpStream.stopRecording()
```