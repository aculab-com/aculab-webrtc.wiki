- [How to Write WebRTC Apps](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#how-to-write-webrtc-apps)
- [Integrating WebRTC](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#integrating-webrtc)
- [Video calls between WebRTC Client instances](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#video-calls-between-webrtc-client-instances)
- [Creating a WebRTC Client Instance](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#creating-a-webrtc-client-instance)
- [Enabling Incoming Calls on a WebRTC Client Instance](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#enabling-incoming-calls-on-a-webrtc-client-instance)
- [Calling a WebRTC Client instance from WebRTC](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#calling-a-webrtc-client-instance-from-webrtc)
- [Calling an Aculab Cloud Service from WebRTC](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#calling-an-aculab-cloud-service-from-webrtc)
- [Calling a WebRTC Client Instance from Aculab Cloud](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#calling-a-webrtc-client-instance-from-aculab-cloud)
- [Accepting an Incoming WebRTC Call](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#accepting-an-incoming-webrtc-call)
- [Using a Specific MediaStream With a Call](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#using-a-specific-mediastream-with-a-call)
- [Adding a New MediaStream To an Existing Call](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#adding-a-new-mediastream-to-an-existing-call)
- [Removing a MediaStream From an Existing Call](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#removing-a-mediastream-from-an-exsting-call)
- [Call Control Callbacks](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#call-control-callbacks)
- [Disconnecting a Call](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#disconnecting-a-call)
- [Call costs](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#call-costs)
- [Troubleshooting](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#call-costs)

### How to Write WebRTC Apps

This guide shows the basic steps how to write WebRTC applications for Aculab Cloud. Refer to the API guide for detailed documentation on the APIs used.

The code in this guide is based on the [example code](https://github.com/aculab-com/aculab-webrtc/example/webrtc-v4-webapp-demo).

WebRTC Client instances can call, and be called from, Aculab Cloud services and other WebRTC Client instances. They cannot call PSTN or SIP phones directly, although of course Aculab Cloud services can call those devices.

Each WebRTC Client instance can be configured to handle multiple concurrent calls, and a web page can call multiple WebRTC Client instances. The maximum number of concurrent calls is browser dependent. The code shown in this guide handles only one WebRTC Client instance with one call.

### Integrating WebRTC

Implementations of WebRTC are still evolving and each browser has different levels of support for codecs and other WebRTC features. Before deployment, please be sure to try out our WebRTC interface in the environment where you expect to use it.

- Include the JavaScript library by adding the following line to your HTML header:

  ```html
  <script src="https://webrtc.aculabcloud.net/js/4/AculabCloudCaller.js" type="text/javascript"></script>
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

Note that calls will fail if the constraints require a local video stream but you don't have a webcam, or refuses access to it. To receive video but not send it, you can use:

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
| WebRTC Access Key | Your WebRTC Access Key which can be found in the [Aculab Cloud Console](https://cloud.aculab.com/home/webrtcsettings). |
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
acc.onIncoming = new_call;
acc.onIncomingState = incoming_state;
```

See [Accepting an Incoming WebRTC Call](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#accepting-an-incoming-webrtc-call) for information on the new_call and incoming_state functions.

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

An AculabCloudCallOptions object can be passed to configure the media settings. For example, this can be used to make video calls by requesting access to your webcam.

```javascript
var options = { constraints: { audio: true, video: true } };
call = acc.callClient("other_client_id", data.token, options);
call.onDisconnect = call_disconnected;
call.onRinging = ringing;
call.onMedia = gotmedia;
call.onMediaRemove = removed_media;
call.onLocalMedia = got_local_media;
call.onLocalMediaRemove = removed_local_media;
call.onConnected = connected;
```

See [Call Control Callbacks](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#call-control-callbacks) for information on these callbacks.

Such calls are charged for. See [Call costs](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#call-costs) for information on finding these costs.

### Calling an Aculab Cloud Service from WebRTC

WebRTC Client instances can call Aculab Cloud inbound services. This is achieved by calling AculabCloudClient.callService() then setting up the AculabCloudOutgoingCall callbacks to handle the call control events.

```javascript
call = acc.callService(encodeURIComponent("incoming_service_name"));
call.onDisconnect = call_disconnected;
call.onRinging = ringing;
call.onMedia = got_media;
call.onMediaRemove = removed_media;
call.onLocalMedia = got_local_media;
call.onLocalMediaRemove = removed_local_media;
call.onConnected = connected;
```

See [Call Control Callbacks](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#call-control-callbacks) for information on these callbacks.

### Calling a WebRTC Client Instance from Aculab Cloud

UAS and REST applications can call a WebRTC Client instance by setting the call destination to webrtc:\<clientId>.

The [Caller ID](https://www.aculab.com/cloud/guides/outbound-calls/caller-ids#sip) specified is passed to the onIncoming callback.

**Calling a WebRTC Client Instance from the REST API Version 2.0**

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

**Calling a WebRTC Client Instance from the UAS API**

A Python example of using the UASCallChannel object to call a WebRTC Client instance.

```python
if channel.start_call('webrtc:{0}'.format(clientId), call_from='441234567890') is True:
    # we have started an outbound call
    pass
```

### Accepting an Incoming WebRTC Call

**onIncomingState**

onIncomingState is used to inform you whether incoming WebRTC calls are enabled or disabled.

```javascript
function incoming_state(obj) {
    if (obj.ready) {
        // We can receive incoming calls
    } else {
        // We cannot receive incoming calls
        // Report obj.cause to the user
    }
}
```


**onIncoming**

If WebRTC Client has been configured to accept incoming calls, then the onIncoming callback is used to accept any incoming call.

The onIncoming callback should set up the AculabCloudIncomingCall callbacks, notify you of the call, and send the ringing notification to the remote end.

```javascript
// new_call has been assigned to the onIncoming callback above
function new_call(obj) {
    call = obj.call;
    callerId = obj.from;
    inbound = true;

    // Set up callbacks
    call.onDisconnect = call_disconnected;
    call.onMedia = got_media;
    call.onMediaRemove = removed_media;
    call.onLocalMedia = got_local_media;
    call.onLocalMediaRemove = removed_local_media;
    call.onConnected = connected;

    // Play a ringing to notify user of the call
    // get the HTMLMediaElement element
    var player = document.getElementById('player');
    if (player.canPlayType('audio/wav')) {
        player.loop = 'loop';
        player.src = 'audio/ringing.wav';
        player.type = 'audio/wav';
        player.load();
        var p = player.play();
        if (p !== undefined) {
            p.catch(error => {
                // Handle error
            });
        }
    } else {
        // Browser can't play audio/wav
    }

    // Send ringing notification to the caller
    call.ringing();
}
```

See [Call Control Callbacks](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-4-Application-Developer-Guide#call-control-callbacks) for information on these callbacks.


**Answering the call**

When you accept the incoming call the call's answer() function needs to be called. For calls from WebRTC Client instances, an AculabCloudCallOptions object can be passed to configure the media that is sent.

### Using a Specific MediaStream With a Call

It can sometimes be useful to pass a specific MediaStream into a call, for example if you wished to share your screen, or play a pre-recorded message.

In this case, a list of MediaStreams can be passed into via the AculabCloudCallOptions.localStreams array into the call's callClient(), callService() or answer() functions.

**Making a call with a user specified MediaStream**

```javascript
/* getMediaStream() is a user defined function to get a MediaStream
 * object */
var myMediaStream = getMediaStream();
var options = {
    localStreams = [myMediaStream];
};
call = acc.callClient("other_client_id", token, options);
```

**Answering a call with a user specified MediaStream**

```javascript
/* getMediaStream() is a user defined function to get a MediaStream
 * object */
var myMediaStream = getMediaStream();
var options = {
    localStreams = [myMediaStream];
};
call.answer(options);
```

The MediaStreams specified in the AculabCloudCallObject will be cloned and the clone will be passed back to you in the onLocalMedia() callback.

### Adding a New MediaStream To an Existing Call

If you wanted to add another MediaStream to an existing call, you would call call.addStream(mediaStream).  For example, if you wanted to share your screen:

```javascript
async function captureScreen() {
    const displayMediaOptions = {
        video: {
            displaySurface: "window",
        },
        audio: false,
    };
    const screenCapture = await navigator.mediaDevices.getDisplayMedia(displayMediaOptions);
    return screenCapture;
}

async function addVideo() {
    // A function to be called by a user event, such as pushing a
    // button on the web page.

    var newStream = await captureScreen();
    call.addStream(newStream);
}

function gotlocalmedia(slot, obj) {
    // If this is the second stream
    local_screenshare_mediastream = obj.stream;
}

```

After call.addStream() has been called, you will receive an onLocalMedia callback, and the other end of the call will recieve an onMedia callback.

### Removing a MediaStream From an Existing Call

If you wish to remove a stream from a call, for example, you would want to remove your screen share, then call call.removeStream(stream).

```javascript
function remove_stream() {
    // A function to be called by a user event, such as pushing a
    // button on the web page.

    var stream = local_screenshare_mediastream;
    call.removeStream(stream);
}

### Call Control Callbacks

The various call control callbacks have been set up in the code snippets above. Example code showing how these callbacks are implemented is shown in this section.

**onDisconnect**

This callback is called when the call has been disconnected. The player element should be reset, and any resources cleaned up.

```javascript
function call_disconnected(obj) {
    // Notify the user that the call has disconnected.

    // Stop anything that is playing
    // Get the HTMLMediaElement elements
    var player = document.getElementById('player');
    var local_video = document.getElementById('local-video');
    ver screenshare_player = document.getElementById('remote-screenshare');

    for (player of [player, local_video, screenshare_player]) {
        stop_player(player);
    }
    playing_ringing = false;
    got_remote_stream = false;

    // reset state
    call = null;
    inbound = false;
    isconnected = false;
}

// Function to stop the HTMLMediaElement element playing.
// This is used by the call_disconnected and got_media callbacks.
function stop_player(player) {
        // Reset the player state
        player.pause();
        player.loop = '';
        player.src = '';
        player.srcObject = null;
        player.type = '';
        player.load();
    }
}
```

**onRinging**

If you have not got an media stream from the remote end, then you can generate a ringtone locally.

```javascript
function ringing(obj) {
    // get the HTMLMediaElement element
    var player = document.getElementById('player');
    if (!playing_ringing) {
        if (player.canPlayType('audio/wav')) {
            // Play a ringback tone if we have not got an audio stream
            // from the remote end
            // got_remote_stream is initialised in got_media()
            if (!got_remote_stream) {
                player.loop = 'loop';
                player.src = 'audio/ringback.wav';
                player.type = 'audio/wav';
                player.load();
                var p = player.play();
                if (p !== undefined) {
                    p.catch(error => {
                        // Handle error
                    });
                }
            }
        } else {
            // Browser can't play audio/wav
        }
        playing_ringing = true;
    }
}
```

**onMedia**

The onMedia callback is used to give you a remote media stream which you can connect to your HTMLMediaElement elements. This callback can be called at any time during the call as the other end of the call can add more MediaStreams to the call.

```javascript
function got_media(obj) {
    // This example handles only one media stream per call
    // Stop anything that is playing
    var player = null;
    if (got_remote_stream) {
        remote_screenshare_mediastream = obj.strream;
        player = document.getElementById('remote-screenshare');
    } else {
        player = document.getElementById('player');
        remote_call_mediastream = obj.strream;
        got_remote_stream = true;
    }
    stop_player(player);

    player.srcObject = obj.stream;
    player.load();
    var p = player.play();
    if (p !== undefined) {
        p.catch(error => {
            // Handle error
        });
    }
}
```

**onMediaRemove**

The onMediaRemove callback is used to notify you that a remote media stream has been removed from a call. It will be called if the other end of the call has removed the stream.  This callback is not called if the call is disconnected.

```javascript
function got_media_removed(obj) {
    if (obj.stream.id === remote_screenshare_mediastream.id) {
        var player = document.getElementById('remote-screenshare');
        stop_player(player);
        remote_screenshare_mediastream = null;
    } else {
        var player = document.getElementById('player');
        stop_player(player);
        remote_screenshare_mediastream = null;
    }
}
```

**onLocalMedia**

The onLocalMedia callback is used to give you the cloned MediaStream that has been passed into a call via callService(), callClient() or answer(), or has been added to the call with addStream();

```javascript
function got_local_media(obj) {
    // handle the MediaStream in obj.stream
    // in a similar way to got_media()
}
```

**onLocalMediaRemove**

The onLocalMediaRemove callback is used notify that a removeStream() has been called to remove a MediaStream from a call. The cloned stream is passed in as obj.stream.

```javascript
function removed_local_media(obj) {
    // handle the MediaStream in obj.stream
    // in a similar way to got_media_removed()
}
```

**onConnecting**

onConnecting is a deprecated callback called when the browser has the local media stream and is preparing the sockets needed to transport the call media. There is nothing that specifically needs doing in this callback, but it can be used to connect the local media stream to show the camera view.  The onLocalMedia callback should be used in new code.  If a callback function is assigned onLocalMedia, then this callback will not be called.

```javascript
function connecting(obj) {
    // Update a web page element to notify the user that the
    // call is connecting
}
```

**onConnected**

When the call has been answered the onConnected callback will be called. You can use this callback to notify you about call progress.

```javascript
function connected(obj) {
    // Update a web page element to notify the user that the
    // call is connected
    is_connected = true;
}
```

### Disconnecting a Call

Disconnecting a connected call is as simple as calling disconnect() on the call object. Inbound calls that have not connected should be rejected with a valid SIP cause, for example 486 busy here, instead.

```javascript
function stop_call() {
    if (call) {
        // If inbound call has not been accepted, then reject the call
        if (inbound && !is_connected) {
            call.reject(486);
        } else {
            call.disconnect();
        }
    }
}
```

### Call costs

Calls from one WebRTC Client instance to another will incur costs. These can be found in [CDR reports](https://www.aculab.com/cloud/other-apis/web-services/generating-reports) or by calling the [application status](https://www.aculab.com/cloud/other-apis/web-services/starting-outbound-services?target=service_action_tabs&tab-id=application-status#application_status) web service. Each WebRTC call will be identified using an application instance id based on your WebRTC access key and the call Id of the call. The call Id can be obtained by calling **callId()** on the **AculabCloudCall** object. This data is then combined as "webrtc-\<webrtc access key>.\<call Id>".

In a CDR report the "Call ID" for each call is the application instance id with the call Id appended in the form "webrtc-\<webrtc access key>.\<call Id>.\<call Id>".

For example, with a WebRTC access key of "1234567890abcde1234567890" and a call Id of "abc123abc" then the application instance id would be "webrtc-1234567890abcde1234567890.abc123abc" and the Call ID would be "webrtc-1234567890abcde1234567890.abc123abc.abc123abc". 

### Troubleshooting

A number of common issues can cause problems with media in a WebRTC call.

HTML5 autoplay blockers will prevent the HTMLMediaElement element from automatically playing the media from the remote end. Ensure that any blockers are disabled for your WebRTC page.

If the same username is registered from more than one browser instance then the most recently registered instance will receive incoming WebRTC calls. As WebRTC Client instances are automatically re-registered at various intervals, the most recently registered instance may change without warning. Therefore, in general it's best to register a given username with only one browser instance at a time.
