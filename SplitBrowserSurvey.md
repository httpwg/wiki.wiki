_This page is a survey of "split browsers" - i.e., browsers that connect through pre-configured network services, usually to improve performance or reduce data transfer._

Interesting questions to answer, if possible:
* Does the split browser MITM TLS connections?
* Is it selective about when it splits -- e.g., just on mobile networks, just when bandwidth is limited?
* What documentation is there about privacy/security?


## [Opera Mini](http://www.opera.com/mobile/mini/iphone)

Browser is on Opera's machines; proprietary protocol between the handset and those machines. TLS is therefore terminated on Opera's machines; a separate form of encryption is used to the handset.

* Opera is #1 mobile browser in **Indonesia**, with a [32.5% market share](http://gs.statcounter.com/#mobile_browser-ID-monthly-201310-201410) -- although falling rapidly.

## [Opera Turbo](http://www.opera.com/turbo)

Split browser technology; used by Opera Mobile, Opera Browser (opt in), etc.

"When you enable Opera Turbo, the pages you request are passed through one of Opera's data-saving servers." " If you browse a secure site, like your bank or email, Opera Turbo stays out of the way. Your sensitive data is sent directly between your device and the secure site."

## [UCBrowser](http://www.ucweb.com/ucbrowser/)

Split browser; does not appear to MITM TLS.

* #1 desktop, mobile **or** tablet browser in **India**, with a [26.5% market share](http://gs.statcounter.com/#desktop+mobile+tablet-browser-IN-monthly-201410-201410-bar). Leads mobile there with a [37.5% market share](http://gs.statcounter.com/#mobile_browser-IN-monthly-201410-201410-bar).
* #1 mobile browser in **China**, neck-and-neck with Android with a [36% market share](http://gs.statcounter.com/#mobile_browser-CN-monthly-201310-201410).

## Google Chrome (Mobile)

Split browser; uses [Google Data Compression Proxy](https://developer.chrome.com/multidevice/data-compression). Documentation claims not to MITM TLS.

Currently, the user needs to opt in through configuration. Usage statistics are therefore difficult to gather.


## [Amazon Silk](http://en.wikipedia.org/wiki/Amazon_Silk)

Split browser; said to use SPDY to talk to Amazon cloud services.


## [QQ Browser]()

Appears to be a split browser, based upon third-party statements.

Number 4 mobile browser in China, with a nearly [9% market share](http://gs.statcounter.com/#mobile_browser-CN-monthly-201410-201410-bar).

## [Yandex Browser](http://browser.yandex.com/mobile/)

Split browser; "[Turbo Mode](http://help.yandex.com/mbrowser-android/tablet/turbo.xml)" uses Yandex servers for recompression, etc.

## [Mozilla Janus](https://wiki.mozilla.org/Mobile/Janus)

Split browser project at Mozilla; still in planning phase (?).

----

# Other Info about Split-Browsers

* [Interesting attack using split browsers](http://arstechnica.com/security/2012/11/hack-could-let-browsers-use-cloud-to-carry-out-big-attacks-on-the-cheap/) - using them for more general computing a la map reduce

