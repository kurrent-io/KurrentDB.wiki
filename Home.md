#Event Store - Documentation

This wiki contains the documentation for the open source version of the Event Store.

Binaries for the open source version, and information on the commercial versions (which add failover clustering) are available at the Event Store website ([http://www.geteventstore.com](http://www.geteventstore.com)).

The .NET Client API is also available as a package named [EventStore.Client](http://nuget.org/packages/EventStore.Client) on NuGet.

##Contents

###Introduction

- [What is an Event Store?](wiki/What-is-an-Event-Store%3F)
- [Running the Event Store](wiki/Running-the-Event-Store)
	- [Windows / .NET](wiki/Running-the-Event-Store#on-windows-and-net)
	- [Linux / Mono](wiki/Running-the-Event-Store#on-linux-and-mono)
- [Architectural Overview](wiki/Architectural-Overview)

###Cross-API Concepts

- [Reserved Names](wiki/Reserved-Names)
- [Client Error Handling](wiki/Client-Error-Handling)

###HTTP API

- [Overview](wiki/HTTP-Overview)
- Reading streams
- Consuming Atom feeds
- <a href="Creating-a-Stream-(HTTP)">Creating a stream</a>
- Writing to a stream
- Deleting a stream

###.NET API

- [Overview](wiki/Overview-%28.NET-API%29)
- [Reading streams](wiki/Reading-Streams-%28.NET-API%29)
- Creating a stream
- [Writing to a stream](wiki/Writing-Events-%28.NET-API%29)
- Deleting a stream
- Subscriptions
- Implementing a repository

###Projections

- Overview
- Theory
- Selecting and matching events
- Using state
- Indexing

###Miscellaneous

- Implementing a Client API