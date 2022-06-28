- [How to Write WebRTC Apps]()
- [Integrating WebRTC]()
- [Video calls between WebRTC Client instances]()
- [Creating a WebRTC Client Instance]()
- [Enabling Incoming Calls on a WebRTC Client Instance]()
- [Calling a WebRTC Client instance from WebRTC]()
- [Calling an Aculab Cloud Service from WebRTC]()
- [Calling a WebRTC Client Instance from Aculab Cloud]()
- [Accepting an Incoming WebRTC Call]()
- [Call Control Callbacks]()
- [Disconnecting a Call]()
- [Call costs]()
- [Troubleshooting]()

## How to Write WebRTC Apps

This guide shows the basic steps how to write WebRTC applications for Aculab Cloud. Refer to the API guide for detailed documentation on the APIs used.

WebRTC Client instances can call, and be called from, Aculab Cloud services and other WebRTC Client instances. They cannot call PSTN or SIP phones directly, although of course Aculab Cloud services can call those devices.

Each WebRTC Client instance can be configured to handle multiple concurrent calls, and a web page can multiple WebRTC Client instances. The maximum number of concurrent calls is browser dependent. The code shown in this guide handles only one WebRTC Client instance with one call.

## Integrating WebRTC

Implementations of WebRTC are still evolving and each browser has different levels of support for codecs and other WebRTC features. Before deployment, please be sure to try out our WebRTC interface in the environment where you expect to use it.

- Include the JavaScript library by adding the following line to your HTML header:

  ```html
  <script src="https://webrtc.aculabcloud.net/js/3/AculabCloudCaller.js" type="text/javascript"></script>
  ```

- In your HTML page, create a HTMLMediaElement element by adding one of the following:

  ```html
  <video id="player"></video>
  ```

  or

  ```html
  <audio id="player"></audio>
  ```

