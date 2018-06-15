&nbsp;

&nbsp;

&nbsp;

# DOCS HAVE MOVED

**This wiki is no longer maintained and should not be used. Read the Event Store docs at [docs.geteventstore.com](http://docs.geteventstore.com).**

The latest version of the page you are currently viewing is [available here](https://eventstore.org/docs/http-api/creating-a-stream/index.html).

&nbsp;

&nbsp;

&nbsp;

*NOTE: As of Event Store 2.0.0, there is no explicit stream creation operation, as there is no longer a `$StreamCreated` as the first event in every stream.*

To set stream metadata (for example, an access control list or a maximum age or count of events), use the operations described [here (Stream Metadata)](https://github.com/EventStore/EventStore/wiki/Stream-Metadata-%28HTTP%29), and then post to the stream using the operations described [here (Writing to a Stream)](https://github.com/EventStore/EventStore/wiki/Writing-to-a-Stream-%28HTTP%29).

![Google analytics pixel](https://gaproxy-1.apphb.com/UA-40176181-1/Wiki/Creating-A-Stream-HTTP)