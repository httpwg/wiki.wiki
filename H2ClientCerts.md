# Use Cases

There are two major use cases for Client Certificates in HTTP:

* **Browser Authentication** -- authenticating the browser to the server in a traditional Web use case
* **Non-Browser Authentication** -- e.g,. authenticating a proxy to a peer in a hierarchy, or for server-to-server communication

# Issues with Client Certificates in HTTP/2

The primary concern with client authentication is when the need for client authentication is determined as a result of a request, which happens after the connection is established.  The authentication that occurs during connection establishment is generally well understood and is widely used in non-browser cases.

## Hop-by-hop Semantics

Client authentication is naturally hop-by-hop, since it is confined to a connection.  This means that intermediation causes authentication to be erased.  Gateways often use a proprietary header field to carry this information toward the origin server in cases where client authentication is used.  

Client authentication can be used for proxy authentication.  Otherwise, the issue is more complex for proxies.

## Multiplexing

HTTP/2 is fully multiplexed, which means that TLS renegotiation affects not only requests that require the client certificate, but also any other requests that might be outstanding on the connection.

In the browser use case, this means that if a user has several windows open to the same site, or is otherwise making connections to the origin from multiple contexts (e.g., embedded assets), correlating the request for a certificate to the correct request is impossible.

In the non-browser use case, this is typically not an issue, since client authentication is typically statically configured.  However, if a feature like this is used, a stack can still be unable to route a certificate request to the correct application context (or, in the case where multiple application share a stack, to the right application).

## Blocking

It has been suggested that the connection be frozen to permit renegotiation to complete.  This isn't required by TLS (application data for the previous epoch can still flow), but it would have the effect of stalling requests that share the connection, even if they would not otherwise be affected.

## Ambiguity About Authority

A request that appears on a connection prior to the client certificate is (at least in existing renegotiation-based solutions) considered to be retroactively authenticated by the renegotiation.  This causes some people concern, though the security of the protocol actually depends on continuity of control by a single entity ([see here](https://mailarchive.ietf.org/arch/msg/tls/4sfVXYS0dNnrvmfVvODufDy8dhU)).

What is potentially problematic with mid-session authentication is the effect that this has on application logic when principals change.  Applications could end up in a confused state if various security properties of the connection shift over time.

A TLS stack can mitigate the security risks arising from ambiguity by suppressing any indications that state has changed before confirming that the changes are valid; however some stacks could be unable to do so completely, especially where they interact with an application to retrieve things like keying material.


# Proposals

* [SPDY Credentials Frame](http://www.chromium.org/spdy/spdy-protocol/spdy-protocol-draft3#TOC-2.6.9-CREDENTIAL)
* [CANT](https://tools.ietf.org/html/draft-thomson-httpbis-cant)
* [Renegotiation Support](https://tools.ietf.org/html/draft-bishop-support-reneg)
* [HTTP/2 Client Certs for TLS 1.2 and 1.3](https://tools.ietf.org/html/draft-thomson-http2-client-certs)