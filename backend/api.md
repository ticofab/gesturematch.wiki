# GestureMatch backend

The GestureMatch backend is the entity that matches clients and lets them exchange data.

The main API is a WebSocket API. For more information about WebSockets, I have [some slides](http://www.slideshare.net/FabioTiriticco/websocket-wiith-scala-and-play-framework) on  SlideShare. They provide a general introduction about the technology. 

To open a WebSocket connection, the client needs to query the following endpoint: `/v1/openWS`.
The query to this endpoint takes one parameter, `deviceId`. Its value is the unique identifier of a device. To sum up:

Parameter | Value
------------ | ----- 
`deviceId` | A UTF-8 string identifying this device.

```
Example:

ws://yourserver/v1/open&deviceId=MY-UNIQUE-ID

```
As per the WebSocket protocol, the response will be an HTTP status 101 (Update) and from here on the WebSocket channel will be open.

Once the connection has been sucessfully established, the data exchange between client and server can begin.

## Communication over the WebSocket channel

The client gets an open channel on which it can send bytes of data. The GestureMatch backend only accepts UTF-8 string representing valid JSON format. If a message can't be successfully parsed, it will be rejected.

A WebSocket channel allows bi-directional communication. The client can send data to the server at any time, and vice-versa. The valid messages exchanged between the two parties are divided in two groups:

* Client to Server data (called **inputs**)
* Server to Client data (called **messages**)

Some of the possible inputs from the client trigger a response, some don't (see details below). On the other hand, a message pushed from the Server to the Client never requires a response.


## 1. Client to Server inputs

A client can send a server four types of Inputs, and each input will generate a response from the server. These four inputs are:

* **Disconnect**: the client will close the WebSocket connection.
* **Match**: the client is initiating a connection with another client. This input carries information about the gestures that the device has recorded. If a match is successfully established, two or more devices are linked in a **group**.
* **Deliver payload**: the client can deliver payload to one or more of the other clients in the same group.
* **Match in Group**: when a group has already been established, the user can let the devices communicate using gestures. So, for instance swipe information across screens. Technically, this still requires a match procedure. The difference is that the matching is a lot easier and done with a lot more confidence. This input only makes sense if some information is immediately sent after a positive response.
* **Leave group**: if the client is part of a group, it will leave the group.

The JSON is built using a few fields. They are all JSON Strings, except when expressely noted.

### 1.1 Disconnect input

A client sends this message when he wants to close the WebSocket connection.

#### Client sends:

Field label | Mandatory | Value(s) | Description
------------ | ----------- | ------------ | --------------
`type` | YES | `disconnect` | The server will acknowledge the request and close the connection.
`reason` | NO | Any string. | Provides an optional reason to why this client is disconnecting. If the disconnecting client is part of a group, this reason will be delivered to any other member of the group.

Example: 

```
{
    "type": "disconnect"
}
```

#### Server responds:

Field label | Always present | Value(s) | Description
------------ | ------------ | ------------ | ------------
`kind` | YES | `response` | Specifies that the server is responding to a client action.
`type` | YES | `disconnect` | Specifies that the server is responding to a disconnect action.
`outcome` | YES | `ok` or `fail` | Whether the operation was successful or not.
`reason` | NO | A string. | If present, gives more information about the operation outcome

Example:

```
{
    "kind": "response",
    "type": "disconnect",
    "outcome": "ok"
}
```

### 1.2 Match input

A client is initiating a request to match itself with one or more other devices. The server will respond with information about whether the match attempt was successful or not. 

If a group is successfully formed, the server might also be able to understand the respective positions of the devices that are part of the group. If this information is available, it will be sent along with the response (see below).

#### Client sends:

Field label | Mandatory | Value(s) | Description
------------ | ------------ | ------------ | ------------
`type` | YES | `match` | Specifies that this input is a Match request
`criteria` | YES | `swipe` | Devices using this criteria are partecipating in a collective swiping across them. See more [here](). TODO: link to page.
 |  | `pinch` | Two devices are being "pinched" together. See more [here](). TODO: link.
`apiKey` | YES | The Api KEY. | It needs to be a valid API Key or the request won't be processed.
`appId` | YES | The ID of the app. | It needs to be a valid APP Id or the request won't be processed.
`longitude` | YES | A double value (not string). | Value for the longitude of the device.
`latitude` | YES | A double value (not string). | Value for the latitude of the device.
`areaStart` | YES | `top`, `bottom`, `left`, `right`, or `inner` | Specifies the area where the swipe gesture started on the device screen.
`areaEnd` | YES | `top`, `bottom`, `left`, `right`, or `inner` | Specifies the area where the swipe gesture ended on the device screen.
`deviceId` | YES | A String that uniquely identifies the device. | 
`equalityParam` | YES | A custom string. | This is used in the group matching process. All the devices that want to be matched together need to provide the same value for this field.

Example:

```
{
    "type": "match",
    "criteria": "pinch",
    "apiKey": "my-personal-api-key",
    "appId": "my-personal-app-id",
    "latitude": 12.345678,
    "longitude": 34.567891,
    "areaStart": "inner",
    "areaEnd": "right",
    "deviceId": "ab12cd34fe56gh78",
    "equalityParam": "abcd"
}
```

#### Server responds:

Field label | Always present | Value(s) | Description
------------ | ------------ | ------------ | ------------
`kind` | YES | `response` | Specifies that the server is responding to a client action.
`type` | YES | `match` | Specifies that the server is responding to a Match action.
`outcome` | YES | `ok` or `fail` | Whether the Match operation was successful or not.
`reason` | NO | A string. | If present, gives more information about the operation outcome.
`groupId` | NO | A group id. | If successfully matched, this is the id of the group the client now belongs to.
`myId` | NO | An integer number. | If successfully matched, this field contains the id of the device in the group.
`group` | NO | A JSON array of integers. | If successfully matched, this field contains the information about the whole group. A device in a group is referred to as a 'matchee'.
`scheme` | NO | A Json Scheme object (see below) | If successfully matched AND an unique disposition of devices has been identified, this object contains a matrix showing where devices are with respect to each other.

*Scheme object:* it represents the position of the devices in group (if deductible)

Field label | Always present | Value(s) | Description
------------ | ------------ | ------------ | ------------
`width` | YES | An integer number. | Width of the devices' matrix.
`height` | YES | An integer number. | Height of the devices' matrix.
`devices` | YES | A JSON array of DeviceInScheme objects (see below) | The list of devices that are in the scheme.

*DeviceInScheme object:* represents the position of a device in a group. X and Y are coordinates in a bi-dimensional matrix and both start from 0. The point (0, 0) is is the top-left corner of the matrix.

Field label | Always present | Value(s) | Description
------------ | ------------ | ------------ | ------------
`id` | YES | An integer number. | The id of the device in the group (same as used in `myId` or `group` in the match response, see above)
`x` | YES | An integer number. | X coordinate of the device in the matrix. Starts at zero.
`y` | YES | An integer number. | Y coordinate of the device in the matrix. Starts at zero.

Examples:

```
A successful matching:

{
	"kind": "response",
	"type": "match",
	"outcome": "ok",
	"groupId": "zx1234xz", (example)
	"myId": 1,
	"group": [0,1],
	"scheme": {
		"width": 2,
		"height": 1,
		"devices":[
			{"id":0,"x":1,"y":0},
			{"id":1,"x":0,"y":0}
		]
	}
}

This is the scheme represented.
 _______
|   |   |
| 1 | 0 |
|___|___|

************

A more interesting scheme JSON object:

{
	"scheme": {
		"width":3,
		"height":2,
		"devices": [
			{"id":0,"x":0,"y":0},
			{"id":1,"x":1,"y":0},
			{"id":2,"x":1,"y":1},
			{"id":3,"x":2,"y":1}
		]
	}
}

The locations (0, 2) and (1, 0) are empty.
 ___________
|   |   |   |
| 0 | 1 |   |
|___|___|___|
|	|   |	|
|  	| 2 | 3	|
|___|___|___|

************

An unsuccessful match request, because it timed out.

{
	"kind":"response",
	"type":"match",
	"outcome":"fail",
	"reason":"timeout"
}
	 
```

### 1.3 Delivery input

A client that is part of a group can send payload to other clients part of the same group. There are a few possible configurations.

* **Group delivery:** the simplest delivery, a client sends the same payload to each device in the group (except himself).
* **Targeted delivery:** a client sends payload only to one or more devices in the same group. For instance, this could be used in combination with the knowledge of a device's position in the group.

The difference between these two input deliveries is only in the fact that the targeted delivery includes a list of recipients. 

An application might need to transfer large chunks of data (such as a picture). In that case it is important to give the user the feeling that something is happening, and display some information about the progress. This is accomplished using partial deliveries.

The payload can be split in multiple strings (the SDKs do it automatically for payloads heavier than a certain lenght in bytes). The client must then keep track of the chunks that he has already sent, passing the chunkId and totalChunks parameters with each input. The receiver of the payload will be able to reconstruct the entire payload.


#### Client sends:

Field label | Mandatory | Value(s) | Description
------------ | ------------ | ------------ | ------------
`type` | YES | `delivery` | The server will acknowledge the request and remove the client from the group.
`groupId` | YES | A 8-byte long UTF-8 string with the group ID. | Specifies the group that the client is part of and wants to leave.
`deliveryId` | YES | A 8-byte long unique UTF-8 string. | Identifies this particular delivery. Used in order to avoid possible confusion with other deliveries.
`payload` | YES | A string. | This payload will be delivered to the other clients in the group. It can be anything, encoded as a UTF-8 string. For instance, an image encoded in B64.
`recipients` | NO | A JSON Array with Integers | A list of recipients, using their ID in the connection (see example below). If omitted, the payload will be delivered to the entire group responding to the groupId parameter.
`totalChunks` | NO | An integer. | If this delivery carries a chunk of payload which needs to be recomposed into a bigger chunk at the other end, this number is the total number of chunks.
`chunkNr` | NO | An integer. | If this delivery carries a chunk of payload, this is the chunk number.

Example 1, single delivery:

```
{
    "type": "delivery",
    "groupId": "zx1234xz", (example groupId)
    "deliveryId": "xyz", (example deliveryId)
    "payload": "abcdefghilmnopqrstuvz"
}
```

Example 2, same delivery as above but only to a couple devices in the group:

```
{
    "type": "delivery",
    "groupId": "zx1234xz", (example groupId)
    "deliveryId": "xyz",  (example deliveryId)
    "payload": "abcdefghilmnopqrstuvz",
    "recipients": [
        0,
        3
    ]
}
```

Example 3, partial delivery:

```
{
    "type": "delivery",
    "groupId": "zx1234xz", (example groupId)
    "payload": "myPartialPayloadExample",
    "deliveryId": "123", (example deliveryId)
    "recipients": [
        2,
        4
    ],
    "totalChunks": 4,
    "chunkNr": 3
}
```

#### Server responds:

If the delivery is successful, no response is sent to the client.

If the client is trying to send payload to a group that he's not part of, the server will respond with a NotPartOfThisGroup error message:

```
{
    "kind": "response",
    "type": "delivery",
    "outcome": "fail",
    "groupId": "zx1234xz", (example groupId)
    "reason": "notPartOfThisGroup"
}
```

### 1.4 Match in Group input

A client is already part of a group and wants to use gesture communication to send data to a member of its same group. The server will respond with information about whether the match attempt was successful or not. 

The server will respond with a MatchResponse, same as the response to the 'regular' Match input (1.2, above).

#### Client sends:

Field label | Mandatory | Value(s) | Description
------------ | ------------ | ------------ | ------------
`type` | YES | `matchInGroup` | Specifies that this input is a Match request
`criteria` | YES | `swipe` | Devices using this criteria are partecipating in a collective swiping across them. See more [here](). TODO: link to page.
 |  | `pinch` | Two devices are being "pinched" together. See more [here](). TODO: link.
`apiKey` | YES | The Api KEY. | It needs to be a valid API Key or the request won't be processed.
`appId` | YES | The ID of the app. | It needs to be a valid APP Id or the request won't be processed.
`areaStart` | YES | `top`, `bottom`, `left`, `right`, or `inner` | Specifies the area where the swipe gesture started on the device screen.
`areaEnd` | YES | `top`, `bottom`, `left`, `right`, or `inner` | Specifies the area where the swipe gesture ended on the device screen.
`deviceId` | YES | A String that uniquely identifies the device. | 
`equalityParam` | YES | A custom string. | This is used in the group matching process. All the devices that want to be matched together need to provide the same value for this field.
`groupId` | YES | A String that uniquely identifies the already existing group. | 
`idInGroup` | YES | A number (as string) that identifies the device in its group. | 

Example:

```
{
    "type": "matchInGroup",
    "criteria": "pinch",
    "apiKey": "my-personal-api-key",
    "appId": "my-personal-app-id",
    "areaStart": "inner",
    "areaEnd": "right",
    "deviceId": "ab12cd34fe56gh78",
    "equalityParam": "abcd",
    "groupId": vXszU2d,
    "idInGroup": 3,
}
```

#### Server responds:

Field label | Always present | Value(s) | Description
------------ | ------------ | ------------ | ------------
`kind` | YES | `response` | Specifies that the server is responding to a client action.
`type` | YES | `matchInGroup` | Specifies that the server is responding to a Match action.
`outcome` | YES | `ok` or `fail` | Whether the Match operation was successful or not.
`groupId` | YES | A string. | The group the client already belongs to.
`movementType` | YES | An string. | A value that represents the type of movement occurred on the the device screen. Can be one of the following: `incoming`, `outgoing`, `transition`.
`group` | YES | A JSON array of integers. | The list of devices belonging to the same group `groupId` that have been matched via the gesture.

### 1.5 Leave Group input

A client which has been successfully matched can send this message in order to leave the group. Note that this is different from a Disconnect input, as the WebSocket connection will be kept open.

#### Client sends:

Field label | Mandatory | Value(s) | Description
------------ | ------------ | ------------ | ------------
`type` | YES | `leaveGroup` | The server will acknowledge the request and remove the client from the group.
`groupId` | YES | A string with the group ID. | Specifies the group that the client is part of and wants to leave.
`reason` | NO | Any string. | Provides an optional reason to why this client wants to leave the group. This reason will be delivered to any other member of the group.

Example:

```
{
    "type": "leaveGroup"
    "groupId": "zx1234xz", (example)
    "reason": "I am looking for myself."
}
```

#### Server responds:

Field label | Always present | Value(s) | Description
------------ | ------------ | ------------ | ------------
`kind` | YES | `response` | Specifies that the server is responding to a client action.
`type` | YES | `leaveGroup` | Specifies that the server is responding to a Leave Group action.
`outcome` | YES | `ok` or `fail` | Whether the operation was successful or not.
`reason` | NO | `notPartOfAnyGroup`, `notPartOfThisGroup` | If present, gives more information about the operation outcome.
`groupId` | NO | A group id. | If present, the response says something about this group.

Example:

```
{
    "kind": "response",
    "type": "leaveGroup",
    "outcome": "fail",
    "reason": "notPartOfAnyGroup"
}
```

## 2. Server to Client messages

At any moment, the server can send messages to the clients. These messages are generally the result of actions taken by other clients that belong to the same group. A client in a group is referred to as 'matchee'.

There are two kinds of messages that the server will send.

### 2.1 A Matchee has left the group

If a client is part of a group and receives this message from the server, it means that another client that has left the same group. 

Field label | Always present | Value(s) | Description
------------ | ------------ | ------------ | ------------
`kind` | YES | `message` | Specifies that the server is sending a message.
`type` | YES | `matcheeLeft` | Specifies that another device left the group the client is part of.
`groupId` | YES | The group id. | The group that the other device has left.
`matcheeId` | YES | An integer number | The id of the device which left. Same id as in the Match Response above.

Example:

```
{
    "kind": "message",
    "type": "matcheeLeft",
    "groupId": "zx1234xz", (example groupId)
    "matcheeId": 0
}
```

### 2.2 A Matchee delivered some payload

A client which is part of a group receives this message when another client, part of the same group, sends across some payload.

Field label | Always present | Value(s) | Description
------------ | ------------ | ------------ | ------------
`kind` | YES | `message` | Specifies that the server is sending a message.
`type` | YES | `delivery` | Specifies that another device sent some payload to one or more members of the same group.
`groupId` | YES | The group id. | The group that the other device has left.
`matcheeId` | YES | An integer number | The ID of the device which sent the payload. Same id as in the Match Response above.
`deliveryId` | YES | A string of variable length | The unique identifier of this delivery.
`payload` | YES | A string of variable length | The payload.
`totalChunks` | NO | An integer | If the payload is a chunk of a larger payload, this parameter indicates how many chunks there will be.
`chunkNr` | NO | An integer | If the payload is a chunk of a larger payload, this is the chunk number.


Example 1, single delivery:

```
{
    "kind": "message",
    "type": "matcheeLeft",
    "groupId": "zx1234xz", (example groupId)
    "deliveryId": "123", (example deliveryId)
    "matcheeId": 0,
    "payload": "yxzPAYLOADxyz"
}
```

Example 2, partial delivery:

```
{
    "kind": "message",
    "type": "matcheeLeft",
    "groupId": "zx1234xz", (example groupId)
    "deliveryId": "123", (example deliveryId)
    "matcheeId": 0,
    "payload": "yxzPAYLOADxyz",
    "totalChunks": 20,
	"chunkNr": 16
}
```

### 2.3 Errors

In a few cases, a server will just send an error message.

Field label | Always present | Value(s) | Description
------------ | ------------ | ------------ | ------------
`kind` | YES | `error` | Specifies that the server is sending an error.
`type` | YES | `server_error` | Specifies what kind of error this is.
`reason` | NO | A string. | If present, gives more information about the error.


