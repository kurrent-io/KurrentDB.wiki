###Optimistic Concurrency

Writing supports an optimistic concurrency check on the version of the stream to which events are to be written. The method of specifying what the expected version is depends whether writes are being made using the HTTP or .NET API.

In the .NET API, there are a number of constants which should be used to represent certain conditions:

- <code>ExpectedVersion.Any</code> - this disables the optimistic concurrency check.

- <code>ExpectedVersion.NoStream</code> - this specifies the expectation that target stream does not yet exist.

- <code>ExpectedVersion.EmptyStream</code> - this specifies the expectation that the target stream has been explicitly created, but does not yet have any user events written in it.

If the optimistic concurrency check fails during writing, a <code>WrongExpectedVersionException</code> will be thrown.

*Note: a feature is planned that will move the <code>$stream-created</code> and other system events to a separate stream. At that point, explicit stream creation is likely to be removed, and <code>ExpectedVersion.NoStream</code> and <code>ExpectedVersion.EmptyStream</code> will be equivalent.*

###Idempotence

If identical write operations are performed, they will be treated in a way which makes it idempotent. If a write is treated in this manner, it will be acknowledged as successful, but duplicate events will not be written. The idempotence check is based on the <code>EventId</code> and <code>stream</code>. It is possible to reuse an <code>EventId</code> across streams whilst maintaining idempotence.

The level of idempotence guarantee depends on whether or not the optimistic concurrency check is not disabled during writing (by passing <code>ExpectedVersion.Any</code> as the <code>expectedVersion</code> for the write).

####If an expected version is specified

The specified <code>expectedVersion</code> is compared to the <code>currentVersion</code> of the stream. This will yield one of three results:

- **<code>expectedVersion > currentVersion</code>** - a <code>WrongExpectedVersionException</code> will be thrown.

- **<code>expectedVersion == currentVersion</code>** - events will be written and acknowledged.

- **<code>expectedVersion < currentVersion</code>** - the <code>EventId</code> of each event in the stream starting from <code>expectedVersion</code> are compared to those in the write operation. This can yield one of three further results:

	- **All events have been committed already** - the write will be acknowledged as successful, but no duplicate events will be written.
	 
	- **None of the events were previously committed** - a <code>WrongExpectedVersionException</code> will be thrown.
	
	- **Some of the events were previously committed** - this is considered a bad request. If the write contains the same events as a previous request, either all or none of the events should have been previously committed. This currently surfaces as a <code>WrongExpectedVersionException</code>.

####If <code>ExpectedVersion.Any</code> is specified

*Idempotence is **not** guaranteed if <code>ExpectedVersion.Any</code> is used. The chance of a duplicate event being written is small, but it does exist.*

The idempotence check will yield one of three results:

- **All events have been committed already** - the write will be acknowledged as successful, but no duplicate events will be written.
 
- **None of the events were previously committed** - the events will be written and the write will be acknowledged.

- **Some of the events were previously committed** - this is considered a bad request. If the write contains the same events as a previous request, either all or none of the events should have been previously committed. This currently surfaces as a <code>WrongExpectedVersionException</code>.

![Google analytics pixel](https://gaproxy-1.apphb.com/UA-40176181-1/Wiki/Optimistic-Concurrency-Idempotence)