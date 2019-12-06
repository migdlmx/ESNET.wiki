# FFMPEG
## Quick commands
- Capture WebCam into MP4 file
```
$ v4l2-ctl --list-devices
Integrated_Webcam_HD: Integrate (usb-0000:00:14.0-5):
	/dev/video0
	/dev/video1

$ ffmpeg -f v4l2 -framerate 25 -video_size 640x480 -i /dev/video0 output.mp4
```


## How-To Guides
- [Streaming Guide](https://trac.ffmpeg.org/wiki/StreamingGuide)
  - [Creating Multiple Outputs](https://trac.ffmpeg.org/wiki/Creating%20multiple%20outputs)
- [Stream camera video and audio with FFmpeg](http://4youngpadawans.com/stream-camera-video-and-audio-with-ffmpeg/)
- [How to Broadcast Live Stream using FFMPEG](https://www.dacast.com/blog/how-to-broadcast-live-stream-using-ffmpeg/) - repository pull and compilation also documented.
  - [Reliable China Video Hosting](https://www.dacast.com/video-hosting-china/)
  - [LinkedIn group](https://www.linkedin.com/groups/6629370)
- [How to Encode Videos for YouTube, Facebook, Vimeo, twitch, and other Video Sharing Sites](https://trac.ffmpeg.org/wiki/Encode/YouTube)
- [Streaming Your Desktop With Audio And Webcam Overlay In A Browser Using ffmpeg, crtmpserver And Flowplayer](https://www.howtoforge.com/streaming-your-desktop-with-audio-and-webcam-overlay-in-a-browser-using-ffmpeg-crtmpserver-and-flowplayer)
- **[How to stream video from webcam to network with ffmpeg?](https://unix.stackexchange.com/questions/58687/how-to-stream-video-from-webcam-to-network-with-ffmpeg)**
- **[Encoding for streaming sites](https://trac.ffmpeg.org/wiki/EncodingForStreamingSites) ...such as twitch.tv, ustream.tv, YouTube Live, and other **RTMP(E)** streaming providers.**
  - [H.264 Encoding guide](https://trac.ffmpeg.org/wiki/Encode/H.264)
- [Webcam streaming with ffmpeg](https://imil.net/blog/2018/05/12/MacBook-webcam-streaming-with-ffmpeg/)
- [Going Live with FFMPEG](https://opensourceforu.com/2016/01/going-live-with-ffmpeg/)
- [FFMPEG to Youtube Live](https://stackoverflow.com/questions/43586435/ffmpeg-to-youtube-live)
- [MJPEG stream from Webcam using FFServer and FFMpeg](https://gist.github.com/peterhellberg/ebfc72147c2009ee720aafe57ce9c141)
- [Stream video to YouTube via ffmpeg **(stream_to_youtube.sh)**](https://gist.github.com/olasd/9841772)
- [Streaming Your Desktop With Audio And Webcam Overlay In A Browser Using ffmpeg, crtmpserver And Flowplayer](https://www.howtoforge.com/streaming-your-desktop-with-audio-and-webcam-overlay-in-a-browser-using-ffmpeg-crtmpserver-and-flowplayer)