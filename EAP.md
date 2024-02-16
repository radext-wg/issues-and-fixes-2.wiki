## Session Tracking

A server uses `State` attribute is used to track ongoing EAP sessions.  Some servers implement rules which make this tracking more fragile and error-prone.

### Sessions should be tracked only by State

Some servers use the source IP address of the RADIUS packet as part of the "key" used to track EAP sessions.  This behavior appears to work when there is only one client, and no proxies.

However, when there are multiple proxies sending packets to the home server, a proxy failover could occur.  e.g.

```mermaid
graph LR;
    Supplicant-->Client;
    Client-->Proxy1;
    Client-->Proxy2;
    Proxy1-->Home_server;
    Proxy2-->Home_server;
```

In this situation, if Proxy1 fails in the middle of an EAP conversation, the Client will fail over to Proxy2.  An EAP server which uses source IP address to key EAP sessions will see that the packets from Proxy2 have a known state, but the source IP does not match an ongoing session.  The server will then reject the EAP authentication, leading to spurious failures.

Authentication servers MUST NOT use any attribute other than `State` to track ongoing EAP sessions.

### Unknown sessions

In some cases, home servers may receive packets with an unknown or invalid State.  This can happen when a client is using multiple home servers in a fail-over configuration.


```mermaid
graph LR;
    Supplicant-->Client;
    Client-->Home_server1;
    Client-->Home_server2;
```

The Client is sending packets to Home_server1, and Home_server1 may fail in the middle of an authentication session.  The Client will then fail over to Home_server2.

However, some implementations will see that there is no session corresponding to the State attribute, and then discard the packet without replying.  Such behavior leads to instabilities, as the client (or proxy) may erroneously believe that the home server is down.

Authentication servers MUST reply to all properly signed Access-Request packets.  That is, a State for an unknown session is treated similarly to an [invalid attribute](https://datatracker.ietf.org/doc/html/rfc6929#section-2.8) as defined in RFC 6929.

Home servers may be part of a roaming consortium, in which case it can receive packets from every possible client and proxy implementation.  as such, implementations MUST NOT silently discard properly formed RADIUS packets, simply because a particular attribute value, or combination of attributes was unexpected.

## Cleaning up failed sessions

In some cases, a misconfigured supplicant can have many outstanding EAP conversations which are partially completed.  e.g. if a supplicant doing PEAP is not configured with the correct CA for the server, it can start up EAP, and then fail part way through.  In normal cases, the supplicant signals this failure with a TLS alert "unknown CA".  That lets the server know that the supplicant is stopping the session, which lets the server clean up resources.

However, some supplicants my not send this message.  Depending on supplicant configuration, EAP method, etc.  In those circumstances, the server is left with dangling sessions.  The server has no way of knowing if the packets are simply slow.  Servers usually have timers to expire incomplete sessions, but these timers may be many seconds.

Servers should also be able to detect EAP sessions by inner identity, or perhaps by outer Calling-Station-ID.  If the server receives a request for a new session while a previous one is unfinished, the server should be able to detect that both sessions are for the same user / device.  The server can then free the old session immediately, rather than waiting for a timer.

## fragmentation

there's no way to signal the supplicant as to maximum MTU.

With SDWAN, etc. max ethernet packet sizes can be small.  And UDP fragmentation is still broken.

We likely want to move to TCP / TLS / RADIUS/1.1 to solve these issues, too.  It doesn't solve the issue for AP to RADIUS server, but it does solve the "next hop" issue.

## Access-Accept 

When doing EAP, some APs will process `Access-Accept` without `EAP-Message`, and therefore without EAP Success.  While the 802.1X authentication is likely to not work when it's missing the `MS-MPPE-*-Key` attributes, this seems wrong.