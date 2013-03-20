#Running Event Store

The Event Store runs as a server, to which many clients can connect either over HTTP or using one of the client APIs which operate using TCP. The open source version can run a single server node, whereas the commercial version can operate a highly available cluster of servers.

##Running the Open Source version

The open source version of Event Store is distributed as a console application. There are separate distributions for Windows on .NET and Linux on Mono.

*Important Note: As of major version 1, projections are experimental, and whilst they are mostly complete, backwards compatibility in the API is not guaranteed. Consequently, projections are **disabled** by default in version 1 builds. In order to enable them, ensure you start the Event Store with the <code>--run-projections</code> command line argument. This is necessary to run the built-in chat room sample.*

The executable for the open source version of Event Store is <code>EventStore.SingleNode.exe</code>.

###On Windows and .NET

###On Linux and Mono

*Important Note: Event Store runs well only on our patched version of Mono. See the build instructions here for further information on this.*