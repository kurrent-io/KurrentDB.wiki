#HTTP API - Creating Streams

Streams can be created explicitly, however if events are written to a non-existent stream, one will be created implicitly.

*NOTE: The way we handle stream metadata will change in future - it will be moved out of the <code>$stream-created</code> event and into a separate stream which will allow for updates.*

*NOTE: it is not currently possible to specify metadata for streams which are created implicitly. This is a known limitation which will be corrected in a future release of Event Store.*

##Creating a Stream Implicitly
Any write operation to a non-existent stream will result in that stream being created implicitly. A <code>$stream-created</code> event will appear as the first event in the stream.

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