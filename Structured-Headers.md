*This page tracks adoption and implementation of [Structured Headers](https://httpwg.org/http-extensions/draft-ietf-httpbis-header-structure.html). Please add yours below.*

## Implementations

*Note also the [test suite](https://github.com/httpwg/structured-header-tests)*

* [Chrome](https://cs.chromium.org/chromium/src/content/browser/web_package/signed_exchange_signature_header_field.cc?l=33) has a partial implementation as part of its Web Packaging work
* [Cowlib's cow_http_struct_hd](https://github.com/ninenines/cowlib/blob/master/src/cow_http_struct_hd.erl) - Erlang
* [structured-header](https://evertpot.com/structured-header-parser/) - JavaScript
* [structured-headers](https://github.com/gapple/structured-headers) - PHP
* [shhh](https://github.com/mnot/shhh) - Python
* [http-structured-headers](https://github.com/phluid61/http-structured-headers) - Ruby
* [http-structured-headers](https://github.com/phluid61/http-structured-headers) - Ruby
* [structured-fields](https://github.com/reschke/structured-fields) - Java

## Adopting Headers

* [Signature](https://wicg.github.io/webpackage/draft-yasskin-http-origin-signed-responses.html#signature-header)
* [Accept-Signature](https://wicg.github.io/webpackage/draft-yasskin-http-origin-signed-responses.html#accept-signature)
* [Sec-Metadata](https://github.com/mikewest/sec-metadata)