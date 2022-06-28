WebRTC allows you to embed a phone into any web page. A WebRTC capable browser can send audio from a microphone over the internet and play audio it receives in real-time. The Aculab Cloud WebRTC interface provides a way to use this functionality to connect users to an Inbound Service.

The interface consists of a single JavaScript class, AculabCloudCaller. This class hides the complexity of the browser's WebRTC APIs and the differences in implementation between the supported browsers. The class also handles the call set-up and tear-down, with the host page being informed of the call progress by means of callbacks.

# Integrating WebRTC

The WebRTC specification is currently a moving target and, along with the rest of the industry, we do our best to keep in step with it. Before deployment, please be sure to try out our WebRTC interface in the environment where you expect to use it. 

- Include the JavaScript library by adding the following line to your HTML header: 

  ```html
  <script src="https://webrtc.aculabcloud.net/js/1/AculabCloudCaller.js" type="text/javascript"></script>
  ```

- In your HTML page, create a WebRTC element by adding the following:

  ```html
  <audio id="player"></audio>
  ```

- Use our [cut down template](https://cloud.aculab.com/js/webrtc-demo-cutdown.js) as a base for your JavaScript code.

## API - AculabCloudCaller

Object that provides access to the WebRTC interface on Aculab Cloud. A page can have more than one AculabCloudCaller at a time.

### Constructor

+ **AculabCloudCaller.AculabCloudCaller()**

    Creates an AculabCloudCaller object

### Functions:

+ #### isSupported

    **boolean AculabCloudCaller.isSupported()**

    Returns true if the browser supports the necessary functionality and false if not.

+ #### makeCall

    **void AculabCloudCaller.makeCall(cloudid, servicename, callerid)**

    Initiates the call to the specified Aculab Cloud incoming service. Call progress is reported by the callbacks, so these should be set before calling this function.

    | Parameter   | Description |
    |---          |---          |
    | cloudId     | The identifier of the [Aculab Cloud](https://www.aculab.com/cloud/guides/cloud-regions) that is hosting the incoming service (e.g. 1-2-0). |
    | serviceName | The name of the Aculab Cloud incoming service that the call will be connected to. Must be a valid SIP URI 'user' element, see [RFC 3261 - Section 25](http://tools.ietf.org/html/rfc3261#section-25) for details. |
    | callerid    | The value that will be placed in the call_from field in the call details of the application's main channel. Must be a valid SIP URI 'user' element, see [RFC 3261 - Section 25](http://tools.ietf.org/html/rfc3261#section-25) for details. |

    This throws a string exception if:
    - the browser doesn't support calling the cloud
    - there is another call already in progress
    - the cloudid is not of the correct format (i.e. X-Y-Z)
    - either servicename or callerid contain disallowed characters  

+ #### sendDtmf

    **void AculabCloudCaller.sendDtmf(dtmf_str)**

    Sends DTMF characters.

    | Parameter | Description |
    |---        |---          |
    | dtmfStr   | A string containing the DTMF digits to be sent. Valid characters are 0,1,2,3,4,5,6,7,8,9,*,#,A,B,C and D. |

    This throws a string exception if there is an invalid digit in the string. There is no return value.

+ #### disconnect

    **void AculabCloudCaller.disconnect()**

    Disconnects any existing call. This can be called at any time.

+ #### attachMediaStreamToElement

    **void AculabCloudCaller.attachMediaStreamToElement(element, stream)**

    Attaches the media **stream** to the **\<audio> element**. It does not force the element into the playing state.

    | Parameter | Description |
    |---        |---          |
    | element   | The <audio> element |
    | steam     | The media stream at attach |

   *This is a helper function to deal with the different ways browsers currently handle attaching media streams to **\<audio>** elements. You may use your own code to perform this action. However, if you have used this function then **detachMediaStreamFromElement()** must be called when the call disconnects to ensure all resources can be released.*

+ #### disableIncoming

    **void AculabCloudClient.disableIncoming()**

    This function initiates the removal of this client as the destination for call to the specified user. The status of the registration is reported by the onIncomingState callback.

### Properties:

+ #### iceServers

    **AculabCloudClient.iceServers**

    Must be null or an array of RTCIceServer objects. This value can be changed at any time. Outgoing calls will use the value set when the call is made. Incoming calls will use the value set when the call is answered. If the value is null, an Aculab provided set of iceServers is used. Using an empty array will disable the Aculab provided iceServers.

+ #### maxConcurrent

    *AculabCloudClient.maxConcurrent**

    This is the number of concurrent calls this client is allowed to handle. The default is 1. This value must be 1 or greater. The upper limit is browser dependent.

### Callback Properties:

+ #### onIncomingState

    **AculabCloudClient.onIncomingState**

    Called when user registration state changes.

    The object passed to the callback has the following properties:

    | Parameter   | Description |
    |---          |---          |
    | ready       | A boolean indicating whether this client is waiting for incoming calls. |
    | casue        | The reason for the registration state change. |
    | retry       | A boolean indicating whether the client will automatically retry the registration. |

    The property **cause** will be one of the following strings:

    | Cause          | Description |
    |---             |---          |
    | 'DISCONNECTED' | The connection to the cloud has been lost. |
    | 'INVALIDTOKEN' | The token specified is not valid (for example, it has expired). |
    | 'FAILED'       | The registration was unsuccessful for some other reason. |
    | 'NORMAL'       | The state change was in response to API calls |

+ #### onIncoming

    **AculabCloudClient.onIncoming**

    Called when an incoming call occurs. If this is null or throws an exception, the incoming call is rejected.

    The object passed to the callback has the following properties:

    | Property        | Description |
    |---              |---          |
    | call            | An [AculabCloudIncomingCall](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-2#aculabcloudincomingcall) object. |
    | from            | The CallerID passed by the remote party. |

    The progress of the incoming call is reported by callbacks. These should be set on the passed call object before returning from the callback function.

## AculabCloudCall

The base class for call objects. Instances derived from this object are returned by **makeOutgoing()** or passed in calls to the **onIncoming** callback.

### Functions:

+ #### mute

    **void AculabCloudCall.mute(mic, output)**

    Mutes audio for the call.

    | Parameter   | Description       |
    |---          |---                |
    | mic         | A boolean. If true, then the microphone (sent audio) is muted. If false, then the microphone is unmuted. |
    | output      | A boolean. If true, then the received audio is muted. If false, then the received audio is unmuted. |



### Callback Properties:

+ #### onDisconnect

    **AculabCloudCall.onDisconnect**

    The call has disconnected.

    The object passed to the callback has the following properties:

    | Property | Description       |
    |---       |---                |
    | call     | The call object that is reporting the event. |
    | cause    | The reason the call disconnected. |

    The property cause will be one of the following strings:

    | Cause          | Description       |
    |---             |---                |
    | 'MIC_ERROR'    | No microphone is available, usually because the user refused access or there is no microphone. |
    | 'BUSY'         | The service called hangup() with the busy cause or the service could not be started (due to limited UAS capacity, for example). |
    | 'UNOBTAINABLE' | The specified incoming service name does not exist. |
    | 'MOVED'        | The service attempted to redirect the call. |
    | 'REJECTED'     | The call was rejected either by the incoming service or an intermediary. |
    | 'NOANSWER'     | The call did not connect. |
    | 'FAILED'       | The call was unsuccessful for some other reason. |
    | 'ERROR'        | An internal error occurred. |
    | 'NORMAL'       | The call has disconnected in the normal way after having connected. |

+ #### onMedia

    **AculabCloudCall.onMedia**

    Called when remote media is available to be played to the user.

    The object passed to the callback has the following properties:

    | Property | Description       |
    |---       |---                |
    | call     | The call object that is reporting the event. |
    | stream   | A MediaStream object suitable connecting to a **<video>** or **<audio>** HTMLMediaElement as the **srcObject**. |

+ #### onConnecting

    **AculabCloudCall.onConnecting**

    Called once the local microphone input has been obtained and the connection to the Aculab Cloud has been established. The browser will now start to prepare the sockets needed to transport the call media.

    The object passed to the callback has the following properties:

    | Property | Description       |
    |---       |---                |
    | call     | The call object that is reporting the event. |

+ #### onConnected

    **AculabCloudCall.onConnected**

    Called when the call has been answered.

    The object passed to the callback has the following properties:

    | Property | Description       |
    |---       |---                |
    | call     | The call object that is reporting the event. |

## AculabCloudOutgoingCall

The class extends **AculabCloudCall**. This class represents outgoing calls and is returned by AculabCloudClient.**makeOutgoing()**.

### Callback Properties:

+ #### onRinging

    **AculabCloudOutgoingCall.onRinging**

    Called when incoming service has signalled that the call is ringing.

    The object passed to the callback has the following properties:

    | Property | Description       |
    |---       |---                |
    | call     | The call object that is reporting the event. |

## AculabCloudIncomingCall

The class extends **AculabCloudCall**. This class represents incoming calls and is passed in calls to the AculabCloudClient.**onIncoming()** callback.

### Functions:

+ #### ringing

    **void AculabCloudIncomingCall.ringing()**

    Notify the calling service that the user is being alerted to the incoming call.

+ #### answer

    **void AculabCloudIncomingCall.answer(options)**

    Answer the incoming call.

+ #### reject

    **void AculabCloudIncomingCall.reject(cause)**

    Reject the incoming call.

    | Parameter | Description       |
    |---        |---                |
    | cause     | The cause to give for rejecting the call. The value should be a SIP response code between 400 and 699 inclusive. If no cause is given or the specified cause is not a number, the cause 486 (Busy Here) will be used. |

    This throws a string exception if the cause is not in the valid range.
