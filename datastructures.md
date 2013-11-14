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

type  | Interpreter | JSON Example
------------- | ------------- | -------------
NAME  | Simple | {"value":"Fabio Tiriticco"}
EMAIL | Simple | {"value":"fabio@fabway.co"}
PHONE | Simple | {"value":"+31 6 12345678"}
ADDRESS | Simple | {"value":"Damplein 1, 1010AA Amsterdam"}
TWITTER | Simple | {"value":"ticofab"}
FACEBOOK | Facebook | {"name":"Fabio Tiriticco","link":"http://www.facebook.com/ticofab","id":"598312831"}
LINKEDIN | Linkedin | TBI

Each item will be transferred as a simple JSON structure with fields type and content. For example,

    {
        "type":"NAME",
        "content":"{"value":"Fabio Tiriticco"}"
    }
    
    {
        "type":"NAME",
        "content":"
                    {
                        "name":"Fabio Tiriticco",
                        "link":"http://www.facebook.com/ticofab",
                        "id":"598312831"
                    }
                "
    }
    