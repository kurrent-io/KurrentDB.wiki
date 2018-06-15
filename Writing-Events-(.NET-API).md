&nbsp;

&nbsp;

&nbsp;

# DOCS HAVE MOVED

**This wiki is no longer maintained and should not be used. Read the Event Store docs at [docs.geteventstore.com](http://docs.geteventstore.com).**

The latest version of the page you are currently viewing is [available here](https://eventstore.org/docs/dotnet-api/writing-to-a-stream/index.html).

&nbsp;

&nbsp;

&nbsp;

The client API can be used to write one or more events to a stream atomically. This can be done either by appending the events to the stream in one operation, or by starting a transaction on the stream, writing events in one or more operations in that transaction, and then committing the transaction.

An optimistic concurrency check can be made during the write by specifying the version at which the stream is expected to be currently. Identical write operations are idempotent if the optimistic concurrency check is not disabled. More information on optimistic concurrency and idempotence can be found [here](../wiki/Optimistic-Concurrency-&-Idempotence).

##Methods

###Appending to a stream in a single write

- <code>Task **AppendToStreamAsync**(string stream, int expectedVersion, IEnumerable<EventData> events)</code>

- <code>Task **AppendToStreamAsync**(string stream, int expectedVersion, params EventData[] events)</code>

- <code>void **AppendToStream**(string stream, int expectedVersion, IEnumerable<EventData> events)</code>

- <code>void **AppendToStream**(string stream, int expectedVersion, params EventData[] events)</code>

###Using a transaction to append to a stream across multiple writes

####On <code>EventStoreConnection</code>:

- <code>Task&lt;EventStoreTransaction&gt; **StartTransactionAsync**(string stream, int expectedVersion)</code>

- <code>EventStoreTransaction **StartTransaction**(string stream, int expectedVersion)</code>

- <code>EventStoreTransaction **ContinueTransaction**(long transactionId)</code>

####On <code>EventStoreTransaction</code>:

- <code>Task **WriteAsync**(IEnumerable&lt;EventData&gt; events)</code>

- <code>Task **WriteAsync**(params EventData[] events)</code>

- <code>void **Write**(IEnumerable&lt;EventData&gt; events)</code>

- <code>void **Write**(params EventData[] events)</code>

- <code>Task **CommitAsync**()</code>

- <code>void **Commit**()</code>

- <code>void **Rollback**()</code>

##EventData

The writing methods all use a type named <code>EventData</code> to represent an event to be stored. Instances of <code>EventData</code> are immutable.

The Event Store does not have any built-in serialization, so the body and metadata for each event are represented in <code>EventData</code> as a <code>byte[]</code>. Some examples using popular serialization frameworks are available [here](wiki/Building-EventData-Instances-%28.NET API%29).

The members on <code>EventData</code> are:

- <code>Guid **EventId**</code> - A unique ID for the event. This is used in idempotency checks (see below).

- <code>string **Type**</code> - The name of the event type. This can be used later for [pattern matching in projections](wiki/Pattern-Matching-%28Projections%29), so should be a &ldquo;friendly&rdquo; name rather than a CLR type name, for example.

- <code>bool **IsJson**</code> - If the data and metadata fields are serialized as JSON, this should be set to true. Setting this to <code>true</code> will cause the projections framework to attempt to deserialize the data and metadata later.

- <code>byte[] **Data**</code> - The serialized data representing the event to be stored.

- <code>byte[] **Metadata**</code> - The serialized data representing metadata about the event to be stored.

##Appending to a stream in a single write

The <code>AppendToStreamAsync</code> and <code>AppendToStream</code> write events atomically to the end of a stream, working in an async and blocking manner respectively.

The parameters are:

- <code>string **stream**</code> - the name of the stream to which to append.

- <code>int **expectedVersion**</code> - the version at which we currently expect the stream to be in order that an optimistic concurrency check can be performed. This should either be a positive integer, or one of the constants <code>ExpectedVersion.NoStream</code>, <code>ExpectedVersion.EmptyStream</code>, or to disable the check, <code>ExpectedVersion.Any</code>. See [here](Optimistic-Concurrency-&-Idempotence) for a broader discussion of this.

- <code>IEnumerable&lt;EventData&gt; **events**</code> - the events to append. There is also an overload of each method which takes the events as a <code>params</code> array.

![Google analytics pixel](https://gaproxy-1.apphb.com/UA-40176181-1/Wiki/Writing-Events-NET-API)