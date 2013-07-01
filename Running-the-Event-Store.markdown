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

**Unless passed a database path, the Event Store will write to new database created in the system temporary files path each time it is started.**

The following command line parameters can be passed to <code>EventStore.SingleNode.exe</code> on either platform.

<table>
<tr>
	<th>Parameter</th>
	<th>Environment</th>
	<th>Json</th>
	<th>Description</th>
</tr>
<tr>
	<td><code>--help</code>, <code>-?</code></td>
	<td>na</td>
	<td>na</td>
	<td>Show command line parameter help.</td>
</tr>
<tr>
	<td><code>--version</code></td>
	<td>na</td>
	<td>na</td>
	<td>Show version.</td>
</tr>
<tr>
	<td><code>--log</code>, <code>--logsdir=VALUE</code></td>
	<td>LOGSDIR</td>
	<td>logsdir</td>
	<td>Path on which to keep log files.</td>
</tr>
<tr>
	<td><code>--cfg</code>, <code>--config=VALUE</code></td>
	<td>CONFIGS</td>
	<td>configs</td>
	<td>Configuration files.</td>
</tr>
<tr>
	<td><code>-i</code>, <code>--ip=VALUE</code></td>
	<td>IP</td>
	<td>ip</td>
	<td>The IP address to bind to.</td>
</tr>
<tr>
	<td><code>-st</code>, <code>--sec-tcp-port=VALUE</code></td>
	<td>SEC_TCP_PORT</td>
	<td>secureTcpPort</td>
	<td>The port to run the secure (SSL) TCP server on.</td>
</tr>
<tr>
	<td><code>-h</code>, <code>--http-port=VALUE</code></td>
	<td>HTTP_PORT</td>
	<td>httpPort</td>
	<td>The port to run the HTTP server on.</td>
</tr>
<tr>
	<td><code>-t</code>, <code>--tcp-port=VALUE</code></td>
	<td>TCP_PORT</td>
	<td>tcpPort</td>
	<td>The port to run the TCP server on.</td>
</tr>
<tr>
	<td><code>def</code>|<code>define=</code></td>
	<td>DEFINES</td>
	<td>defines</td>
	<td>Run-time conditionals.</td>
</tr>
<tr>
	<td><code>-h</code>, <code>--http-port=VALUE</code></td>
	<td>The port to run the HTTP server on.</td>
</tr>
<tr>
	<td><code>-s</code>, <code>--stats-period-sec=VALUE</code></td>
	<td>STATS_PERIOD_SEC</td>
	<td>statsPeriodSec</td>
	<td>The number of seconds between statistics gathers.</td>
</tr>
<tr>
	<td><code>-c</code>, <code>--chunkcache</code>, <code>--cached-chunks=VALUE</code></td>
	<td>CACHED_CHUNKS</td>
	<td>cachedChunks<td>
	<td>The number of chunks to cache in unmanaged memory.</td>
</tr>
<tr>
	<td><code>-c</code>, <code>--chunk-cache-size</code>, <code>--cached-chunks=VALUE</code></td>
	<td>CHUNKS_CACHE_SIZE</td>
	<td>chunksCacheSize<td>
	<td>The amount of unmanaged memory (in MB) to use for caching chunks.</td>
</tr>
<tr>
	<td><code>-d</code>, <code>--db=VALUE</code></td>
	<td>DB</TD>
	<td>db</TD>
	<td>The path the db should be loaded/saved to.</td>
</tr>
<tr>
	<td><code>--do-not-verify-db-hashes-on-startup</code>, <code>--skip-db-verify</code></td>
	<td>SKIP_DB_VERIFY</td>
	<td>skipDbVerify</td>
	<td>Bypasses the checking of file hashes of database during startup (allows for faster startup).</td>
</tr>
<tr>
	<td><code>--run-projections</code></td>
	<td>RUN_PROJECTIONS</td>
	<td>runProjections</td>
	<td>Enables the running of JavaScript projections (experimental).</td>
</tr>
<tr>
	<td><code>--projection-threads=VALUE</code></td>
	<td>PROJECTION_THREADS</td>
	<td>projectionThreads</td>
	<td>The number of threads to use for projections.</td>
</tr>
<tr>
	<td><code>--worker-threads=VALUE</code></td>
	<td>WORKER_THREADS</td>
	<td>workerThreads<td>
	<td>The number of threads in pool for worker services.</td>
</tr>
<tr>
	<td><code>--prefixes, --http-prefix=VALUE</code></td>
	<td>HTTP_PREFIXES</td>
	<td>httpPrefixes</td>
	<td>The prefixes that the http server should respond to.</td>
</tr>
<tr>
	<td><code>--pt, --prepare-timeout=VALUE</code></td>
	<td>PREPARE_TIMEOUT_MS</td>
	<td>prepareTimeoutMs</td>
	<td>The timeout in milliseconds of a prepare.</td>
</tr>
<tr>
	<td><code>--ct, --commit-timeout=VALUE</code></td>
	<td>COMMIT_TIMEOUT_MS</td>
	<td>commitTimeoutMs</td>
	<td>The timeout in milliseconds of a commit.</td>
</tr>
<tr>
	<td><code>certificate-store=VALUE</code></td>
	<td>CERTIFICATE_STORE</td>
	<td>certificateStore</td>
	<td>TThe name of certificate store to use.</td>
</tr>
<tr>
	<td><code>--certificate-name=VALUE</code></td>
	<td>CERTIFICATE_NAME</td>
	<td>certificateName</td>
	<td>The name of the certificate to use</td>
</tr>
<tr>
	<td><code>certificate-file=VALUE</code></td>
	<td>CERTIFICATE_FIL</td>
	<td>certificateFile</td>
	<td>The file of the certificate to use</td>
</tr>
<tr>
	<td><code>certificate-password=VALUE</code></td>
	<td>CERTIFICATE_PASSWORD</td>
	<td>certificatePassword</td>
	<td>The password to certificate in file.</td>
</tr>
</table>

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
