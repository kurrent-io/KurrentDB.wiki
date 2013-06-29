#Reserved Names

The Event Store uses event streams and metadata to support features internally. For example there are metadata flags on streams and events.

All internal data used by the event store itself will be prefixed with a <code>$</code> character (for example <code>$maxCount</code> on a <code>$stream-created</code> event's metadata).

*You should not use names with a <code>$</code> prefix for event names, metadata keys, or stream names for purposes other than what is documented on this page. The Event Store will not stop you doing this, but you may run into issues in future.*

##Stream Metadata

The following names **can** be used as metadata keys when creating a stream, and have specific meaning to the Event Store:

- <code>$maxAge</code> - the maximum age in seconds that you wish to allow events to live in this stream. If there are events older than this, scavenging will feel free to delete them but it will always leave one event in the stream (the $stream-created). 

- <code>$maxCount</code> - this represents the maximum count of events you want in this stream. If scavenging runs and there are more than this, it will feel free to delete them. It will however always leave atleast one event in the stream (the created).

The Event Store will take use the most stringent of criteria between <code>$maxAge</code> and <code>$maxCount</code> - in other words it is an OR. If you set <code>$maxAge</code> to 10 and <code>$maxCount</code> to 50000 it will allow up to 50000 events in a 10 second period anything after that will appear to be deleted. However items are not actually deleted until the next scavenge process is run.

##Event Types

The following names **must not** be used as event types:

- <code>$stream-created</code> - this is created whenever a stream is created. 

##Event Metadata

The following names **can** be used as metadata keys for for events, but are reserved for future use within the Event Store for the purposes documented here:

- <code>$CorrelationId</code> - the application level correlation ID associated with this message.

- <code>$CausationId</code> - the application level causation ID associated with this message.

##Stream Names

The following names **must not** be used as stream names, as they are reserved for use by the Event Store.

- <code>$projections-[name]</code> - this is where the code of a projection is stored

- <code>$projections-[name]-state</code> - this is where the state of a projection is stored

- <code>$projections-[name]-checkpoint</code> - this is where the checkpoint of a projection is stored

- <code>$log</code> - reserved, log messages from the system will appear here

- <code>$errors</code> - reserved, error messages from the system will appear here

- <code>$stats-[endpoint]</code> - reserved, statistics of the system will appear here

- <code>$$[name] - reserved for the stream metadata associated to stream of name

![Google analytics pixel](https://gaproxy-1.apphb.com/UA-40176181-1/Wiki/Reserved-Names)