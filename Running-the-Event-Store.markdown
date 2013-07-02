#Running Event Store

The Event Store runs as a server, to which many clients can connect either over HTTP or using one of the client APIs which operate using TCP. The open source version can run a single server node, whereas the commercial version can operate a highly available cluster of servers.

##Running the Open Source version

###tl;dr version

A typical command line for starting the Event Store is:

On Windows and .NET (from an account with permission to listen for HTTP traffic):

<pre>c:\EventStore> EventStore.SingleNode.exe --db .\ESData --run-projections</pre>

On Linux and Mono:

<pre>$ mono-sgen EventStore.SingleNode.exe --db ./ESData --run-projections</pre>

###Longer version

The open source version of Event Store is distributed as a console application. There are separate distributions for Windows on .NET and Linux on Mono.

*Important Note: As of major version 1, projections are experimental, and whilst they are mostly complete, backwards compatibility in the API is not guaranteed. Consequently, projections are disabled by default in version 1 builds. In order to enable them, ensure you start the Event Store with the <code>--run-projections</code> command line argument. This is necessary to run the built-in chat room sample.*

The executable for the open source version of Event Store is <code>EventStore.SingleNode.exe</code>.

**Unless passed a database path, the Event Store will write to new database created in the system temporary files path each time it is started.** for more on [Command Line Arguments](wiki/Command-Line-Arguments)



##Platform Specifics

###On Windows and .NET

The Event Store has an HTTP interface - consequently the identity under which you want to run the Event Store must be configured have permission to listen to incoming HTTP requests, as detailed [here](http://msdn.microsoft.com/en-us/library/ms733768.aspx).

In order to configure an account with permission to listen for incoming HTTP
requests, you can execute the following in PowerShell or CMD running as
administrator (replace `DOMAIN\username` with the actual account, and the port number if not running on the default of 2113)

```
netsh http add urlacl url=http://+:2113/ user=DOMAIN\username
```

Also but the port may need to be opened on the machine or corporate firewall to allow access to the service.

###On Linux and Mono

Event Store runs well only on our patched version of Mono. See the build instructions for further information on this.

![Google analytics pixel](https://gaproxy-1.apphb.com/UA-40176181-1/Wiki/Running-the-Event-Store/)
