# API #

The main API is a WebSocket API. We use this technology to open a persistent WebSocket channel between the client app/service and the backend as the app/service starts up.

The endpoint to query is `ws://swipemat.ch/openWS`. 

Once the connection has been sucessfully established, the data exchange between client and server can begin. The data is always exchanged in valid JSON format.

## Client to Server data format ##

A client can send a server four types of Inputs. These four inputs are:

* **Disconnect**: the client will close the WebSocket connection.
* **Match**: the client is initiating a connection with another client.
* **Leave group**: if the client is part of a group, it will leave the group.
* **Deliver payload**: the client can deliver payload to other clients in the same group.

The JSON is built using a few fields. They are all JSON Strings, except when expressely noted. To each input, a response will follow from the server.

#### 1. Disconnect input ####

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

#### 2. Match input ####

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

#### 3. Leave Group input ####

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

#### 4. Delivery input ####

Field label | Mandatory | Value(s) | Description
------------ | -- | ------------ | ---- | -------
`type` | YES | `leaveGroup` | The server will acknowledge the request and remove the client from the group.
`groupId` | YES | A string with the group ID. | Specifies the group that the client is part of and wants to leave.
`recipients` | YES | A JSON Array with Integers | A list of recipients, using their ID in the connection (see below).
`payload` | YES | A string. | This payload will be delivered to the other clients in the group. It can be anything, encoded as a string. Like an image encoded in B64.

Example:

```
{
    "type": "delivery",
    "groupId": "x1y2w3z4",
    "payload": "abcdefghilmnopqrstuvz",
    "recipients": [
        1,
        2,
        3
    ]
}
```

## TODO Server to Client data format ##

### TODO ###

In general, any message is composed by a few fields.

Field label | Purpose | Possible values | Meaning
------------ | ------------- | ------------ | ----
kind | Explains what is the purpose of this message. | response | The JSON data is sent in response to an action from the client.
 | | invalidInput | The JSON received from the client was invalid or impossible to parse for some reason.
 | | message | This JSON is a server-initiated push message for the client. Such messages may arrive at any moment without the client doing anything.

If the `kind` is `response` 



```
#!json

{
    "outcome":"matched2",
    "payload":"xxxxxx"
}
```

,
{
    "type":"FACEBOOK",
    "content":
                {
                    "name":"Fabio Tiriticco",
                    "link":"http://www.facebook.com/ticofab",
                    "id":"598312831"
                }

}
]
```