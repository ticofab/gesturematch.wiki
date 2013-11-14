### Data Models ###

The 'type' parameters describe the item we let the user exchange. They are:

* NAME
* EMAIL
* PHONE
* ADDRESS
* FACEBOOK
* TWITTER
* LINKEDIN

Each item in the profile is described by a 'content' field. Those contain JSON values, which will be interpreted differently according to the type:


<table>
    <tr>
        <td><b>type</b></td>
        <td><b>Interpreter</b></td>
        <td><b>JSON example</b></td>
    </tr>
    <tr>
        <td>Name</td>
        <td>Simple</td>
        <td>{"value":"Fabio Tiriticco"}</td>
    </tr>
    <tr>
        <td>Email</td>
        <td>Simple</td>
        <td>{"value":"fabio@fabway.co"}</td>
    </tr>
    <tr>
        <td>Phone</td>
        <td>Simple</td>
        <td>{"value":"+31 6 12345678"}</td>
    </tr>
    <tr>
        <td>Address</td>
        <td>Simple</td>
        <td>{"value":"Damplein 1, 1010AA Amsterdam"}</td>
    </tr>
    <tr>
        <td>Twitter</td>
        <td>Simple</td>
        <td>{"value":"ticofab"}</td>
    </tr>
    <tr>
        <td>Facebook</td>
        <td>Facebook</td>
        <td>{"name":"Fabio Tiriticco","link":"http://www.facebook.com/ticofab","id":"598312831"}</td>
    </tr>
    <tr>
        <td>Linkedin</td>
        <td>Linkedin</td>
        <td>TBI</td>
    </tr>
</table>



Each item will be transferred as a simple JSON structure with fields type and content. For example,

{
    "type":"NAME",
    "content":"{"value":"Fabio Tiriticco"}"
}


{
    "type":"NAME",
    "content":"{
                "name":"Fabio Tiriticco",
                "link":"http://www.facebook.com/ticofab",
                "id":"598312831"
            }"
}
