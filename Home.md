# Issues and Fixes 2

Because [RFC5080](https://rfc-editor.org/rfc/rfc5080.html) was not enough.

This Wiki is an "ad hoc" place-holder for issues that people find with RADIUS implementations.

Please request access via the IETF [RADEXT WG](https://datatracker.ietf.org/wg/radext/about/) [mailing list](mailto:radext@ietf.org)

## State Machine Issues

The following items summarize various issues with what we would call the RADIUS "state machine".  i.e. how RADIUS packets are handled, how data is managed between packets, etc.

* The NAS repeatedly sends accounting start packets when the RADIUS server isn't available.  They fail the Start after retransmission interval * retransmission count.  Every 15 minutes they try and resend the start packet instead of switching to interims.

* Multiple implementations set the Event-Timestamp to be the time that the packet was sent, instead of the time the event happened.  This makes no sense.  This means that (for example) if the NAS is retransmitting accounting start packets for 30 minutes, then the start of the session is when the packet is finally received, and not when the session started.

* The Event-Timestamp should be when the event happened.  The Acct-Delay-Time is the time between the event and the packet being sent.  

 Once we have Event-Timestamp, the Acct-Delay-Time becomes significantly less useful.  See the [accounting](https://github.com/radext-wg/issues-and-fixes-2/wiki/Sessions-and-Accounting/#Accounting-Retransmissions) page for details.

* Acct-Delay-Time is a garbage value, it starts off at zero, and then seems to cycle through some fixed numbers, going up to millions of seconds.  If you can't put a sane value into the field, then don't send it.

* Acct-Input-Octets/Acct-Output-Octets have garbage values.  Doing some math, the average packet size is 2.7MB

* When sending a Disconnect-Request, the re-authentication occurs several minutes after the packet has been received.  The reauthenticationg is driven by DHCP traffic, so this is perhaps not terrible.  What is not expected is that the accounting start packet is then delayed by several minutes after the Access-Accept.

* The NAS uses a global timer to send Interim-Updates.  Which means they send updates for every subscriber at the same time instead of staggering them, so it sends 10s of thousands of interims at the same time, and then nothing for 15 minutes.  This is effectively a DoS attack.  The timers should start when the session starts, and the packets should be sent with jitter as per RFC 5080.

* A different User-Name value is used for Access-Requests and Accounting-Requests so it is not possible to tie them together.  Reading 2866 etc. shows that this behavior isn't forbidden, likely because no one thought an implementation would be this bizarre.

* The NAS-Identifier contains a copy of the NAS-Port-Id.  Which means that there is no real NAS-Identifier sent in Access-Requests.

* NAS-Port-ID values in Access-Requests and Accounting-Requests are different.

* User-Name in CoA truncated at 43 chars.

* Sending Class or User-Name in Access-Accepts results in authentication failing.
  * if an implementation can't echo Class back in Accounting-Request, it should just not echo it back.  Failing authentication is bad
  * As a result, any Class/User-Name not echoed in Accounting-Requests
  * but realistically, there is no excuse for not echoing Class back.

* Sending Class with binary data results in it not being echoed back in Accounting-Request packets
  * this appears to be a naive / pedantic / inappropriate reading of RFC 2865 Section 5.3:

```
This Attribute is available to be sent by the server to the client
in an Access-Accept and SHOULD be sent unmodified by the client to
the accounting server as part of the Accounting-Request packet if
accounting is supported.
```

  * The intent here is to say it `SHOULD be sent` in Accounting-Request packets.  The incorrect interpretation is that the implementation is free to randomly send it back (or not), depending on the contents of Class.  This interpretation missed the next sentence which is

```
The client MUST NOT interpret the attribute locally.
```

  * i.e. choosing to _not_ send Class back when it contains binary data is "interpreting the attribute locally", and is forbidden by the RFC.

* RADIUS dynauth server that returned NAK when Message-Authenticator was in a dynauth request. The attribute is not required, but these kinds of small variations make it hard to create dynauth messages in multivendor systems.

* Incorrect use of zero-length (empty) attributes. For example, clients that support [RFC 7268](https://www.rfc-editor.org/rfc/rfc7268.html#section-2.2) EAP-Key-Name and [RFC 4372](https://www.rfc-editor.org/rfc/rfc4372#section-2.2) Chargeable-User-Identity must use a single all-zero bits octet to request action from the server. Some clients use a zero-length value instead. This is forbidden by the respective RFCs and [RFC 2865](https://www.rfc-editor.org/rfc/rfc2865#section-5) string type definition.

* when should the NAS send the accounting start?  2866 doesn't define any way to know when a session starts.  It should probably be as soon as the Access-Accept is received.

## Reject delays

Rejects should be delayed, so that badly behaving clients can't hammer servers:

- supplicant is configured with a "perfectly valid" client certificate and proper config

- CA revokes client certificate

- supplicant has a known-good config, attempts to authenticate, server checks CRL, rejects

- supplicant has a known-good config, attempts to authenticate, server checks CRL, rejects

- supplicant has a known-good config, attempts to authenticate, server checks CRL, rejects

- supplicant has a known-good config, attempts to authenticate, server checks CRL, rejects

- ...

So here it's not about retransmits at all. It's one end saying "I know I'm right" with the other saying "I know you're wrong" and then they keep yelling that at line speed.

Some devices (e..g iOS) can respond to a reject by immediately trying again. This is pathological, and should be avoided.

## Client server communication

### Accouting

Some vendors do not include `Acct-Session-Id` in their `Accounting-Request`'s which violates the `MUST` in RFC2866, section 5.5.

Some vendors send an `Accounting-Request` packet immediately before an `EAP-Identity response` with `Acct-Status-Type = 0x00`. It is unclear if this is a bug (likely) or intentional as some non-standard way to ask the RADIUS server to pre-close existing sessions, though as no RADIUS server would know what to do with `Acct-Status-Type = 0x00` (as it is [non-standard](https://www.iana.org/assignments/radius-types#radius-types-10)).

### Retransmissions

Some vendors retransmit over a TCP connection, even though both the [RadSec](https://datatracker.ietf.org/doc/html/draft-ietf-radext-radiusdtls-bis-17#name-duplicates-and-retransmissi) and [RADIUS over TCP](https://www.rfc-editor.org/info/rfc6613/#section-2.6.1) standards clearly state `MUST NOT`.

For one vendor it was observed the retransmission occurred one second after the original request over the same connection.

### Dead servers

Just because a single request/response times out it should not result in the upstream to be marked completely dead:

From a vendor's documentation:

> "...be aware that the <REDACTED> marks the RADIUS server as dead for the Dead Time duration if a user does not respond to an MFA challenge."

i.e. the client sends an Access-Request, gets and Access-Challenge, and sends it to the user.  If the _user_ does not reply, then the client marks the _server_ as dead.  It is difficult to see why anyone would think this is appropriate behavior.

_users_ should not be able to DoS a client by not responding to challenges.  A client should treat the server as alive or dead based _only_ on client to server communciation.

[`Status-Server` (RFC5997, section 4.3)](https://www.rfc-editor.org/rfc/rfc5997#section-4.3) is well suited to detect upstream 'aliveness' otherwise a method that focuses on if *all* requests timeout during a time frame that the upstream should be marked dead.

### Idle timeouts

For TCP, since the client is the one who initiated the connection, the client should be the one who closes the connection.  If both client and server have idle timeouts, then we could have conflict between them.  i.e. the client has an idle timeout of 900s, and the server has an idle timeout of 30s.  The server will then always close the connection before the clients timeout is reached.

If the client aggressively opens connections even when there's no traffic, then the client will immediately reopen the connection.  

*Question* depending on the client implementation, will the client aggressively re-open the connection until the "idle timeout" is reached?  or if the client aggressively reopens the connection even when there's no packets, why does the client even have an "idle timeout" setting?

### Opening connections

Should the client open connections even when there's no traffic?  i.e. "just in case" there's traffic, the client opens a connection.  Because TLS connection setup isn't free.  And, opening a connection before sending a packet means that the client has to queue the packet until the outgoing socket is ready.

Existing clients also have fixed timers for reconnections.  i.e. if their certificates are expired, or if they have a certificate from a CA which is not recognized by the server.  Clients SHOULD use RFC 5080 style exponential backoffs for connection attempts.

### Zombie EAP/Identity Responses

Some vendors start an authentication by sending two (or more) EAP/Identity responses for each actual authentication. Same vendor has the `Acct-Status-Type = 0x00` issue above, so you observer the following TLS record sequence all in the same _microsecond_:

1. Send `Accounting-Request`/`Acct-Status-Type = 0x00`.
1. Send the `Access-Request` start of the actual authentication with an EAP/Identity response.
1. Send two duplicate `Access-Request` 'zombie' non-continuing EAP/Identity responses (back-to-back in the same TLS record) with a different RADIUS ID of the one seen in (2); this request wi+++ll never complete and the RADIUS server will hear no further EAP/Identity responses to its requests.
1. Send a duplicate of the `Accounting-Request`/`Acct-Status-Type = 0x00` seen in (1) followed (back to back in the same TLS record) with the EAP/Identity response seen in (2).
1. Send a duplicate of the 'zombie' EAP/Identity response seen in (3) followed (back to back in the same TLS record) by a duplicate of the `Accounting-Request` seen in (1)

A few milliseconds later it will then send a duplicate of the EAP/Identity seen in (2) followed (back to back in the same TLS record) by a duplicate of the EAP/Identity seen in (3).

This is all before the RADIUS server has had a chance to respond.

## Session probe packets
### CoA variant for checking or retrieving session information

Diameter allows the state of an active session to be retrieved from the NAS.  It would be useful to have similar capability for RADIUS.

This could be a simple CoA-Request, with a special Service-Type (similar to Authenticate-Only), where the session doesn't terminate, and no new session attributes are applied, but in the CoA-Ack (assuming the session exists), attributes describing the session are returned.

There could be different levels of implementation.  At a basic level a CoA-ACK comes back with no attributes, and the full implementation would contain session attributes.

Non-Standardised workarounds for this are including all session attributes in Accounting-Requests, but, when used for timely reconciliation, this means interim-updates need to be sent at a greater frequency than would otherwise be required.

#### Use cases
- Session and BSS/OSS reconciliation, i.e. make sure the subscriber is receiving the service they should.
- Stale session detection.  Where only a single session per set of credentials is allowed, this allows accounting sessions to be forcefully closed in the accounting database if the CoA-Request is sent to active sessions and receives a NAK.  Disconnect-Request could be used for this... but we don't always want to disconnect the existing session, especially as this can lead to rapid session flip/flop in the case of a genuine incidence of credential sharing.


### Bulk Accounting-Request transfer
Similar to DHCPv4 lease transfer.

We could either piggyback on top of CoA, define a new packet type, or simply send an Accounting-On/Off to the NAS.  On receipt of one of these trigger packets, the NAS would send an interim-update for all active sessions.

We could potentially define filtering attributes

#### Use cases
- Migrating RADIUS servers or databases
- Conveying network equipment between ISPs
- Recovering rapidly after service disruption where interims aren't used

## Protocol Design

There are some "inventive" uses of RADIUS.  [RADIUS as a transport for device authentication](https://mailarchive.ietf.org/arch/msg/saag/5w7d9Q7fNoGe03cwXNdPq5ozLBA/).  Earlier messages in that thread describe the design in a little more detail.

As best can be understood reading between the lines:

* each device has network access, and is configured:
  * with a static password (same for all devices) [link](https://mailarchive.ietf.org/arch/msg/saag/frfc5Pq3hkGzlsdNqsuGVu5GvNk/)
  * to do EAP-TTLS (or PEAP with MS-CHAPv2)
  * with ??? for the RADIUS shared secret
  * to do RADIUS to ??? for "device authentication"

The claim is that RADIUS is nothing more than "an extremely awkward transport mechanism for EAP-xTLS, with user = "anonymous" and password = some widely-known dummy value at the RADIUS level so there's no security there to begin with," and that RADIUS is being used "purely as a transport mechanism for something else."

Such use-cases are firmly outside of the scope of RADIUS.  For one, what does it mean when an unauthenticated device does RADIUS, and gets an Access-Accept?  Is there some other network element which snoops that traffic, and then gives the device larger permissions / access based on the Access-Accept?

It's difficult to understand what the actual design is, because the description is vague and confused.  Reading between the lines, it appears (perhaps as a guess) that RADIUS is being used as a home-grown alternative to [PANA](https://datatracker.ietf.org/doc/html/rfc5191).  Perhaps because PANA was never really deployed.  For example, there is an [OpenPANA](https://github.com/OpenPANA/openpana) on github, but there have been no code changes in 12+ years.

In any case, systems MUST NOT use RADIUS with fixed user credentials that are shared across multiple machines.  Systems MUST NOT use RADIUS as a transport mechanism for other protocols.  Random systems on the network MUST NOT be configured to be RADIUS clients.

## Offsite Links

https://radiatorsoftware.com/wp-content/uploads/rs-wifi-roaming-security-and-privacy-2023-05-23.pdf

https://datatracker.ietf.org/meeting/118/materials/slides-118-madinas-hackathon-openroaming-update-00