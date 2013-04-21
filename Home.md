#Event Store - Documentation

This wiki contains the documentation for the open source version of the Event Store. Documentation is still a work-in-progress, and pull requests are accepted gratefully! Currently our blog has a lot more information on features which are not yet well documented here - a list of posts is below.

Binaries for the open source version, and information on the commercial versions (which add failover clustering) are available at the Event Store website ([http://www.geteventstore.com](http://www.geteventstore.com)). Our discussion forum is hosted on [Google Groups](https://groups.google.com/forum/?fromgroups#!forum/event-store).

The latest build of the .NET Client API is available as a package named [EventStore.Client](http://nuget.org/packages/EventStore.Client) on NuGet. This is often more up-to-date than the version bundled with the server (which things like the test client utility use). *Note: the Event Store server is versioned separately from the .NET Client API (and any others)*.

##Contents

###Introduction

- [Event Sourcing Basics](wiki/Event-Sourcing-Basics)
- [Running the Event Store](wiki/Running-the-Event-Store)
	- [Windows / .NET](wiki/Running-the-Event-Store#on-windows-and-net)
	- [Linux / Mono](wiki/Running-the-Event-Store#on-linux-and-mono)
- [Architectural Overview](wiki/Architectural-Overview)

###Cross-API Concepts

- [Reserved Names](wiki/Reserved-Names)
- [Optimistic Concurrency & Idempotence](wiki/Optimistic-Concurrency-&-Idempotence)
- [Client Error Handling](wiki/Client-Error-Handling)
- [Which API to Use?] (wiki/WhichAPI)

###HTTP API

- [Overview](wiki/HTTP-Overview)
- [Creating a stream](wiki/Creating-a-Stream-%28HTTP%29)
- [Writing to a stream](wiki/Writing-to-a-Stream-%28HTTP%29)
- [Reading streams] (wiki/Reading-Streams-%28HTTP%29)
- [Deleting a stream](wiki/Deleting-a-Stream-%28HTTP%29)
- [Architecture Setup] (wiki/Architecture-Setup-%28HTTP%29)
- [Setting up SSL in Linux] (wiki/Setting-Up-SSL-In-Linux)
- [Setting up SSL in Windows] (wiki/Setting-Up-SSL-In-Windows)
- [Setting up Varnish in Linux] (wiki/Setting-Up-Varnish-In-Linux)

###.NET API

- [Overview](wiki/Overview-%28.NET-API%29)
- Creating a stream
- [Writing to a stream](wiki/Writing-Events-%28.NET-API%29)
- [Reading streams](wiki/Reading-Streams-%28.NET-API%29)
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

##Related Blog Posts

The following blog posts talk about the Event Store and may be useful for features that aren't yet documented here. If you know of any others, please let us know!

###Getting Started Series

- [Part 1 - Introduction](http://geteventstore.com/blog/20130220/getting-started-part-1-introduction/)
- [Part 2 - Implementing the CommonDomain repository interface](http://geteventstore.com/blog/20130220/getting-started-part-2-implementing-the-commondomain-repository-interface/)
- [Part 3 - Subscriptions](http://geteventstore.com/blog/20130306/getting-started-part-3-subscriptions/)

###Projections Series

- [Part 1 - Projections Theory](http://geteventstore.com/blog/20130212/projections-1-theory/)
- [Part 2 - A Simple SEP Projection](http://geteventstore.com/blog/20130213/projections-2-a-simple-sep-projection/)
- [Part 3 - Using State](http://geteventstore.com/blog/20130215/projections-3-using-state/)
- [Intermission - A Case Study](http://geteventstore.com/blog/20130217/projections-intermission/)
- [Part 4 - Event Matching](http://geteventstore.com/blog/20130218/projections-4-event-matching/)
- [Part 5 - Indexing](http://geteventstore.com/blog/20130218/projections-5-indexing/)
- [Part 6 - An Indexing Use Case](http://geteventstore.com/blog/20130227/projections-6-an-indexing-use-case/)
- [Part 7 - Multiple Streams](http://geteventstore.com/blog/20130309/projections-7-multiple-streams/)
- [Part 8 - Internal Indexing](http://geteventstore.com/blog/20130309/projections-8-internal-indexing/)

There is also a [video of Greg Young's "In The Brain" session](http://skillsmatter.com/podcast/design-architecture/event-store-as-a-read-model) recorded at SkillsMatter in London about using projections for Complex Event Processing.

###Other Posts

- [Ensuring Writes](http://geteventstore.com/blog/20130301/ensuring-writes-multi-node-replication/) - describes how writing works in our commercial highly available product.
- [The Cost of Creating a Stream](http://geteventstore.com/blog/20130210/the-cost-of-creating-a-stream/)
- [Various Hash Implementations (BSD Licensed!)](http://geteventstore.com/blog/20120921/a-useful-piece-of-code-1/)

![Google analytics pixel](https://gaproxy-1.apphb.com/UA-40176181-1/Wiki/Home/)