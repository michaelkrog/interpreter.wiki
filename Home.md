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

