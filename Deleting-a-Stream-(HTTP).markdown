To delete a stream over the Atom interface is quite simple. Simply DELETE the resource. This process can be seen in the following curl commands and should be available from any environment.

It is important to notice that as of now a deleted stream cannot be recreated. This is due to issues that can arise with HTTP caching. If you want to "delete but reuse" a stream. Just soft delete it by putting an application level "deleted" event into the stream. We have been looking at supporting internally these types of soft deletes so events prior to the soft delete can be eligible for scavenging and the stream later recreated. This will likely be implemented in 2.1

Example:
We can create a stream.

```http
ouro@ouroboros:~$ curl -i -d @/home/ouro/Downloads/simpleevent.txt "http://127.0.0.1:2113/streams/astream" -H "Content-Type:application/json"
HTTP/1.1 201 Created
Access-Control-Allow-Methods: DELETE, GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
Access-Control-Allow-Origin: *
Location: http://127.0.0.1:2113/streams/astream/1
Content-Type: ; charset: utf-8
Server: Mono-HTTPAPI/1.0
Date: Tue, 02 Apr 2013 15:29:52 GMT
Content-Length: 0
Keep-Alive: timeout=15,max=100
```

Then delete the stream with a HTTP DELETE to the stream resource.

```http
greg@ouroboros:~/src/EventStore.wiki$ curl -v -X DELETE http://127.0.0.1:2113/streams/astream
DELETE /streams/astream HTTP/1.1
User-Agent: curl/7.22.0 (x86_64-pc-linux-gnu) libcurl/7.22.0 OpenSSL/1.0.1 zlib/1.2.3.4 libidn/1.23 librtmp/2.3
Host: 127.0.0.1:2113
Accept: */*
 
HTTP/1.1 204 Stream deleted
Access-Control-Allow-Methods: DELETE, GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
Access-Control-Allow-Origin: *
Content-Type: ; charset: utf-8
Server: Mono-HTTPAPI/1.0
Date: Wed, 03 Apr 2013 13:42:27 GMT
Content-Length: 0
Keep-Alive: timeout=15,max=100

```

Deleting an already deleted stream results in a 400 error.
```http
ouro@ouroboros:$ curl -v -X DELETE http://127.0.0.1:2113/streams/astream
DELETE /streams/astream HTTP/1.1
User-Agent: curl/7.22.0 (x86_64-pc-linux-gnu) libcurl/7.22.0 OpenSSL/1.0.1 zlib/1.2.3.4 libidn/1.23 librtmp/2.3
Host: 127.0.0.1:2113
Accept: */*
 
HTTP/1.1 400 Error code : StreamDeleted. Reason : Stream is deleted.
Access-Control-Allow-Methods: DELETE, GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
Access-Control-Allow-Origin: *
Content-Type: ; charset: utf-8
Server: Mono-HTTPAPI/1.0
Date: Wed, 03 Apr 2013 13:45:22 GMT
Content-Length: 0
Connection: close

```

If you try to GET a deleted stream you will now receive a status code of 410 DELETED.

```http

ouro@ouroboros$ curl -v http://127.0.0.1:2113/streams/astream
GET /streams/astream HTTP/1.1
User-Agent: curl/7.22.0 (x86_64-pc-linux-gnu) libcurl/7.22.0 OpenSSL/1.0.1 zlib/1.2.3.4 libidn/1.23 librtmp/2.3
Host: 127.0.0.1:2113
Accept: */*
 
HTTP/1.1 410 Deleted
Access-Control-Allow-Methods: DELETE, GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, X-Requested-With, X-PINGOTHER
Access-Control-Allow-Origin: *
Content-Type: ; charset: utf-8
Server: Mono-HTTPAPI/1.0
Date: Wed, 03 Apr 2013 13:44:11 GMT
Content-Length: 0
Keep-Alive: timeout=15,max=100
 
```
