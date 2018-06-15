&nbsp;

&nbsp;

&nbsp;

# DOCS HAVE MOVED

**This wiki is no longer maintained and should not be used. Read the Event Store docs at [docs.geteventstore.com](http://docs.geteventstore.com).**

The latest version of the page you are currently viewing is [available here](https://eventstore.org/docs/http-api/optional-http-headers/trusted-intermediary/index.html).

&nbsp;

&nbsp;

&nbsp;

The trusted intermediary header is related to supporting a common security architecture. There are thousands of possible methods of handling authentication in the world today and it is impossible for us to support them all. The general idea behind the header is that you can configure a trusted intermediary to handle the authentication instead of the Event Store.

A sample configuration of this might be to enable OAuth2. First configure the Event Store to run on the local loopback. Next configure nginx to handle OAuth2 authentication. After authenticating the user, nginx would rewrite the request and forward it to the loopback to the Event Store that would actually serve the request.

ES-TrustedAuth: "root; admin, other"

The header has the form of "{user}; group, group1". This information will then be used with the internal Event Store ACLs to handle security. 

It is important to note that this feature is <B>DISABLED</B> by default. You must specifically opt into this feature by running the Event Store with the Enable Trusted Intermediary command/config option.

![Google analytics pixel](https://gaproxy-1.apphb.com/UA-40176181-1/Wiki/HTTP-Trusted-Intermediary-Header)