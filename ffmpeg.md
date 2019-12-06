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
- URL: [How to Encode Videos for YouTube, Facebook, Vimeo, twitch, and other Video Sharing Sites](https://trac.ffmpeg.org/wiki/Encode/YouTube)
- **URL: [Encoding for streaming sites](https://trac.ffmpeg.org/wiki/EncodingForStreamingSites) ...such as twitch.tv, ustream.tv, YouTube Live, and other **RTMP(E)** streaming providers.**
  - [H.264 Encoding guide](https://trac.ffmpeg.org/wiki/Encode/H.264)
- [Going Live with FFMPEG](https://opensourceforu.com/2016/01/going-live-with-ffmpeg/)
