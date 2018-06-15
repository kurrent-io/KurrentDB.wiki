&nbsp;

&nbsp;

&nbsp;

# DOCS HAVE MOVED

**This wiki is no longer maintained and should not be used. Read the Event Store docs at [docs.geteventstore.com](http://docs.geteventstore.com).**

The latest version of the page you are currently viewing is [available here](https://eventstore.org/docs/server/metadata-and-reserved-names/index.html).

&nbsp;

&nbsp;

&nbsp;

The Event Store uses event streams and metadata to support features internally. For example there are metadata flags on streams and events.

All internal data used by the event store itself will be prefixed with a <code>$</code> character (for example <code>$maxCount</code> on a stream's metadata).

*You should not use names with a <code>$</code> prefix for event names, metadata keys, or stream names for purposes other than what is documented. The Event Store will not stop you doing this, but you may run into issues in future.*

##Stream Metadata

The following names **can** be used as metadata keys when creating a stream, and have specific meaning to the Event Store:

- <code>$maxAge</code> - the maximum age in seconds that you wish to allow events to live in this stream. If there are events older than this, scavenging will feel free to delete them. 

- <code>$maxCount</code> - this represents the maximum count of events you want in this stream. If scavenging runs and there are more than this, it will feel free to delete them. 

The Event Store uses the most stringent of criteria between <code>$maxAge</code> and <code>$maxCount</code> - in other words it is an OR. If you set <code>$maxAge</code> to 10 and <code>$maxCount</code> to 50000 it will allow up to 50000 events in a 10 second period anything after that will appear to be deleted. However items are not actually deleted until the next scavenge process is run.

- <code>$cacheControl</code> - this represents the time in second that the head node of the stream should be marked as cacheable for. If  for instance you had slowly changing data and lots of subscribers over atom you might want to set this to 5 seconds as the head is generally not cacheable. This will allow intermediaries to handle some of the workload instead of it coming back to the Event Store.

##Event Types

The following names **must not** be used as event types:

//TODO put all internal events 

##Event Metadata

The following names **can** be used as metadata keys for for events.

- <code>$correlationId</code> - the application level correlation ID associated with this message.

- <code>$causationId</code> - the application level causation ID associated with this message.

Projections will honor both the correlationId and causationId patterns for any events it produces internally (linkTo/emit/etc).

![Google analytics pixel](https://gaproxy-1.apphb.com/UA-40176181-1/Wiki/Reserved-Names)