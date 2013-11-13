# What is it?

This project is intended to develop tethering tools over iPhone without jailbreaking. It is forked from https://code.google.com/p/iphone-socks-proxy/. Current focus is to make this tool up-to-date, support new iOS and add some new features.

So far I added three new ones:

1. Naive update on GUI which supports 4 inch iPhone 5s.

2. Add modified version of forwarding DNS server from TOR project. This local DNS server connects to remote DNS over TCP. It can also pass through socks5 proxy. This comes in handy for use case where you use portable WI-FI router to share your un-jailbreak iPhone connection with multiple devices.

3. **[Updated on Nov 10, 2013]** To use SSH by socksify tsocks, I applied a patch for Mac port version tsocks. See my repo https://github.com/rickyzhang82/tsocks_dnsdirect.

Planned new features under development:

1. Http proxy.

2. Refactor GUI to be more user friendly.

-----------

[Configuration](https://github.com/rickyzhang82/tethering/wiki/Configuration)

[Outstanding issues & Workaround](https://github.com/rickyzhang82/tethering/wiki/Outstanding-issues-&-Workaround)

