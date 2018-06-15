&nbsp;

&nbsp;

&nbsp;

# DOCS HAVE MOVED

**This wiki is no longer maintained and should not be used. Read the Event Store docs at [docs.geteventstore.com](http://docs.geteventstore.com).**

The latest version of the page you are currently viewing is [available here](https://eventstore.org/docs/dotnet-api/index.html).

&nbsp;

&nbsp;

&nbsp;

#.NET Client API - Overview

The .NET Client API communicates with the Event Store using over TCP, using length-prefixed serialized protocol buffers. The API allows for reading and writing operations, as well as for subscriptions to individual event streams or all events written.

##EventStoreConnection

The EventStoreConnection class is responsible for maintaining a full-duplex connection between the client and the event store server. EventStoreConnection is thread-safe, and it is recommended that only one instance per application is created.

All operations are handled fully asynchronously, returning either a Task or a Task\<T\>. There are versions of each of these methods which can be used in a synchronous manner, however they simply call .Wait() on the asynchronous version.

To get maximum performance from the connection, it is recommended that it be used asynchronously.

###Creating a connection

A new connection can be created using the following static methods on the EventStoreConnection class:

- <code>public static EventStoreConnection Create()</code>
- <code>public static EventStoreConnection Create(ConnectionSettings settings)</code>

Before use, the instance must be connected to a server using one of:

- <code>public void Connect(IPEndPoint tcpEndPoint)</code>
- <code>public Task ConnectAsync(IPEndPoint tcpEndPoint)</code>

In both cases, an IPEndPoint is passed as a parameter in order to specify the IP address and port of the server.

###ConnectionSettings

The settings for the EventStoreConnection are specified via a builder.

<table>
<tr>
<th>Builder Method</th>
<th>Description</th>
<tr>
<td><code>.DoNotLog</code></td>
<td>Configures the connection not to output log messages. This is the default.</td>
</tr><tr>
<td><code>.UseCustomLogger(ILogger logger)</code></td>
<td>Configures the connection to output log messages to the given instance of <code>ILogger</code>.</td>
</tr><tr>
<td><code>.UseConsoleLogger()</code></td>
<td>Configures the connection to output log messages to the console.</td>
</tr><tr>
<td><code>.UseDebugLogger()</code></td>
<td>Configures the connection to output log messages to the listeners configured on <code>System.Diagnostics.Debug</code>.</td>
</tr><tr>
<td><code>.EnableVerboseLogging()</code></td>
<td>Turns on verbose <see cref="EventStoreConnection"/> internal logging. Mostly useful for debugging the EventStoreConnection.</td>
</tr><tr>
<td><code>.DisableVerboseLogging()</code></td>
<td>Turns off verbose <see cref="EventStoreConnection"/> internal logic logging.</td>
</tr><tr>
<td><code>.LimitOperationsQueueTo(int limit)</code></td>
<td>Sets the limit for number of queued operations</td>
</tr><tr>
<td><code>.LimitConcurrentOperationsTo(int limit)</code></td>
<td>Limits the number of concurrent operations that this connection can have</td>
</tr><tr>
<td><code>.LimitAttemptsForOperationTo(int limit)</code></td>
<td>Limits the number of operation attempts. This limit includes the initial attempt.</td>
</tr><tr>
<td><code>.LimitRetriesForOperationTo(int limit)</code></td>
<td>Limits the number of operation retries.</td>
</tr><tr>
<td><code>.KeepRetrying()</code></td>
<td>Allows infinite operation retry attempts</td>
</tr><tr>
<td><code>.LimitReconnectionsTo(int limit)</code></td>
<td>Limits the number of reconnections this connection can try to make.</td>
</tr><tr>
<td><code>.KeepReconnecting()</code></td>
<td>Allows infinite reconnection attempts.</td>
</tr><tr>
<td><code>.EnableOperationsForwarding()</code></td>
<td>Enables the forwarding of operations in the Event Store (only affects cluster version)</td>
</tr><tr>
<td><code>.DisableOperationsForwarding()</code></td>
<td>Disables the forwarding operations in the Event Store (only affects cluster version)</td>
</tr><tr>
<td><code>.SetReconnectionDelayTo(TimeSpan reconnectionDelay)</code></td>
<td>Sets the delay between reconnection attempts</td>
</tr><tr>
<td><code>.SetOperationTimeoutTo(TimeSpan operationTimeout) </td>
<td>Sets the operation timeout duration</td>
</tr><tr>
<td><code>.SetTimeoutCheckPeriodTo(TimeSpan timeoutCheckPeriod)</code></td>
<td>Sets how often timeouts should be checked for.</td>
</tr><tr>
<td><code>.OnErrorOccurred(Action<EventStoreConnection, Exception> handler)</code></td>
<td>Sets callback for internal connection errors.</td>
</tr><tr>
<td><code>.OnClosed(Action<EventStoreConnection, string> handler)</code></td>
<td>Sets callback for when connection is closed.</td>
</tr><tr>
<td><code>.OnConnected(Action<EventStoreConnection> handler)</code></td>
<td>Sets callback for when connection is established.</td>
</tr><tr>
<td><code>.OnDisconnected(Action<EventStoreConnection> handler)</code></td>
<td>Sets callback for when connection is disconnected.</td>
</tr><tr>
<td><code>.OnReconnecting(Action<EventStoreConnection> handler)</code></td>
<td>Sets callback for when reconnection attempt is made.</td>
</tr></table>

![Google analytics pixel](https://gaproxy-1.apphb.com/UA-40176181-1/Wiki/Overview-NET-API)