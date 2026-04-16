RFC 2866 does not define a "session".

Maybe we should say that accounting session starts when the device has been authenticated.  i.e. when the NAS receives an Access-Accept.  It doesn't matter whether the device has network access or not.

In most modern cases, the device will only be active when it gets an IP address, either via Framed-IP-Address (PPP) or via DHCP (ethernet)

Defining "session" as "after DHCP" means that the access controller (NAS, AP, switch, etc) also must block all traffic until the device gets network access.  Otherwise the following attack can happen:

* device authenticates via 802.1X
* device skips DHCP, and picks an "unused' IP address.  It can get local network information (IP, ranges, router, etc) from doing DHCP once, and then dropping the connection
* since the device now has an IP address it can surf the net.
* However, since it skipped DHCP, the device does not have a "session" active, and can safely surf the net without any accounting being done


In contrast, if the session starts the instant the RADIUS client receives the Access-Accept, then there are fewer issues.  The time delay (and network traffic used) between that and DHCP will be small enough to be negligible.


The only worry then is sessions which are authenticated, but which are stopped before DHCP is done.  It's probably safe there to pretend that the session never existed, and the NAS can not send an accounting start.

## Rejects and Accounting

When the server sends an Access-Reject, the NAS MUST NOT send any accounting packet for that session.  Many products do that today, and those packets are useless.

## Correlation between authentication and accounting

RFC 2866 assumes that accounting operates entirely independently of authentication.  That is, there is essentially no requirement that the two processes have anything to do with each other.

We should instead say that Accounting-Request packets for a session MUST be associated with a previous Access-Request / Access-Accept pair.  That is, it is possible to do authentication / authorization without accounting.  It is not possible to do accounting without authentication.  The alternative would be for the NAS to simply invent user sessions.

The following attributes MAY be used to define an accounting session.  The same set of session definition attributes SHOULD be in both Access-Request and Accounting-Request packets for a session.  With only a few exceptions as noted below, the value of a particular session identification attribute MUST NOT change between the Access-Request and Accounting-Request for the same session.  There MUST be some overlap in session identification attributes between the Access-Request and Accounting-Request packets.  If this property is not enforced, then there is no way to reliably associate the Accounting-Request packet with a previous Access-Request packet.

* NAS-Port
* NAS-Port-ID
* NAS-Identifier
* NAS-IP-Address
* NAS-IPv6-Address
* Acct-Session-Id

The exceptions are:

* User-Name - in Accounting-Request, MUST be the same as the User-Name in the Access-Accept.  If there is no User-Name in the Access-Accept, then it MUST be the same as in the Access-Request.  (And presumably also for all packets in a challenge / response session)
* Framed-IP-Address - this may not be available during authentication, but may be assigned in an Access-Accept or later via DHCP.
* Framed-IPv6-Address - as above

### Uniqueness of Acct-Session-Id

Many vendors do not create unique values for Acct-Session-Id.  There is no excuse for this failure.

RFC 2865 requires that Access-Requests contain a "globally and temporally unique" Request Authenticator.  If a NAS can do that for Access-Request packets, then it can do the same for Acct-Session-Id

### Correlation of Start / Stop / interim-update

As there is no definition of an accounting "session", there is (currently) no requirement that the NAS sends the same session identifying information in start / stop / interim-update packets.  The result is that administrators of RADIUS systems get packets which _might_ be correlated, and be for the same session.  Or maybe not?  It's impossible to tell in general.

The solution is in part to mandate a unique value for Acct-Session-Id.  A related part is to require that the NAS sends the same session identifying information in all packets.  We do not need to define what those attributes are, but we _do_ need to require that they **do not change from packet to packet**.

## Captive portals and "free" vs "paid"

Also if the local network wishes to offer some "free" access vs "paid" access, then it is up to them to figure out to separate that in RADIUS accounting messages.

e.g. airplane which offers "free" access to the airplane web site, but everything else is paid.  Any document which defines sessions should explain how to implement this.

For example, having two outbound interfaces in the captive portal.  One "free" and one "paid".  The "free" should likely be a private network, and the "paid" just accessing the internet.

TBD: how people do this today?

## When does a session start?

There was a big discussion in the WBA about this.  The general conclusion was that the session starts when the Access-Accept is received.

However, the NAS doesn't need to send a `start` packet immediately.  For example, the user might get connected, something goes wrong (can't get DHCP), and then drops the session.  It may be useful then to send a delayed start, with `Acct-Delay-Time` set.  This means that "bad" sessions with no data / time don't hit the server.

Depending on the use-case, the NAS could also make the determination that it's idea of the session start is delayed after the Access-Accept.  For example, the NAS could block all traffic until DHCP was done.  The session could therefor start after DHCP, which could be seconds or tens of seconds after the Access-Accept.

However, that is a use-case specific definition.  Unless there are very good reasons otherwise, the default should be that the session starts when the Access-Accept is seen.

## Bad packets vs Local failure

RFC 2866 Section 2 says:

```

   If the RADIUS accounting server is unable to successfully record the
   accounting packet it MUST NOT send an Accounting-Response
   acknowledgment to the client.
```

The issue of "my DB is down" is very very different from the issue of "I don't know what to do with this packet.  Especially if such a packet arrives in the middle of a stream of packets which are recorded.  Failure to respond to one packet can cause spurious errors.

The solution may be to reply with a `Protocol-Error` packet.  But many systems don't support them.

Or instead perhaps send an `Accounting-Response` with `Error-Cause = ... unknown`?  So systems which support that can say "this data wasn't recorded".  And systems which don't support it will just keep going.

i.e. not recording bad data is likely better than failing to record good data, because of some ??? issue with bad data.

## Tying Access-Request to Accounting-Request

Some systems may look for Access-Request packets as a "session start", and then refuse to record accounting packets if no prior Access-Accept was sent.  i.e. it only sends responses for sessions it believes should exist

This behavior is almost always wrong.

In a proxying / fail-over / load-balance system, some servers may not see Access-Request packets for a session.  But the accounting data is still never the less OK.

Systems should record such data for later processing.

## Accounting Failures

A RADIUS client should never disconnect user sessions if there is no reply to accounting messages.  RADIUS clients are sent policies by server, and then apply them,  Policies which are not sent should not be applied.  Vendors should not implement unusual behavior which is outside of accepted practice and the specifications.

There is zero additional cost to the client to retain the state that it already has and needs to during normal service; byte counters, COA/user-name attributes, session times, when to disconnect, timers for when to send the next event, etc.

This continues to be the same demands when the accounting server goes out to lunch too.

The only cause for an increased demand of additional resource should be when Accounting-Stop packets start to accumulate.

There are two choices:

* prioritize revenue - fail closed (ie. disconnect users)
* prioritize availability - fail open

Current (and historical) practice is overwhelmingly to fail open.

i.e. once a user is authenticated, their session is active until they hang up, or until policy states that the session should be disconnected.

If the _combined_ authentication and accounting server is down, then _new_ sessions will not be created.  But this will have no affect on ongoing, authenticated, users.

## Missed Accounting Stop

Some systems randomly don't send stop packets.  Or, the stop packets are lost.  RADIUS has no real way to query the status of a connection.  `CoA-Request` is the closest thing, but not all systems support it.  And even if they did, it doesn't seem nice to be sending a CoA packet which doesn't do anything.

In order for a "status query" to work, we would likely have to define a new packet type, which is complex.

What we can do without adding a new packet type is to standardize the behavior of "one user on one port".  i.e. in the old dial-up days, a user would be on one port.  If the user dropped offline, eventually (or quickly) another user would log on using the same port.  So if the client missed sending a stop packet for the first session, it would still send a start packet for the second session.  The server would notice that a _new_ user was on the port, and then mark the previous user as disconnected.

## Input / Output octets

(https://datatracker.ietf.org/doc/html/rfc2866#section-5.3)[RFC 2866 Section 5.3] says:

```
  5.3.  Acct-Input-Octets

   Description

      This attribute indicates how many octets have been received from
      the port over the course of this service being provided ...
```

This text was written when dial-up was common, and the meaning of `port` was clear.  Since then, many implementations have confused input/output octets / packets / etc.  In some cases, reversing them from the common definition.

These attributes should be redefined as:

```
      This attribute indicates how many octets have been received by the RADIUS client
      from the user device over the course of this service being provided ...
```

## Class Attribute

Home servers use `Class` to uniquely label a session.  In part because `Acct-Session-Id` cannot be trusted.  However, NASes are typically poor at supporting `Class`.

NASes MUST support a `Class` attribute of at least 32 octets.  They SHOULD support multiple `Class` attributes.   However, there isn't much need for a home server to add multiple `Class` attributes:  just create one `Class`, and associate multiple pieces of data with it.

RFC 2866 says that Proxies MUST NOT modify an existing `Class`.  We should also say that proxies MUST NOT add their own `Class` to an `Access-Accept`.  Multiple proxies doing that could add many attributes, which would overwhelm the capabilities NAS, potentially leading to loss of the original Class attribute.

Proxies also MUST NOT mangle session identification attributes.  Doing so would make it impossible for the home server to send a CoA/Disconnect for the user.

## Simultaneous use and multiple logins

Systems may want to limit multiple logins.  One approach is to discover that a user is logged in twice, and reject them.

A pathological case is to accept the new connection, and send a `Disconnect-Request` for the old one.  This will result in the users "fighting" over a connection, and then no one will have long-term access.

## Accounting Retransmissions

We probably want to recommend that packets with `Acct-Type = Start` are retransmitted more aggressively than interim updates.  That way the session is marked as "started" more quickly.

The requirement to update Acct-Delay-Time on accounting retransmissions hinders the "end-to-end" control loop and self-clocking discussed in [RFC 3539](https://datatracker.ietf.org/doc/html/rfc3539)

In addition, if the packet has Event-Timestamp, then there is no need to update Acct-Delay-Time, as we know when the event happened.  Changing packets also increases the pressure on ID space, and prevents systems from doing dedup.  It means that systems are likely to see increased congestion, precisely when congestion avoidance is important.

Clients therefore SHOULD send Event-Timestamp, and SHOULD NOT send Acct-Delay-Time in packets.

## Accounting timers

Some implementations have a fixed timer for all interim accounting packets.  i.e. every 30 seconds, a timer fires, and the NAS sends accounting packets for all open sessions.  This process causes periodic load spikes, and contributes to network instability.

Implementations MUST instead set timers based on individual sessions, ideally with jitter.

## Accounting On/Off

RFC 2866 says that all accounting packets have to contain Acct-Session-ID.  It's OK for that to be missing in On/Off packets, as Acct-Session-ID doesn't do anything there.

For On/Off, all open sessions for that NAS should be closed as if an Accounting-Stop had been received, with the time of the Accounting On/Off.  None of the other session counters (input octets, etc.) are updated, but other actions should be taken.  e.g. IP address release, etc.

## Acct-Session-ID

RFC 2866 Section 5.1 says that Acct-Session-ID MUST be the same in start / stop packets.  RRC 2869 Section 2.1 defines Interim-Update, but only "envisions" that it contains the same attributes as a "stop" packet.  That behavior is not required via a MUST.

As a result, some vendors put different Acct-Session-ID values into Interim-Update packets.  This behavior is wrong.

Similarly, some vendors put different User-Name, or NAS-IP-Address, etc. into accounting packets for the session.

### Consistency of packet contents

All Accounting-Request packets for a session MUST contain the same Acct-Session-ID, User-Name, NAS-IP-Address, NAS-IPv6-Address, NAS-Identifier, and NAS-Port.  All Accounting-Request packets for a session SHOULD contain all of the same attributes, ideally in all the same order.  The only exception to the preceding suggestion is stop packets, which can contain an Acct-Terminate-Cause.

Similar requirements apply to Access-Request.  Any NAS identification attributes should be the same in all Access-Request and Accounting-Request packets.

Packet counters MUST increment, and never go backwards.

## Multiple Sessions

Some NASes send different accounting streams for input and output traffic.  The packets for the stream tracking input packets have counters which are updated, but the output counters in those packets are always zero.  The situation is reversed for the stream tracking output packets.

Don't start multiple stream for one session!

## Accounting Start

RFC 2866 is missing text about when an accounting "start" is sent.  Some vendors send multiple accounting start packets for one session.  Some vendors send accounting start before the Access-Accept is received!

Some vendors see an Access-Reject, and send an Accounting "stop" packet (no start) with zero session time.

Accounting-Request packets for a session MUST NOT be sent until after an Access-Accept has been received.

## Closing session and immediately re-opening it

Stop @ 03:23:53.200 (end of a 6.8-day session)                                                                                                                         

```
Acct-Session-Id        = 5F347C000C261469CB7953                                                                                                                        
Acct-Multi-Session-Id  = 5F347C0009BBA669A92E46                                                                                                                        
Acct-Session-Start-Time= 2026-03-31T07:35:47Z   ← started a week ago                                                                                                   
Acct-Session-Time      = 589,686 s (~6.8 days)                                                                                                                         
Acct-Input-Octets64    = 50,112,078,763  (~50 GB)                                                                                                                      
Acct-Output-Octets64   = 1,052,100,852,079  (~1 TB)                                                                                                                    
Acct-Terminate-Cause   = Session-Timeout                                                                                                                               
```
                                                                                                                                                                     
Start @ 03:23:53.405 (205 ms later, fresh session)                                                                                                                     

```
Acct-Session-Id        = 5F347C000C261469CB7953   ← SAME                                                                                                               
Acct-Multi-Session-Id  = 5F347C0009BBA669A92E46   ← SAME                                                                                                               
Acct-Session-Start-Time= 2026-04-07T03:23:53Z     ← now                                                                                                                
Acct-Input-Octets64    = 0                                                                                                                                             
Acct-Output-Octets64   = 0                                                                                                                                             
```
                                                                                                                                                                         
Both packets: same User-Name (2525662047), same Calling-Station-Id (0c:83:cc:ae:ba:f4), same NAS-Port-Id (10/1/2:2060.42), same Framed-IP-Address (71.210.235.154), same NAS-IP-Address (71.32.29.91). One subscriber, one port, one session-id, two distinct sessions concatenated.                                                       
                                                                                                                                                                         
The GGSN is doing Session-Timeout-triggered auto-reconnect without rotating the session identifier pair.

Some implementations compute a "unique" session ID as a hash over Acct-Session-Id + Acct-Multi-Session-Id + a few more stable attributes (NAS-IP, etc.), because Acct-Session-Id often is reset to `00000000` when the GGSN reboots.

In this case, all of which stayed identical, the hash collides.