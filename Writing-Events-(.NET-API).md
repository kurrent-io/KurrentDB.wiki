#Writing Events (.NET API)

The client API can be used to write one or more events to a stream atomically. This can be done either by appending the events to the stream in one operation, or by starting a transaction on the stream, writing events in one or more operations in that transaction, and then committing the transaction.

##Methods

**Appending to a stream in a single write**

- <code>Task **AppendToStreamAsync**(string stream, int expectedVersion, IEnumerable<EventData> events)</code>

- <code>void **AppendToStream**(string stream, int expectedVersion, params EventData[] events)</code>

- <code>Task **AppendToStreamAsync**(string stream, int expectedVersion, params EventData[] events)</code>

- <code>void **AppendToStream**(string stream, int expectedVersion, IEnumerable<EventData> events)</code>

**Using a transaction to append to a stream across multiple writes**

*On <code>EventStoreConnection</code>*:

- <code>Task&lt;EventStoreTransaction&gt; **StartTransactionAsync**(string stream, int expectedVersion)</code>

- <code>EventStoreTransaction **StartTransaction**(string stream, int expectedVersion)</code>

- <code>EventStoreTransaction **ContinueTransaction**(long transactionId)</code>

*On <code>EventStoreTransaction</code>*:

- <code>Task **WriteAsync**(IEnumerable&lt;EventData&gt; events)</code>

- <code>Task **WriteAsync**(params EventData[] events)</code>

- <code>void **Write**(IEnumerable&lt;EventData&gt; events)</code>

- <code>void **Write**(params EventData[] events)</code>

- <code>Task **CommitAsync**()</code>

- <code>void **Commit**()</code>

- <code>void **Rollback**()</code>

##EventData

The writing methods all use a type named <code>EventData</code> to represent an event to be stored. Instances of <code>EventData</code> are immutable.

The Event Store does not have any built-in serialization, so the body and metadata for each event are represented in <code>EventData</code> as a <code>byte[]</code>. Some examples using popular serialization frameworks are available [here](wiki/Building-EventData-%28.NET API%29).

The members on <code>EventData</code> are:

- <code>Guid **EventId**</code> - A unique ID for the event.

- <code>string **Type**</code> - The name of the event type. This can be used later for [pattern matching in projections](wiki/Pattern-Matching-%28Projections%29), so should be a human-readable name rather than a CLR type name, for example.

- <code>bool **IsJson**</code> - If the data and metadata fields are serialized as JSON, this should be set to true. Setting this to true will allow projections to operate on the event.

- <code>byte[] **Data**</code> - The serialized data representing the event to be stored.

- <code>byte[] **Metadata**</code> - The serialized data representing metadata about the event to be stored.

Instances of <code>EventData</code> are build using the following constructor:

<code>
public EventData(Guid eventId, string type, bool isJson, byte[] data, byte[] metadata)
</code>