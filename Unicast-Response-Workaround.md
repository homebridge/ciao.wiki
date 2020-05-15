`ciao` faces the following issue:  

Most of the time `ciao` will run besides an already existing mdns stack, lime `mDNSResponder` on macOS or `avahi` on most Linux distributions. Meaning that there is already a UDP socket opened on port `5353`, which is first of all no problem. Additional UDP sockets can easily be bind using the `SO_REUSEADDR` option enabled.  
With that we can easily add memberships to the mdns multicast address and receive all mdns packets sent on the network easily (and also send our own ones).

This is were stuff start to break apart. To reduce the load of packets the mdns rfc defines the unicast response flag (also referred to `QU` flag), which can be set on mdns questions. If the flag is set, the mdns responder must respond not on the multicast address rather send the response directly to the sender. As explained above, most of the time there is already a socket bind on `5353` before us, and thus we won't actually be able to receive responses send to us via unicast, as pretty much all operating systems will forward the messages only to one UDP socket.

What parts of `ciao` are affected by this?

When using `ciao` as an advertiser, the only part affected by this is the Prober, which checks if there are already conflicting services on the network. The Prober basically just send three queries for the service name (and hostname) it is trying to use and waits if anyone responds. Any answers would be sent via unicast (we could disable the `QU` flag, but we really don't want to have those responses sent via multicast). The workaround which is introduced is that `ciao` will opens a separate UDP socket on a random port (different from `5353`) which will be used for sending such mdns queries, so responders on the network will send their responses to that port and we are able to receive them.

The one drawback why this workaround isn't perfect is, that as of [RFC 6762 6.7](https://tools.ietf.org/html/rfc6762#section-6.7) we get treated as a legacy one shot mdns querier. Meaning the responder will always set the `flush` bit to zero and will always set a maximum `ttl` of 10.  

This is probably fine for the Prober, but it is an absolute killer for the browsing functionality of `ciao` (which is still to be shipped lol). It is still undecided how the Browser will be implemented, but the current idea is to just use command line utilities like `avahi-browse` or `dns-sd` and parse the output, as the is really no other option. 