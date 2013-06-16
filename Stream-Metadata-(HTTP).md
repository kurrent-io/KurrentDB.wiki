Reading and Writing Stream Metadata over HTTP

Every stream in the Event Store has metadata associated with it. Internally the stream metadata includes such information as the ACL of that stream as well as the maxlength/maxage for that stream. Client code can also put information into stream metadata for use with projections or for use through the client api. 

The metadata stored with the stream is stored internally as json. All of the metadata can be accessed over the HTTP restful APIs. 

#Reading Stream Metadata

To read the metadata a GET to the attached metadata resource should be used. The resource is http://domain.com/streams/metadata if you do a get to this resource you will be returned the metadata for the associated stream. In general however you should not access metadata by bookmarking it however. If you access the main stream feed of a stream there is a rel link that tells you where the metadata lives. While it is possible to bookmark the link on your own it is highly not recommended and you should use the rel link as we retain the ability to change our internal link structures without breaking your client.

```http
ouro@ouroboros:>curl -i http://127.0.0.1:2113/streams/$users --user admin:changeit
HTTP/1.1 200 OK
Cache-Control: max-age=0, no-cache, must-revalidate
Content-Length: 1267
Content-Type: application/vnd.eventstore.atom+json; charset: utf-8
ETag: "0;-2060438500"
Vary: Accept
Server: Microsoft-HTTPAPI/2.0
Access-Control-Allow-Methods: POST, DELETE, GET, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
Access-Control-Allow-Origin: *
Date: Sun, 16 Jun 2013 15:08:49 GMT

{
  "title": "Event stream '$users'",
  "id": "http://127.0.0.1:2113/streams/%24users",
  "updated": "2013-06-16T15:08:47.5245306Z",
  "author": {
    "name": "EventStore"
  },
  "links": [
    {
      "uri": "http://127.0.0.1:2113/streams/%24users",
      "relation": "self"
    },
    {
      "uri": "http://127.0.0.1:2113/streams/%24users/head/backward/20",
      "relation": "first"
    },
    {
      "uri": "http://127.0.0.1:2113/streams/%24users/0/forward/20",
      "relation": "last"
    },
    {
      "uri": "http://127.0.0.1:2113/streams/%24users/1/forward/20",
      "relation": "previous"
    },
    {
      "uri": "http://127.0.0.1:2113/streams/%24users/metadata",
      "relation": "metadata"
    }
  ],

```

Once you have the URI of the metadata, a simple get will get the metadata associated with the stream.

```http
ouro@ouroboros:> curl -i http://127.0.0.1:2113/streams/$users/metadata --user admin:chang
eit
HTTP/1.1 200 OK
Cache-Control: max-age=31536000, public
Content-Length: 652
Content-Type: application/vnd.eventstore.atom+json; charset: utf-8
Vary: Accept
Server: Microsoft-HTTPAPI/2.0
Access-Control-Allow-Methods: GET, POST, GET, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
Access-Control-Allow-Origin: *
Date: Sun, 16 Jun 2013 13:18:29 GMT

{
  "title": "0@$$$users",
  "id": "http://127.0.0.1:2113/streams/%24%24%24users/0",
  "updated": "2013-06-16T12:25:13.8428624Z",
  "author": {
    "name": "EventStore"
  },
  "summary": "$metadata",
  "content": {
    "eventStreamId": "$$$users",
    "eventNumber": 0,
    "eventType": "$metadata",
    "data": {
      "readRole": "$all",
      "metaReadRole": "$all"
    },
    "metadata": ""
  },
  "links": [
    {
      "uri": "http://127.0.0.1:2113/streams/%24%24%24users/0",
      "relation": "edit"
    },
    {
      "uri": "http://127.0.0.1:2113/streams/%24%24%24users/0",
      "relation": "alternate"
    }
  ]
}
```

Note that reading metadata may require that you pass credentials if you have security enabled. If you do not pass credentials and they are required you will receive a 401 unauthorized.

```http
ouro@ouroboros:> curl -i http://127.0.0.1:2113/streams/$users/metadata
HTTP/1.1 401 Unauthorized
Content-Length: 0
Content-Type: text/plain; charset: utf-8
Server: Microsoft-HTTPAPI/2.0
Access-Control-Allow-Methods: GET, POST, GET, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
Access-Control-Allow-Origin: *
WWW-Authenticate: Basic realm="ES"
Date: Sun, 16 Jun 2013 13:20:22 GMT
```

#Writing Metadata
To update metadata for a stream just post back to the {stream}/metadata resource. This will replace the metadata of the stream with the information posted.

```json
content of data.txt
  [
    {
      "eventId": "7c314750-05e1-439f-b2eb-f5b0e019be72",
      "eventType": "$user-updated",
      "data": {
                "readRole": "$all",
                "metaReadRole": "$all" 
            }
    }
  ]
```

Then this information can be posted to the stream. You can of course add your own information to stream metadata such as what adapter a stream came from or anything else you can imagine. To post this information to the stream metadata use a webclient and issue the equivalent of the following curl command.

```http
oruo@ouroboros:> curl -i -d @data.txt http://127.0.0.1:2113/streams/$users/metadata --use
r admin:changeit -H "Content-Type: application/json"
HTTP/1.1 201 Created
Content-Length: 0
Content-Type: text/plain; charset: utf-8
Location: http://127.0.0.1:2113/streams/%24%24%24users/1
Server: Microsoft-HTTPAPI/2.0
Access-Control-Allow-Methods: GET, POST, GET, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
Access-Control-Allow-Origin: *
Date: Sun, 16 Jun 2013 14:50:21 GMT

```

It is possible that the user defined does not have permissions to write the metadata of the stream. If this is the case the system will respond with a 401 unauthorized.


```http
ouro@ouroboros:> curl -i -d @data.txt http://127.0.0.1:2113/streams/$users/metadata --use
r admin2:changeit -H "Content-Type: application/json"
HTTP/1.1 401 Unauthorized
Content-Length: 0
Server: Microsoft-HTTPAPI/2.0
Access-Control-Allow-Methods:
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
Access-Control-Allow-Origin: *
WWW-Authenticate: Basic realm="ES"
Date: Sun, 16 Jun 2013 14:51:37 GMT

```