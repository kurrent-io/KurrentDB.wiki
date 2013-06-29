Streams can be created explicitly, however if events are written to a non-existent stream, one will be created implicitly.

*NOTE: The way we handle stream metadata will change in future - it will be moved out of the <code>$stream-created</code> event and into a separate stream which will allow for updates.*

*NOTE: it is not currently possible to specify metadata for streams which are created implicitly. This is a known limitation which will be corrected in a future release of Event Store.*

##Creating a Stream Implicitly
Any write operation to a non-existent stream will result in that stream being created implicitly. 

simple-event.txt:

```json
[
  {
    "eventId": "fbf4b1a1-b4a3-4dfe-a01f-ec52c34e16e4",
    "eventType": "event-type",
    "data": {

      "a": "1"
    }
  }
]

```

Then posting this data to the /streams/anewstream resource will result in the stream being created.

```http
ouro@ouroboros:~/src/EventStore.wiki$ curl -i -d @/home/ouro/test.js http://127.0.0.1:2113/streams/newstream -H "Content-Type: application/json"
HTTP/1.1 201 Created
Access-Control-Allow-Methods: POST, DELETE, GET, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
Access-Control-Allow-Origin: *
Location: http://127.0.0.1:2113/streams/newstream/1
Content-Type: text/plain; charset: utf-8
Server: Mono-HTTPAPI/1.0
Date: Sat, 29 Jun 2013 18:27:17 GMT
Content-Length: 0
Keep-Alive: timeout=15,max=100

```

We can see it has been created by then trying to read from that stream

```http
ouro@ouroboros:~/src/EventStore.wiki$ curl -i http://127.0.0.1:2113/streams/anewstream
HTTP/1.1 200 OK
Access-Control-Allow-Methods: POST, DELETE, GET, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
Access-Control-Allow-Origin: *
Cache-Control: max-age=0, no-cache, must-revalidate
Vary: Accept
ETag: "1;248368668"
Content-Type: application/vnd.eventstore.atom+json; charset: utf-8
Server: Mono-HTTPAPI/1.0
Date: Sat, 29 Jun 2013 18:28:50 GMT
Content-Length: 1766
Keep-Alive: timeout=15,max=100

{
  "title": "Event stream 'anewstream'",
  "id": "http://127.0.0.1:2113/streams/anewstream",
  "updated": "2013-06-29T15:28:41.218481Z",
  "streamId": "anewstream",
  "author": {
    "name": "EventStore"
  },
  "links": [
    {
      "uri": "http://127.0.0.1:2113/streams/anewstream",
      "relation": "self"
    },
    {
      "uri": "http://127.0.0.1:2113/streams/anewstream/head/backward/20",
      "relation": "first"
    },
    {
      "uri": "http://127.0.0.1:2113/streams/anewstream/0/forward/20",
      "relation": "last"
    },
    {
      "uri": "http://127.0.0.1:2113/streams/anewstream/1/forward/20",
      "relation": "previous"
    },
    {
      "uri": "http://127.0.0.1:2113/streams/anewstream/metadata",
      "relation": "metadata"
    }
  ],
  "entries": [
    {
      "title": "0@anewstream",
      "id": "http://127.0.0.1:2113/streams/anewstream/0",
      "updated": "2013-06-29T15:28:41.218456Z",
      "author": {
        "name": "EventStore"
      },
      "summary": "event-type",
      "links": [
        {
          "uri": "http://127.0.0.1:2113/streams/anewstream/0",
          "relation": "edit"
        },
        {
          "uri": "http://127.0.0.1:2113/streams/anewstream/0",
          "relation": "alternate"
        }
      ]
    }
  ]
}
```

##Creating a Stream Explicitly

In order to create a stream explicitly, make a POST request to the /streams URL.

The data in the request are:

- **eventStreamId:** the name of the stream to create
- **metadata:** metadata for the stream. If the contents is a string of JSON, the metdata can be read using the internal projections framework


###JSON

Example request body:

	{
		'eventStreamId': 'testEventStreamJSON',
		'metadata': 'streamMetadata'
	}

Example request:

    ouro@ouroboros$ curl -i -H "Content-Type: application/json" -d "{'eventStreamId': 'testEventStream', 'metadata': ''}" http://localhost:2113/streams

Example response:

    HTTP/1.1 201 Stream created
    Content-Length: 0
    Content-Type: ; charset: utf-8
    Location: http://127.0.0.1:2113/streams/testEventStream
    Server: Microsoft-HTTPAPI/2.0
    Access-Control-Allow-Methods: POST, OPTIONS
    Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
    Access-Control-Allow-Origin: *
    Date: Thu, 28 Feb 2013 19:21:17 GMT

###XML

Example request body:

	<create-stream>
		<EventStreamId>testEventStreamXML</EventStreamId>
		<Metadata>streamMetadata</Metadata>
	</create-stream>

Example request:

    ouro@ouroboros$ curl -i -H "Content-Type: application/xml" -d "<create-stream><EventStreamId>id2</EventStreamId><Metadata>metadata2</Metadata></create-stream>" http://localhost:2113/streams

Example response:

	HTTP/1.1 201 Stream created
	Content-Length: 0
	Content-Type: ; charset: utf-8
	Location: http://localhost:2113/streams/id2
	Server: Microsoft-HTTPAPI/2.0
	Access-Control-Allow-Methods: POST, OPTIONS
	Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
	Access-Control-Allow-Origin: *
	Date: Mon, 18 Mar 2013 14:32:35 GMT

![Google analytics pixel](https://gaproxy-1.apphb.com/UA-40176181-1/Wiki/Creating-A-Stream-HTTP)