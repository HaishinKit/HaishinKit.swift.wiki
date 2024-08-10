# RTMPConnectionDelegate
### 1.9.x
```swift
/// The interface a RTMPConnectionDelegate uses to inform its delegate.
public protocol RTMPConnectionDelegate: AnyObject {
  /// Tells the receiver to publish insufficient bandwidth occured.
  func connection(_ connection: RTMPConnection, publishInsufficientBWOccured stream: RTMPStream)
  /// Tells the receiver to publish sufficient bandwidth occured.
  func connection(_ connection: RTMPConnection, publishSufficientBWOccured stream: RTMPStream)
  /// Tells the receiver to update statistics.
  func connection(_ connection: RTMPConnection, updateStats stream: RTMPStream)
}

var connection: RTMPConnect
connection.delegate = self
```

### 2.0.0

```swift
/// A type with a network bitrate strategy representation.
public protocol NetworkBitRateStrategy {
  /// The mamimum video bitRate.
  var mamimumVideoBitRate: Int { get }
  /// The mamimum audio bitRate.
  var mamimumAudioBitRate: Int { get }

  /// Adjust a bitRate.
  func adjustBitrate(_ event: NetworkMonitorEvent, stream: some IOStream)
}

public enum NetworkMonitorEvent: Sendable {
    case status(report: NetworkMonitorReport)
    case publishInsufficientBWOccured(report: NetworkMonitorReport)
    case publishSufficientBWOccured(report: NetworkMonitorReport)
}

final class MyNetworkBitRateStrategy: NetworkBitRateStrategy {
  func adjustBitrate(_ event: NetworkMonitorEvent, stream: some IOStream) {
  }
}

var stream: (any IOStream)
var strategy = MyNetworkBitRateStrategy(0
async stream.setBitrateStrategy(strategy)
```
