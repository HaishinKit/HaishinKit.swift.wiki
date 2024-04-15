## IOStream#attachAudio

### 1.7.0
```swift
stream.attachAudio(AVCaptureDevice.default(for: .audio), automaticallyConfiguresApplicationAudioSession: true) { error in
    // print(error)
}
```

### 1.8.0
```swift
stream.configuration { session in
    session.automaticallyConfiguresApplicationAudioSession = true
}

stream.attachAudio(AVCaptureDevice.default(for: .audio)) { unit, error in
}
```

## IOStreamDelegate
### 1.7.0
Removed.
```swift
/// The interface an IOStream uses to inform its delegate.
public protocol IOStreamDelegate: AnyObject {
    /// Tells the receiver to an audio packet incoming.
    func stream(_ stream: IOStream, didOutput audio: AVAudioBuffer, when: AVAudioTime)
    /// Tells the receiver to a video incoming.
    func stream(_ stream: IOStream, didOutput video: CMSampleBuffer)
}

setream.delegate = delegate.
```

### 1.8.0
```swift
/// A delegate protocol your app implements to receive capture stream output events.
public protocol IOStreamObserver: AnyObject {
    /// Tells the receiver to an audio packet incoming.
    func stream(_ stream: IOStream, didOutput audio: AVAudioBuffer, when: AVAudioTime)
    /// Tells the receiver to a video incoming.
    func stream(_ stream: IOStream, didOutput video: CMSampleBuffer)
}

class MyStreamObserver: IOStreamObserver {
}

val observer = MyStreamObserver()
stream.addObserver(observer)
```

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