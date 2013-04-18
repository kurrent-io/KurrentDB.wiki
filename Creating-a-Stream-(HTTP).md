Streams can be created explicitly, however if events are written to a non-existent stream, one will be created implicitly.

*NOTE: The way we handle stream metadata will change in future - it will be moved out of the <code>$stream-created</code> event and into a separate stream which will allow for updates.*

*NOTE: it is not currently possible to specify metadata for streams which are created implicitly. This is a known limitation which will be corrected in a future release of Event Store.*

##Creating a Stream Implicitly
Any write operation to a non-existent stream will result in that stream being created implicitly. A <code>$stream-created</code> event will appear as the first event in the stream.

simple-event.txt:

```json
{
	"CorrelationId" : "0f7fac5b-d9cb-469f-a167-70867728950e",
	"ExpectedVersion" : "-1",
	"Events" : [
			{
				"EventId" : "0f9fad5b-d9cb-469f-a165-70867728951e",
   				"EventType" : "Type",
				"Data" : { "Foo" : "Bar" },
				"Metadata" : { "Something" : "AValue"}
			}
		   ]
}
```

Then posting this data to the /streams/newstream resource will result in the stream being created.

```http
ouro@ouroboros:~$ curl -i -d @/home/ouro/Downloads/simpleevent.txt "http://127.0.0.1:2113/streams/newstream" -H "Content-Type:application/json"
HTTP/1.1 201 Created
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: POST, GET, PUT, DELETE
Location: http://127.0.0.1:2113/streams/newstream/1
Content-Type: application/json
Server: Mono-HTTPAPI/1.0
Date: Wed, 12 Sep 2012 11:26:28 GMT
Content-Length: 0
Keep-Alive: timeout=15,max=100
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