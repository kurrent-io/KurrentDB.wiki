Writing to a stream over http is simply a POST to the resource of the stream. If the stream does not exist then the stream will be implicitly created.

Posts to the stream must be of the following form.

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

###Create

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

###Appending Events

If you edit the Message Id Guid and post it again it will append to the stream.

```http
ouro@ouroboros:~$ curl -i -d @/home/greg/Downloads/simpleevent.txt "http://127.0.0.1:2113/streams/newstream" -H "Content-Type:application/json"
HTTP/1.1 201 Created
Access-Control-Allow-Methods: DELETE, GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
Access-Control-Allow-Origin: *
Location: http://127.0.0.1:2113/streams/newstream/2
Content-Type: ; charset: utf-8
Server: Mono-HTTPAPI/1.0
Date: Wed, 03 Apr 2013 15:21:53 GMT
Content-Length: 0
Keep-Alive: timeout=15,max=100
```

*Note that here the content is being posted as json. The content can also be posted in other media types such as xml so long as the event store is told what the content type is appropriately and can deserialize the body.*

###Data in Post 

As seen below there are some bits of data that you post with your events when posting to the Event Store.

```json
{
	"CorrelationId" : "0f7fac5b-d9cb-469f-a167-70867728950e",
	"ExpectedVersion" : "3",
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

CorrelationId can be used to correlate your events (though not used often). ExpectedVersion which describes what version you expect the stream to have for optimistic concurrency *described further below*
An array of events with metadata

The expected version field is normally a number representing the version of the stream you read from. As an example if you read from the stream and it was at version 5 then you expect it to be at version 5. This can allow for optimistic locking when having multiple things reading/writing to streams. If your expected version is not the current version you will receive a HTTP status code of 400. *See Idempotency section below, if you post the same event twice it will be idempotent and will not give a version error.*

```http
ouro@ouroboros:~$ curl -i -d @/home/ouro/Downloads/simpleevent.txt "http://127.0.0.1:2113/streams/newstream" -H "Content-Type:application/json"
HTTP/1.1 400 Wrong expected EventNumber
Access-Control-Allow-Methods: DELETE, GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
Access-Control-Allow-Origin: *
Content-Type: ; charset: utf-8
Server: Mono-HTTPAPI/1.0
Date: Wed, 03 Apr 2013 16:28:34 GMT
Content-Length: 0
Connection: close
```

There are also some special values you can put into the expected version field.

-2 states that this write should never conflict with anything and should always succeed.
-1 states that the stream should not exist at the time of the writing (this write will create it)
0 states that the stream should exist but should be empty

###Batch Writes

You can include more than one write in a single post. To do this you place multiple events inside of the array representing the events (and metadata if you wish to place metadata on your events). 

This can be seen in the following post body that would insert two events.

```json
{
  "CorrelationId" : "0f7fac5b-d9cb-469f-a167-70867728950e",
  "ExpectedVersion" : "3",
  "Events" : [
    {
      "EventId" : "0f9fad5b-d9cb-469f-a165-70867728951e",
      "EventType" : "Type",
      "Data" : { "Foo" : "Bar" },
      "Metadata" : { "Something" : "AValue"}
    },
    {
      "EventId" : "0f9A3243-d89b-413f-321e-71236327811a",
      "EventType" : "Type2",
      "Data" : { "Foo2" : "Bar2" },
      "Metadata" : { "Something" : "AValue"}
    }
  ]
}
```

When you write multiple events in a single post, they are treated transactionally. All events will be written together or all will fail.

###Idempotency

Appends to streams are idempotent based upon the EventId assigned in your post. If I were to re-run the last curl command it will return the same value again.

```http
ouro@ouroboros:~$ curl -i -d @/home/greg/Downloads/simpleevent.txt "http://127.0.0.1:2113/streams/newstream" -H "Content-Type:application/json"
HTTP/1.1 201 Created
Access-Control-Allow-Methods: DELETE, GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
Access-Control-Allow-Origin: *
Location: http://127.0.0.1:2113/streams/newstream/2
Content-Type: ; charset: utf-8
Server: Mono-HTTPAPI/1.0
Date: Wed, 03 Apr 2013 15:21:53 GMT
Content-Length: 0
Keep-Alive: timeout=15,max=100
```

This is a very important behaviour as this is how error handling works. If you get a timeout, broken connection, no answer, etc from your HTTP POST then your job is to retry the post. You must also keep the same uuid that you assigned to the event in the first post.

If you are using expected version with your message the event store is 100% idempotent. If you are using Any as your expected version the Event Store will do its best to keep things idempotent but cannot always assure that everything is fully idempotent and you will end up in atleast-once messaging. This is discussedc further in the idempotency document.

![Google analytics pixel](https://gaproxy-1.apphb.com/UA-40176181-1/Wiki/Writing-to-a-Stream-HTTP)