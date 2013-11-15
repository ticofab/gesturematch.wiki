A sample request to the server is as follows: 

```
#!

ws://localhost:9000/requestWS?type=content&apiKey=contact-api-key&appId=123-ABC&latitude=12.00&longitude=12.00&swipeStart=4&swipeEnd=3&deviceId=id1&payload=pl1&equalityParam1=uguale

```

The endpoint of the server is `requestWS`

A request to the server should contain the following parameters:

* type: should be `content`
* apiKey: the unique API Key of the Developer
* appId: the App ID registered with our company (unique per Developer)
* latitude
* longitude
* swipeStart: admissible values: 0, 1, 2, 3, 4
* swipeEnd: admissible values: 0, 1, 2, 3, 4
* payload: the payload string (or data)
* equalityParam: any kind of string parameters is admissible, but they need to match in order for the server to find the right "cluster" of devices. (In the case of use of colors to identify the cluster, both device #1 and #2 should send the parameter "blue", for example)

