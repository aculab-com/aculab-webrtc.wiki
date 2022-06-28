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

### How to Write WebRTC Apps

This guide shows the basic steps how to write WebRTC applications for Aculab Cloud. Refer to the API guide for detailed documentation on the APIs used.

WebRTC Client instances can call, and be called from, Aculab Cloud services and other WebRTC Client instances. They cannot call PSTN or SIP phones directly, although of course Aculab Cloud services can call those devices.

Each WebRTC Client instance can be configured to handle multiple concurrent calls, and a web page can multiple WebRTC Client instances. The maximum number of concurrent calls is browser dependent. The code shown in this guide handles only one WebRTC Client instance with one call.

### Integrating WebRTC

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

### Video calls between WebRTC Client instances

The default behaviour of the interface is to set up audio only calls. When the call is between two WebRTC Client instances, you can enable video in both or just one direction.

To make a call with video to a WebRTC Client instance you need to pass a suitably configured AculabCloudCallOptions object to AculabCloudClient.callClient(). The **constraints** property of the options object is passed to the browser's getUserMedia() function.  
For example:

```javascript
var options = {
    constraints: {
        audio: true,
        video: true
    }
};
call = acc.callClient("other_client_id", token, options);
```

For incoming calls from WebRTC Client instances, you can determine the caller's media settings for the call from the object passed to the onIncoming callback. For a call with video in both directions, the **offeringVideo** and **canReceiveVideo** properties of that object will be true. To answer the call with video, you need to pass a suitably configured AculabCloudCallOptions object to AculabCloudIncomingCall.answer().  
For example:

```javascript
var options = {
    constraints: {
        audio: true,
        video: true
    }
};
call.answer(options);
```

Note that calls will fail if the constraints require a local video stream but the user doesn't have a webcam, or refuses access to it. To receive video but not send it, you can use:

```javascript
var options = {
    constraints: {
        audio: true,
        video: false
    },
    receiveVideo: true
};
```

### Creating a WebRTC Client Instance

To create a WebRTC Client instance, you will need the following information:

| Information       | Description |
|---                |---          |
| Cloud ID          | The Cloud ID for your Aculab Cloud account, for example 1-2-0. |
| WebRTC Access Key | Your WebRTC Access Key which can be found in the [Aculab Cloud portal](https://cloud.aculab.com/home/webrtcsettings). |
| Client Id         | A text identifier which Aculab Cloud uses to identify a specific WebRTC Client instance. |

All WebRTC Client instances use the AculabCloudClient class. Create a new instance of the class with:

```javascript
var cloudId = "1-2-0";
var webRtcAccessKey = "3krt4sfjo...";
var clientId = "myClient-4369";
var logLevel = 2;
acc = new AculabCloudClient(cloudId, webRtcAccessKey, clientId, logLevel);
```

where logLevel is between 0 and 6 inclusive. 0 disables logging.

### Enabling Incoming Calls on a WebRTC Client Instance

If you will be accepting incoming WebRTC calls, then you need to set up the onIncoming and onIncomingState callbacks.

```javascript
acc.onIncoming = newCall;
acc.onIncomingState = incomingState;
```

See [Accepting an Incoming WebRTC Call](https://www.aculab.com/cloud/webrtc/browser-interface/version-3/application-developer-guide/#accepting_incoming_call) for information on the newCall and incomingState functions.

A WebRTC Client instance needs a token to be able to receive incoming WebRTC calls. This token is retrieved from the [webrtc_generate_token](https://www.aculab.com/cloud/other-apis/web-services/webrtc-clients?target=service_action_tabs&tab-id=webrtc-generate-token) Web Services API. It should be generated by server side code, so the client does not know your web services API access key. An example as follows:

```javascript
fetch('/get_webrtc_token_for_client', {
    method: 'POST',
    body: clientId
  })
  .then(response => response.json())
  .then(data => acc.enableIncoming(data.token));
```

The onIncomingState callback is used to notify you if incoming WebRTC calls are enabled or disabled.

### Calling a WebRTC Client instance from WebRTC

WebRTC Client instances can call other WebRTC Client instances. This is achieved by calling AculabCloudClient.callClient() then setting up the AculabCloudOutgoingCall callbacks to handle the call control events.

A WebRTC Client instance needs a token to be able to call another WebRTC Client instance. This token is retrieved from the [webrtc_generate_token](https://www.aculab.com/cloud/other-apis/web-services/webrtc-clients?target=service_action_tabs&tab-id=webrtc-generate-token) Web Services API. It should be generated by server side code, so the client does not know your web services API access key.

An AculabCloudCallOptions object can be passed to configure the media settings. For example, this can be used to make video calls by requesting access to the user's webcam.

```javascript
var options = { constraints: { audio: true, video: true } };
call = acc.callClient("other_client_id", data.token, options);
call.onDisconnect = callDisconnected;
call.onRinging = callRinging;
call.onMedia = gotMedia;
call.onConnecting = connecting;
call.onConnected = connected;
```

See [Call Control Callbacks](https://www.aculab.com/cloud/webrtc/browser-interface/version-3/application-developer-guide/#call_control_callbacks) for information on these callbacks.

Such calls are charged for. See [Call costs](https://www.aculab.com/cloud/webrtc/browser-interface/version-3/application-developer-guide/#call_costs) for information on finding these costs.

### Calling an Aculab Cloud Service from WebRTC

WebRTC Client instances can call Aculab Cloud inbound services. This is achieved by calling AculabCloudClient.callService() then setting up the AculabCloudOutgoingCall callbacks to handle the call control events.

```javascript
call = acc.callService(encodeURIComponent("incoming_service_name"));
call.onDisconnect = callDisconnected;
call.onRinging = callRinging;
call.onMedia = gotMedia;
call.onConnecting = connecting;
call.onConnected = connected;
```

See [Call Control Callbacks](https://www.aculab.com/cloud/webrtc/browser-interface/version-3/application-developer-guide/#call_control_callbacks) for information on these callbacks.

### Calling a WebRTC Client Instance from Aculab Cloud

UAS and REST applications can call a WebRTC Client instance by setting the call destination to webrtc:<clientId>.

The [Caller ID](https://www.aculab.com/cloud/guides/outbound-calls/caller-ids#sip) specified is passed to the onIncoming callback.
Calling a WebRTC Client Instance from the REST API Version 2.0

An example of using the Connect action to call a WebRTC Client instance, written in Python.

```python
my_connect = Connect()
my_connect.set_next_page("/call_finished")
my_connect.append_destination("webrtc:{0}".format(clientId))
my_connect.set_call_from('441234567890')
my_connect.set_hold_media(Play(file_to_play='holdmusic.wav'))
my_connect.set_secondary_call(SecondaryCall(first_page=WebPage(url='secondary_first'),
                                            final_page=WebPage(url='secondary_final'),
                                            error_page=WebPage(url='error_page')))
```

Calling a WebRTC Client Instance from the UAS API

A Python example of using the UASCallChannel object to call a WebRTC Client instance.

```python
if channel.start_call('webrtc:{0}'.format(clientId), call_from='441234567890') is True:
    # we have started an outbound call
    pass
```

