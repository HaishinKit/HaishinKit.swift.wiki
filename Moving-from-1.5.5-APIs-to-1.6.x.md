> [!IMPORTANT]
> This guide has moved to [Docs.docc](https://github.com/HaishinKit/HaishinKit.swift/blob/main/HaishinKit/Sources/Docs.docc/migration-1.5.5-to-1.6.0.md). Future updates will be made there.
> See the [Migration Guide index](https://github.com/HaishinKit/HaishinKit.swift/blob/main/HaishinKit/Sources/Docs.docc/migration-guide.md) for all available guides.

I have switched development to Xcode 15. Consequently, the supported iOS and tvOS versions will be 12.0 and later.

## RTMPStream
### 1.5.5
```swift
open class RTMPStream:: AnyObject {
   open func createMetaData() -> ASObject
}
```

### 1.6.0
```swift
open class RTMPStream:: AnyObject {
   open func makeMetaData() -> ASObject
}
```

## VideoCodecSettings
### 1.5.5
```swift
struct VideoCodecSettings: Codable {
    /// Specifies the video size of encoding video.
    public var videoSize: VideoSize
}
```

### 1.6.0
```swift
struct VideoCodecSettings: Codable {
    /// Specifies the video size of encoding video.
    public var videoSize: CGSize
}
```

## IOUIScreenCaptureUnit
### 1.5.5
```swift
public class IOUIScreenCaptureUnit: NSObject, IOScreenCaptureUnit {
    public var frameInterval: Int = IOUIScreenCaptureUnit.defaultFrameInterval
}
```

### 1.6.0
```swift
public class IOUIScreenCaptureUnit: NSObject, IOScreenCaptureUnit {
    public var preferredFramesPerSecond: Int = IOUIScreenCaptureUnit.defaultPreferredFramesPerSecond
}
```