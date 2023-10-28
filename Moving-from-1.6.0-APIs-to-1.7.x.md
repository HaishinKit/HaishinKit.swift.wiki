## NetStream
### 1.6.1
```swift
open class NetStream: NSObject {
    public func appendSampleBuffer(_ sampleBuffer: CMSampleBuffer)
}
```

### 1.7.0
```swift
open class NetStream: NSObject {
   public func append(_ sampleBuffer: CMSampleBuffer)
}
```

## NetStreamDelegate
### 1.6.1
```swift
/// The interface a NetStream uses to inform its delegate.
public protocol NetStreamDelegate: AnyObject {
    /// Tells the receiver to video error occured.
    func stream(_ stream: NetStream, videoErrorOccurred error: AudioCodec.Error)
    /// Tells the receiver to audio error occured.
    func stream(_ stream: NetStream, audioErrorOccurred error: VideoCodec.Error)
}
```

### 1.7.0
```swift
/// The interface a NetStream uses to inform its delegate.
public protocol NetStreamDelegate: AnyObject {
    /// Tells the receiver to video error occured.
    func stream(_ stream: NetStream, videoErrorOccurred error: IOVideoUnitError)
    /// Tells the receiver to audio error occured.
    func stream(_ stream: NetStream, audioErrorOccurred error: IOAudioUnitError)
}
```