# Use Cases

There are two major use cases for Client Certificates in HTTP:

* **Browser Authentication** -- authenticating the browser to the server in a traditional Web use case
* **Non-Browser Authentication** -- e.g,. authenticating a proxy to a peer in a hierarchy, or for server-to-server communication

# Issues with Client Certificates in HTTP/2

## Multiplexing

HTTP/2 is fully multiplexed, which means that TLS renegotiation "stops the world", affecting not only requests that require the client certificate, but also any other requests on the connection.

In the browser use case, this means that if a user has several windows open to the same site, or is otherwise making connections to the origin from multiple contexts (e.g., embedded assets), some may be blocked until client authentication takes place.

In the non-browser use case, this is typically not an issue, since client authentication is typically statically configured.


# Proposals

* [SPDY Credentials Frame](http://www.chromium.org/spdy/spdy-protocol/spdy-protocol-draft3#TOC-2.6.9-CREDENTIAL)
* [CATCH](https://tools.ietf.org/html/draft-thomson-httpbis-catch)
* [CANT](https://tools.ietf.org/html/draft-thomson-httpbis-cant)
* [Renegotiation Support](https://tools.ietf.org/html/draft-bishop-support-reneg)