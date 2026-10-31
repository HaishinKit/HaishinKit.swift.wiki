> [!IMPORTANT]
> This guide has moved to [Docs.docc](https://github.com/HaishinKit/HaishinKit.swift/blob/main/HaishinKit/Sources/Docs.docc/migration-1.0.x-to-1.1.0.md). Future updates will be made there.
> See the [Migration Guide index](https://github.com/HaishinKit/HaishinKit.swift/blob/main/HaishinKit/Sources/Docs.docc/migration-guide.md) for all available guides.

 # RTMPStreamDelegate

|1.0.x|1.1.0|
|:-|:-|
|func didPublishInsufficientBW(_ stream: RTMPStream, withConnection: RTMPConnection)|func rtmpStream(_ stream: RTMPStream, didPublishInsufficientBW connection: RTMPConnection)|
|func didPublishSufficientBW(_ stream: RTMPStream, withConnection: RTMPConnection)|func rtmpStream(_ stream: RTMPStream, didPublishSufficientBW connection: RTMPConnection)|
|func didOutputAudio(_ buffer: AVAudioPCMBuffer, presentationTimeStamp: CMTime)|func rtmpStream(_ stream: RTMPStream, didOutput audio: AVAudioBuffer, presentationTimeStamp: CMTime)|
|func didOutputVideo(_ buffer: CMSampleBuffer)|func rtmpStream(_ stream: RTMPStream, didOutput video: CMSampleBuffer)|
|func didStatics(_ stream: RTMPStream, withConneciton: RTMPConnection)|func rtmpStream(_ stream: RTMPStream, didStatics connection: RTMPConnection)|
|func clear()|func rtmpStreamClear()|