## Recording
### 1.7.1
```swift
// Start recording.
stream.isRecording
stream.startRecording(self, settings: settings)

// Stop recording.
stream.stopRecording()
```

### 1.8.0
```swift
// Start recordings
recorder = IOStreamRecorder()
recorder.delegate = self
recorder.settings = [
]

// Subscribes stream sample data.
stream.addObserver(recorder)
recorder.startRunning()
recorder.isRunning.value

// Stop recording.
recorder.stopRunning()
// stream.removeObserver(recorder) 
```