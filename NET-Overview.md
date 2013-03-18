#.NET Client API - Overview

The .NET Client API communicates with the Event Store using over TCP, using length-prefixed serialized protocol buffers. The API allows for reading and writing operations, as well as for subscriptions to individual event streams or all events written.

##EventStoreConnection

The EventStoreConnection class is responsible for maintaining a full-duplex connection between the client and the event store server. EventStoreConnection is thread-safe, and it is recommended that only one instance per application is created.

All operations are handled fully asynchronously, returning either a Task or a Task<T>. There are versions of each of these methods which can be used in a synchronous manner, however they simply call .Wait() on the asynchronous version.

To get maximum performance from the connection, it is recommended that it be used asynchronously.


