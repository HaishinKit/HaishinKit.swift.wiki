 # RTMPStreamDelegate

|1.0.x|1.1.0|
|:-|:-|
|func didPublishInsufficientBW(_ stream: RTMPStream, withConnection: RTMPConnection)|func rtmpStream(_ stream: RTMPStream, didPublishInsufficientBW connection: RTMPConnection)|
|func didPublishSufficientBW(_ stream: RTMPStream, withConnection: RTMPConnection)|func rtmpStream(_ stream: RTMPStream, didPublishSufficientBW connection: RTMPConnection)|
|func didOutputAudio(_ buffer: AVAudioPCMBuffer, presentationTimeStamp: CMTime)|func rtmpStream(_ stream: RTMPStream, didOutput audio: AVAudioBuffer, presentationTimeStamp: CMTime)|
|func didOutputVideo(_ buffer: CMSampleBuffer)|func rtmpStream(_ stream: RTMPStream, didOutput video: CMSampleBuffer)|
|func didStatics(_ stream: RTMPStream, withConneciton: RTMPConnection)|func rtmpStream(_ stream: RTMPStream, didStatics connection: RTMPConnection)|
|func clear()|func rtmpStreamClear()|