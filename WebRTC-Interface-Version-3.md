The interface consists of several JavaScript classes. These classes hide the complexity of the browser's WebRTC APIs and the differences in implementation between the supported browsers. The classes also handle the call set-up and tear-down, with the host page being informed of the call progress by means of callbacks.

The callback properties of each object instance must be either null or a function. When an event occurs, the function will be passed a single object parameter. Information about the event is included as properties of that object. All such properties are detailed below.

# Integrating WebRTC

Implementations of WebRTC are still evolving and each browser has different levels of support for codecs and other WebRTC features. Before deployment, please be sure to try out our WebRTC interface in the environment where you expect to use it.

You can include the JavaScript library by adding the following line to your HTML header: 

```html
<script src="https://webrtc.aculabcloud.net/js/3/AculabCloudCaller.js" type="text/javascript"></script>
```

The version 3 library is backwards compatible with the [version 2](https://www.aculab.com/cloud/other-apis/webrtc-interface/previous-releases/version-2) interface and also includes an implementation of the [version 1](https://www.aculab.com/cloud/other-apis/webrtc-interface/previous-releases/version-1) interface.

The [Application Developer Guide](https://www.aculab.com/cloud/other-apis/webrtc-interface/version-3/application-developer-guide) describes how to write applications that use the WebRTC Interface.

# API Classes
- [AculabCloudClient](https://github.com/aculab-com/aculab-webrtc/wiki/WebRTC-Interface-Version-3#aculabcloudclient)
- AculabCloudCallOptions
- AculabCloudCall
- AculabCloudOutgoingCall
- AculabCloudIncomingCall

## AculabCloudClient

### Constructor

+ AculabCloudClient.constructor(cloudId, webRtcAccessKey, clientId, logLevel)

    Creates an AculabCloudClient object  
    | Parameter       | Description |
    |----------       |------------ |
    | cloudId         | The identifier of the [Aculab Cloud](https://www.aculab.com/cloud/guides/cloud-regions) where services that interact with the user are located (e.g. 1-2-0). |
    | webRtcAccessKey | The [WebRTC access key](https://cloud.aculab.com/home/webrtcsettings) of your Aculab Cloud account. |
    | clientId        | identifies this client object. It is the value that will be placed in the call_from field in the call details of the application's main channel when making calls to inbound services. It is also the value used when services make outbound calls to WebRTC clients. This can only contain alphanumeric and +-._ characters. |
    | logLevel        | A numeric value between 0 and 6 inclusive. 0 disables logging and 6 is the most detailed logging. |

    This throws a string exception if any parameter is invalid.

### Functions:

+ #### isSupported()

    **static boolean AculabCloudClient.isSupported()**

    Returns true if the browser supports the necessary functionality and false if not.

+ #### getCodecList(mediaType)

    **static array AculabCloudClient.getCodecList(mediaType)**

    Returns an array of RTCRtpCodecCapability objects, if the browser supports the necessary functionality and an empty array if not. The list can be reordered to set a preferred codec and passed in an [AculabCloudCallOptions](https://www.aculab.com/cloud/webrtc/browser-interface/version-3/#AculabCloudCallOptions) object when placing or answering calls. (Note: removing items from the list is allowed but may cause inter-operability problems.)

    | Parameter | Description |
    |---        |---          |
    | mediaType | Either "audio" or "video". |

+ #### callClient(clientId, token, options)

    **AculabCloudOutgoingCall AculabCloudClient.callClient(clientId, token, options)**

    This initiates a call to the specified WebRTC Client instance. Call progress is reported by callbacks, these should be set on the object returned by this function.

    | Parameter | Description |
    |---        |---          |
    | clientId  | The client identifier of the WebRTC client that the call will be connected to. |
    | token     | The token is an authenication token. These are generated using an[ Aculab Cloud web service](https://www.aculab.com/cloud/other-apis/web-services/webrtc-clients?target=service_action_tabs&tab-id=webrtc-generate-token). |
    | options   | When specified, an [AculabCloudOptions](https://www.aculab.com/cloud/webrtc/browser-interface/version-3/#AculabCloudCallOptions) object |

    This throws a string exception if:
    - the browser doesn't support calling the cloud
    - there are too many calls already in progress
    - clientId contains disallowed characters
    - token format is invalid

+ #### callService(serviceName)

    **AculabCloudOutgoingCall AculabCloudClient.callService(serviceName)**

    This initiates a call to the specified Aculab Cloud incoming service. Call progress is reported by callbacks, these should be set on the object returned by this function.

    | Parameter   | Description |
    |---          |---          |
    | serviceName | The name of the Aculab Cloud incoming service that the call will be connected to. |

    This throws a string exception if:
    - the browser doesn't support calling the cloud
    - there are too many calls already in progress
    - serviceName contains disallowed characters 

+ #### makeOutgoing(serviceName)

    **AculabCloudOutgoingCall AculabCloudClient.makeOutgoing(serviceName)**

    Deprecated. An alias for callService() for backwards compatibility with version 2 API.

+ #### enableIncoming(token)

    **void AculabCloudClient.enableIncoming(token)**

    This function initiates registration of this client object as the destination for calls to the clientId specified in the constructor. The status of the registration is reported by the onIncomingState callback.

    | Parameter   | Description |
    |---          |---          |
    | token | The token is an authenication token. These are generated using an[ Aculab Cloud web service](https://www.aculab.com/cloud/other-apis/web-services/webrtc-clients?target=service_action_tabs&tab-id=webrtc-generate-token). The token can be updated by calling this function with the new token. |

   This throws a string exception if the token format is invalid.

+ #### disableIncoming()

    **void AculabCloudClient.disableIncoming()**

    This function initiates the removal of this client as the destination for calls to the clientId specified in the constructor. The status of the registration is reported by the onIncomingState callback.

### Properties:

+ #### iceServers

    **AculabCloudClient.iceServers**

    Must be null or an array of RTCIceServer objects. This value can be changed at any time. Outgoing calls will use the value set when the call is made. Incoming calls will use the value set when the call is answered. If the value is null, an Aculab provided set of iceServers is used. Using an empty array will disable the Aculab provided iceServers.

+ #### maxConcurrent

    *AculabCloudClient.maxConcurrent**

    This is the number of concurrent calls this client is allowed to handle. The default is 1. This value must be 1 or greater. The upper limit is browser dependent.

