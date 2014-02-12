The ES-LongPoll header is used to instruct the server that when on the head link of a stream and no data is available the server should wait some period of time to see if data becomes available.

**The long poll header is supported from version 2.1 and higher. Lower versions will ignore the header**

This can be used to provide lower latency for atom clients as opposed to client initiated polling. Instead of the client polling every say 5 seconds to get data from the feed the client would send up a request with "ES-LongPoll: 15". This instructs the backend to wait for up to 15 seconds before returning with no result. The latency is therefore lowered from the poll interval to about 10ms from the time an event is written until the time the http connection is notified.

The use of the ES-LongPoll header can be seen in the following curl command.

```code
ouro@ouroboros:~curl -i 'http://127.0.0.1:2113/streams/$$$users' -H 'ES-LongPoll: 10' -u admin:changeit
```
```http
HTTP/1.1 200 OK
Cache-Control: max-age=0, no-cache, must-revalidate
Content-Length: 1266
Content-Type: application/vnd.eventstore.atom+json; charset=utf-8
ETag: "0;-2060438500"
Vary: Accept
Server: Microsoft-HTTPAPI/2.0
Access-Control-Allow-Methods: POST, DELETE, GET, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER, Authorization
Access-Control-Allow-Origin: *
Date: Wed, 12 Feb 2014 11:41:54 GMT

{
  "title": "Event stream '$$$users'",
  "id": "http://127.0.0.1:2113/streams/%24%24%24users",
  "updated": "2014-02-12T10:01:33.9012924Z",
  "streamId": "$$$users",
  "author": {
    "name": "EventStore"
  },
  "headOfStream": false,
  "links": [
    {
      "uri": "http://127.0.0.1:2113/streams/%24%24%24users",
      "relation": "self"
    },
    {
      "uri": "http://127.0.0.1:2113/streams/%24%24%24users/head/backward/20",
      "relation": "first"
    },
    {
      "uri": "http://127.0.0.1:2113/streams/%24%24%24users/1/forward/20",
      "relation": "previous"
    },
    {
      "uri": "http://127.0.0.1:2113/streams/%24%24%24users/metadata",
      "relation": "metadata"
    }
  ],
  "entries": [
  ]
}
```

If you do not insert any events into the stream while this is running it will take 10 seconds for the http request to finish. If you append an event to the stream while its running you will see the result for that request when the event is appended.

![Google analytics pixel](https://gaproxy-1.apphb.com/UA-40176181-1/Wiki/HTTP-LongPoll-Header)