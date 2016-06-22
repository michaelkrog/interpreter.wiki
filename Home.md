Welcome to the interpreter wiki!


## Gstreamer pipelines

Transmit audio from soundcard to tcpserver
```
gst-launch-1.0 -v  alsasrc device=hw:1  !  wavenc  ! tcpclientsink port=3000 host=192.168.1.207
```

Receieve audio sent to tcpserver
```
gst-launch-1.0 tcpserversrc host=192.168.1.207 port=3000 ! wavparse ! audioconvert ! autoaudiosink 
```

Encode video as h264 in mp4 file
```
gst-launch-1.0 videotestsrc ! x264enc ! h264parse ! mpegtsmux ! filesink location=test.mp4
```

Encode h264 video and aac audio in mp4 file
```
gst-launch-1.0 videotestsrc ! videoscale ! x264enc ! queue ! mux.video_0 audiotestsrc ! audioconvert ! faac ! queue ! mux.audio_0 mp4mux name=mux ! filesink location=myfile.mp4  -e 
```

Stream h264 video and aac audio in mpeg ts
```
gst-launch-1.0 audiotestsrc ! audio/x-raw,rate=44100,channels=2 ! queue ! audioconvert ! faac bitrate=128000 ! audio/mpeg,mpegversion=4, stream-format=raw ! aacparse ! queue ! muxer. videotestsrc ! video/x-raw,format=BGRA,width=1280,height=720,framerate=25/1 ! queue ! videoconvert ! queue ! x264enc ! video/x-h264,alignment=au,stream-format=byte-stream,profile=main ! h264parse ! queue ! mpegtsmux name=muxer ! tsparse ! rtpmp2tpay ! udpsink port=5010 host=0.0.0.0
```

Receive and play h264 video and aac audio stream
```
gst-launch-1.0 udpsrc port=5010 ! queue ! decodebin name=b ! queue ! autovideosink b. ! queue ! autoaudiosink
```

Stream over fdsrc/fdsink
```
gst-launch-1.0 audiotestsrc ! audio/x-raw,rate=44100,channels=2 ! queue ! audioconvert ! faac bitrate=128000 ! audio/mpeg,mpegversion=4, stream-format=raw ! aacparse ! queue ! muxer. videotestsrc ! video/x-raw,format=BGRA,width=1280,height=720,framerate=25/1 ! queue ! videoconvert ! queue ! x264enc ! video/x-h264,alignment=au,stream-format=byte-stream,profile=main ! h264parse ! queue ! mpegtsmux name=muxer ! tsparse ! fdsink | gst-launch-1.0 fdsrc ! queue ! decodebin name=b ! queue ! autovideosink b. ! queue ! autoaudiosink
```