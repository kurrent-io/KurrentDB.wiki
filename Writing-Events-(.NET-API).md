#Writing Events (.NET API)

The client API can be used to write one or more events to a stream atomically. This can be done either by appending the events to the stream in one operation, or by starting a transaction on the stream, writing events in one or more operations in that transaction, and then committing the transaction.

An optimistic concurrency check can be made during the write by specifying the version at which the stream is expected to be currently. Identical write operations are idempotent if the optimistic concurrency check is not disabled.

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

- <code>int **expectedVersion**</code> - the version at which we currently expect the stream to be. See the section below on optimistic concurrency. 

- <code>IEnumerable&lt;EventData&gt; **events**</code> - the events to append. There is also an overload of each method which takes the events as a <code>params</code> array.

###Optimistic Concurrency

Writing supports an optimistic concurrency check on the version of the stream to which events are to be appended. The expected version is specified using the <code>expectedVersion</code> parameter when appending to a stream. There are a number of constants which should be used to represent certain conditions:

- <code>ExpectedVersion.Any</code> - this disables the optimistic concurrency check.

- <code>ExpectedVersion.NoStream</code> - this specifies the expectation that target stream does not yet exist.

- <code>ExpectedVersion.EmptyStream</code> - this specifies the expectation that the target stream has been explicitly created, but does not yet have any user events written in it.

If the optimistic concurrency check fails during writing, a <code>WrongExpectedVersionException</code> will be thrown.

*Note: a feature is planned that will move the <code>$stream-created</code> and other system events to a separate stream. At that point, explicit stream creation is likely to be removed, and <code>ExpectedVersion.NoStream</code> and <code>ExpectedVersion.EmptyStream</code> will be equivalent.*

###Idempotency

If identical write operations are performed, they will be treated in a way which makes it idempotent. If a write is treated in this manner, it will be acknowledged as successful, but duplicate events will not be written. The idempotency check is based on the <code>EventID</code> and <code>stream</code>. It is possible to reuse an <code>EventID</code> across streams whilst maintaining idempotency.

The level of idempotency guarantee depends on whether or not the optimistic concurrency check is not disabled during writing (by passing <code>ExpectedVersion.Any</code> as the <code>expectedVersion</code> for the write).

####If an expected version is specified

The specified <code>expectedVersion</code> is compared to the <code>currentVersion</code> of the stream. This will yield one of three results:

- **<code>expectedVersion > currentVersion</code>** - a <code>WrongExpectedVersionException</code> will be thrown.

- **<code>expectedVersion == currentVersion</code>** - events will be written and acknowledged.

- **<code>expectedVersion < currentVersion</code>** - the <code>EventID</code> of each event in the stream starting from <code>expectedVersion</code> are compared to those in the write operation. This can yield one of three further results:

	- **All events have been committed already** - the write will be acknowledged as successful, but no duplicate events will be written.
	 
	- **None of the events were previously committed** - a <code>WrongExpectedVersionException</code> will be thrown.
	
	- **Some of the events were previously committed** - this is considered a bad request. If the write contains the same events as a previous request, either all or none of the events should have been previously committed. This currently surfaces as a <code>WrongExpectedVersionException</code>.

####If <code>ExpectedVersion.Any</code> is specified

*Idempotency is **not** guaranteed if <code>ExpectedVersion.Any</code> is used. The chance of a duplicate event being written is small, but it does exist.*

The idempotency check will yield one of three results:

- **All events have been committed already** - the write will be acknowledged as successful, but no duplicate events will be written.
 
- **None of the events were previously committed** - the events will be written and the write will be acknowledged.

- **Some of the events were previously committed** - this is considered a bad request. If the write contains the same events as a previous request, either all or none of the events should have been previously committed. This currently surfaces as a <code>WrongExpectedVersionException</code>.