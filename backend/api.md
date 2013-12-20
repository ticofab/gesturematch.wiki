# API #

The main API is a WebSocket API. We use this technology to open a persistent WebSocket channel between the client app/service and the backend as the app/service starts up.

The endpoint to query is `ws://swipemat.ch/openWS`. 

Once the connection has been sucessfully established, the data exchange between client and server can begin. The data is always exchanged in valid JSON format.

# Client to Server inputs #

A client can send a server four types of Inputs, and each input will generate a response from the server. These four inputs are:

* **Disconnect**: the client will close the WebSocket connection.
* **Match**: the client is initiating a connection with another client.
* **Leave group**: if the client is part of a group, it will leave the group.
* **Deliver payload**: the client can deliver payload to other clients in the same group.

The JSON is built using a few fields. They are all JSON Strings, except when expressely noted.

## 1. Disconnect input ##

**Client sends:**

Field label | Mandatory | Value(s) | Description
------------ | -- | ------------ | ---- | -------
`type` | YES | `disconnect` | The server will acknowledge the request and close the connection.
`reason` | NO | Any string. | Provides an optional reason to why this client is disconnecting. If the disconnecting client is part of a group, this reason will be delivered to any other member of the group.

Example: 

```
{
    "type": "disconnect"
}
```

**Server responds:**

Field label | Always present | Value(s) | Description
------------ | -- | ------------ | ---- | -------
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

## 2. Match input ##

Field label | Mandatory | Value(s) | Description
------------ | -- | ------------ | --
`type` | YES | `match` | Specifies that this input is a Match request
`criteria` | YES | `position` | The server will try to create a group of devices matching their position. It currently works only with combinations of 2 or 4 devices. See more [here](). TODO: link to page.
 |  | `presence` | The server will match together any devices forming a "path" together. See more [here]().
`apiKey` | YES | The Api KEY. | If the Api Key is not valid, the request won't be processed.
`appId` | YES | The ID of the app. | If the App ID is invalid, the request won't be processed.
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
    "criteria": "presence",
    "apiKey": "contact-api-key",
    "appId": "123-ABC",
    "latitude": 12,
    "longitude": 12,
    "areaStart": "inner",
    "areaEnd": "right",
    "deviceId": "idjs1",
    "equalityParam": "uguale"
}
```

**Server responds:**

Field label | Always present | Value(s) | Description
------------ | -- | ------------ | ---- | -------
`kind` | YES | `response` | Specifies that the server is responding to a client action.
`type` | YES | `match` | Specifies that the server is responding to a Match action.
`outcome` | YES | `ok` or `fail` | Whether the Match operation was successful or not.
`reason` | NO | A string. | If present, gives more information about the operation outcome.
`groupId` | NO | A group id. | If successfully matched, this is the id of the group the client now belongs to.
`myselfInGroup` | NO | The JSON representation of a Matchee object (see below) | If successfully matched, this field carries information about the device in the group.
`othersInGroup` | NO | A JSON array with representation of the other devices in the group | If successfully matched, this field carries information about the other devices in the group.

*Matchee object:* it represents a device in a group.

Field label | Always present | Value(s) | Description
------------ | -- | ------------ | ---- | -------
`idInGroup` | YES | An integer number. | This is the id of the device in the group. This number needs to be used in a Delivery input if the payload if for this device.
`position` | YES | `unknown`, `undetermined`, `left`, `right`, `top`, `bottom`, `topleft`, `topright`, `bottomleft` or `bottomright` | If the `criteria` parameter in the Match request was with `position`, this value will tell where this device is in space with respect to other devices. If the `criteria` was `presence`, this field is always `undtermined`.

Example:

```
{
    "kind": "response",
    "type": "match",
    "outcome": "ok",
    "groupId": "xxEXAMPLEGROUPxx",
    "myselfInGroup": {
        "idInGroup": 0,
        "position": "undetermined"
    },
    "othersInGroup": [
        {
            "idInGroup": 1,
            "position": "undetermined"
        }
    ]
}
```

## 3. Leave Group input ##

Field label | Mandatory | Value(s) | Description
------------ | -- | ------------ | ---- | -------
`type` | YES | `leaveGroup` | The server will acknowledge the request and remove the client from the group.
`groupId` | YES | A string with the group ID. | Specifies the group that the client is part of and wants to leave.
`reason` | NO | Any string. | Provides an optional reason to why this client wants to leave the group. This reason will be delivered to any other member of the group.

Example:

```
{
    "type": "leaveGroup"
    "groupId": "x1y2w3z4"
    "reason": "I am looking for myself."
}
```

**Server responds:**

Field label | Always present | Value(s) | Description
------------ | -- | ------------ | ---- | -------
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

## 4. Delivery input ##

Field label | Mandatory | Value(s) | Description
------------ | -- | ------------ | ---- | -------
`type` | YES | `leaveGroup` | The server will acknowledge the request and remove the client from the group.
`groupId` | YES | A string with the group ID. | Specifies the group that the client is part of and wants to leave.
`recipients` | YES | A JSON Array with Integers | A list of recipients, using their ID in the connection (see below).
`deliveryId` | YES | A unique String. | Identifies this particular delivery. Used in order to avoid possible confusion with other deliveries.
`payload` | YES | A string. | This payload will be delivered to the other clients in the group. It can be anything, encoded as a string. Like an image encoded in B64.
`totalChunks` | NO | An integer. | If this delivery carries a chunk of payload which needs to be recomposed into a bigger chunk at the other end, this number is the total number of chunks.
`chunkNr` | NO | An integer. | If this delivery carries a chunk of payload, this is the chunk number.

Example 1, single delivery:

```
{
    "type": "delivery",
    "groupId": "xxEXAMPLEGROUPIDxx",
    "payload": "abcdefghilmnopqrstuvz",
    "recipients": [
        1,
        2,
        3
    ]
}
```

Example 2, partial delivery:

```
{
    "type": "delivery",
    "groupId": "xxEXAMPLEGROUPIDxx",
    "payload": "myPartialPayloadExample",
    "recipients": [
        2,
        4
    ],
    "totalChunks": 4,
    "chunkNr": 3
}
```

**Server responds:**

Nothing. Deliveries are left without response, as an experiment.


## Server to Client messages ##

At any moment, the server can send messages to the clients. These messages are generally the result of actions taken by other clients that belong to the same group.

There are two kinds of messages that the server will send.

## 1. A Matchee has left the group ##

Field label | Always present | Value(s) | Description
------------ | -- | ------------ | ---- | -------
`kind` | YES | `message` | Specifies that the server is sending a message.
`type` | YES | `matcheeLeft` | Specifies that another device left the group the client is part of.
`groupId` | YES | The group id. | The group that the other device has left.
`matcheeId` | YES | An integer number | The Matchee ID of the device which left, as specified in the Matchee object.

Example:

```
{
    "kind": "message",
    "type": "matcheeLeft",
    "groupId": "xxEXAMPLEGROUPIDxx"
    "matcheeId": 0
}
```

## 2. A Matchee delivered some payload ##

Field label | Always present | Value(s) | Description
------------ | -- | ------------ | ---- | -------
`kind` | YES | `message` | Specifies that the server is sending a message.
`type` | YES | `delivery` | Specifies that another device sent some payload to one or more members of the same group.
`groupId` | YES | The group id. | The group that the other device has left.
`matcheeId` | YES | An integer number | The Matchee ID of the device which sent the payload.
`deliveryId` | YES | A string of variable length | The unique identifier of this delivery.
`payload` | YES | A string of variable length | The payload.
`totalChunks` | NO | An integer | If the payload is a chunk of a larger payload, this parameter indicates how many chunks there will be.
`chunkNr` | NO | An integer | If the payload is a chunk of a larger payload, this is the chunk number.


Example 1, single delivery:

```
{
    "kind": "message",
    "type": "matcheeLeft",
    "groupId": "xxEXAMPLEGROUPIDxx"
    "matcheeId": 0,
    "payload": "yxzPAYLOADxyz"
}
```

Example 2, partial delivery:

```
{
    "kind": "message",
    "type": "matcheeLeft",
    "groupId": "xxEXAMPLEGROUPIDxx"
    "matcheeId": 0,
    "payload": "yxzPAYLOADxyz",
    "totalChunks": 20,
	"chunkNr": 16
}
```

## 3. Errors ##

In a few cases, a server will just send an error message.

Field label | Always present | Value(s) | Description
------------ | -- | ------------ | ---- | -------
`kind` | YES | `error` | Specifies that the server is sending an error.
`type` | YES | `server_error` | Specifies what kind of error this is.
`reason` | NO | A string. | If present, gives more information about the error.



