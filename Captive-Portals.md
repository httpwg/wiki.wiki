_**We held a Bar BoF at IETF92, a BoF at IETF93, and have a [mailing list](https://www.ietf.org/mailman/listinfo/captive-portals) -- please join!**_

[Captive Portals](http://en.wikipedia.org/wiki/Captive_portal) are a perennial source of annoyance on the Internet. 

Current practice around them is fairly ad hoc; therefore, a first step at improving the situation would be to document current practice, with an eye towards encouraging alignment in behaviour.

Beyond that, there are a few interesting problems to solve, including:

* **False Positives** - some networks don't use a Web browser interface to log in; e.g., they [require a VPN to access the network](http://stackoverflow.com/questions/14606131/using-captive-network-assistant-on-macosx-to-connect-to-vpn). 
* **False Negatives** - because so many different heuristics are used, it's common for an OS or browser to think it's on an open network, [when in fact there is a captive portal](https://discussions.apple.com/thread/6251349).  Captive portals may also purposefully attempt to fool OS or users into thinking an open network is present.
* **Longevity** - often, it's necessary to [repeatedly log into a captive portal](https://community.aerohive.com/aerohive/topics/ios_7_captive_portal_issues). This could be because of limitations in the portal itself, or in the OS-side detection (some implementations don't send Cookies, for example).
* **Non-Internet Networks** - [some applications](http://forum.piratebox.cc/read.php?9,8879) and/or networks don't assume Internet access, but captive portal detection often conflates "network access" with "Internet access". This causes people to do strange workarounds.
* **Confusion** - badly deployed captive portals can confuse users as well as user agents (e.g., caches) about the identity of the site being accessed vs. the identity of the portal, e.g., when the portal cert doesn't match the requested site, or the wrong site icon gets cached.
* **DNS**/**DNSSEC** - most portals respond with forged DNS answers, this confuses DNS resolvers and  interoperates poorly with host-validating DNSSEC resolver/application.
* **TLS** - portals that attempt to intercept TLS sessions (HTTPS, IMAPS, or other) can cause certificate error messages on clients, encouraging bad practice to click through such errors.
* **Notifications** - some networks use the same mechanisms as captive portals to notify users of account status, network downtime, emergency alerts, etc.
* **Unexpected Configuration** - some captive portals rely upon DNS interception to direct users to the portal; however, not only does this cause authority and caching problems, it also doesn't work when the user has configured their own DNS server in preference to DHCP (e.g., 8.8.8.8).

Stakeholders in this discussion include:

* _Operating System vendors_ (desktop and mobile) - captive portal detection / handling is most often done here
* _Browser vendors_ - sometimes it happens here too
* _Captive Portal vendors_ 
* _Network operators_

### Observed Behaviors

* forcing user to maintain an open browser window.  This is a simple way to prevent stealing a user's connection (by an attacker sending a disassociate frame to the victim and duplicating the victim's MAC address).  This has negative side effect for non-split tunnel VPNs, or of course if the user accidentally shuts down their browser.  Note: this same technique was previously also used by EDUROAM, but EDUROAM has since switched to using 802.1x.
* expiring authorization, where the user needs to interact again with the portal after _NNN_ minutes.

### Reasons for Captive Portals
There are four high-level reasons for captive portals:

1. Lawyers (e.g., T&C's)
1. Credentials (e.g., credit card, room number)
1. Advertising (e.g., especially wanting a full-fledged web browser with cookies for Facebook 'like', display Flash video)
1. Assistance (e.g., intercepting HTTP to display "your Internet connection is down" or "your host has malware")
1. Placing users in specific VLANs (802.1x is not a solution at all cause not all of the equipment speaks that)

### References

* [Mozilla tracking page](https://wiki.mozilla.org/Necko/CaptivePortal) and [bug](https://bugzilla.mozilla.org/show_bug.cgi?id=562917)
* [Chrome docs](http://www.chromium.org/chromium-os/chromiumos-design-docs/network-portal-detection) and [recent bug](https://code.google.com/p/chromium/issues/detail?id=240237)
* [511 HTTP status code](http://tools.ietf.org/html/rfc6585#section-6) and [related Mozilla bug](https://bugzilla.mozilla.org/show_bug.cgi?id=728658)
* [Microsoft on how Vista handles network status](http://technet.microsoft.com/en-us/library/cc766017%28WS.10%29.aspx)
* [SuperUser on how Windows 7 handles network status](http://blog.superuser.com/2011/05/16/windows-7-network-awareness/)
* [Cisco doc on interaction between WISPr and iOS captive portal detection](https://supportforums.cisco.com/sites/default/files/captive-portal-ios7-public.pdf)
* [WISPr](http://en.wikipedia.org/wiki/WISPr) - related wifi spec
* [HotSpot 2.0](https://en.wikipedia.org/wiki/Hotspot_(Wi-Fi)#Hotspot_2.0) - newer wifi roaming spec from wifi alliance
* [Captive-Portal identification in DHCP / RA](http://tools.ietf.org/html/draft-wkumari-dhc-capport) - proposal to use a new DHCP option