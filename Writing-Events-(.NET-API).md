#Writing Events (.NET API)

The client API can be used to write one or more events to a stream atomically. This can be done either by appending the events to the stream in one operation, or by starting a transaction on the stream, writing events in one or more operations in that transaction, and then committing the transaction.

##Methods

**Appending events to a stream**

**Writing in a transaction**

##EventData

The writing methods all use a type named <code>EventData</code> to represent an event to be stored. Instances of <code>EventData</code> are immutable.

The Event Store does not have any built-in serialization, so the body and metadata for each event are represented in <code>EventData</code> as a <code>byte[]</code>. Some examples using popular serialization frameworks are available [here](wiki/Building-EventData-%28.NET API%29).

The members on <code>EventData</code> are:

- <code>Guid **EventId**</code>
- <code>string **Type**</code>
- <code>bool **IsJson**</code>
- <code>byte[] **Data**</code>
- <code>byte[] **Metadata**</code>

Instances of <code>EventData</code> are build using the following constructor:

<pre>
public EventData(Guid eventId, 
                 string type,
                 bool isJson,
                 byte[] data,
                 byte[] metadata)
</pre>