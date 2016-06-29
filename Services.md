Each of the following services runs in its own docker container.

## Video Encoder Service
Grabs raw video from input and encodes into specified streams, fx. 3 h264 streams in different resolutions for adaptive streaming.

## Audio Encoder Service
Grabs raw audio input and encodes into specified streams.

## Preview Stream Service
Sets up a stream based on a video stream and audio stream for use on the Local Network.

## Remote Stream Manager Service
Manages Remote Stream Service by starting up new containers for each new Remote Stream Service needed. It does so through the Docker API.

Written in Java and uses https://github.com/spotify/docker-client.

Is this really the only default service which simply starts up other services?

## Remote Stream Service (can multiply)
Handles a single Remote Stream fx. to Akamai etc. 

It supports interpreting service in the form that it takes in 2 audio streams where the second stream will mute the first stream when decay reaches a certain level and unmutes when it falls down again.

It also supports multiple ways of muxing, fx. flvmux

### API
#### /levels
Lists adjustable levels

Example
```
[
  {
    "id": "a",
    "name": "Input A",
    "level": 1.0,
  }
]
```
   