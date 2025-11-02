Protocol-Error is best reserved for the situation of "I received a well-formed, authentic packet from a known peer, and I can't process it".  For other situations, we likely don't want to use Protocol-Error.

  When packets are dropped, they can be dropped for a few reasons:

*  when the reason is security (unknown peer, invalid authenticator, etc.), the server MUST NOT reply with any packet.

* when the reason is misconfiguration, such as Accounting on a port which doesn't accept it, this is really a link negotiation problem.  The server should send a message indicating misconfiguration.  "Don't send me ANY accounting packets".

* when the reason is overloaded, this is likely again a link negotiation problem.  The server should send a message saying "slow down". 
  * whether or not the server should reply to all overload packets is an issue for later

* when the server is operating normally, and *some* packets can't get processed, Protocol-Error is reasonable.

  i.e. "You sent me a packet for @example.com, but I can't currently forward packets to it, sorry!"

## Error-Cause

What do we do with individual Error-Cause values in the Protocol-Error packet?


RFC 5176 focusses on CoA and Disconnect packets.  But the value ranges should (mostly) apply to 

* 0-199 and 300-399 are reserved.

* 200-299 represent successful completion, so that these
values may only be sent within Disconnect-ACK or CoA-ACK message
and MUST NOT be sent within a Disconnect-NAK or CoA-NAK.

* 400-499 represent fatal errors committed by the RADIUS server, so
that they MAY be sent within CoA-NAK or Disconnect-NAK messages,
and MUST NOT be sent within CoA-ACK or Disconnect-ACK messages.

* 500-599 represent fatal errors occurring on a NAS or RADIUS
proxy, so that they MAY be sent within CoA-NAK and Disconnect-NAK
messages, and MUST NOT be sent within CoA-ACK or Disconnect-ACK
messages.

* 600-699 are other fatal errors committed by a RADIUS server

* 700-799 are other fatal errors committed by a RADIUS client

| Value  | Description                             | Reference  | Summary
|------  |-----------                              |----------  | -------
| 201    | Residual Session Context Removed        | [RFC5176]  | Ignore (success packets only)
| 202    | Invalid EAP Packet (Ignored)            | [RFC5176]	| Ignore (success packets only)
| 401    | Unsupported Attribute                   | [RFC5176]	| Only in response, if the request ...
| 402    | Missing Attribute                       | [RFC5176]	| Only in response, if the request ...
| 403    | NAS Identification Mismatch             | [RFC5176]	| Only in CoA or Disconnect Request packets
| 404    | Invalid Request                         | [RFC5176]	| Only in response packet
| 405    | Unsupported Service                     | [RFC5176]	| Only in response to CoA-Request
| 406    | Unsupported Extension                   | [RFC5176]	| Proxy has sent request, and received ICMP port unreachable
| 407    | Invalid Attribute Value                 | [RFC5176]	| Only in response
| 501    | Administratively Prohibited             | [RFC5176]	| Only in response to CoA-Request or Disconnect-Request
| 502    | Request Not Routable (Proxy)            | [RFC5176]	| Proxy request is not routable
| 503    | Session Context Not Found               | [RFC5176]	| Only in response to CoA-Request or Disconnect-Request
| 504    | Session Context Not Removable           | [RFC5176]	| Only in response to CoA-Request or Disconnect-Request
| 505    | Other Proxy Processing Error            | [RFC5176]	| Proxy failed for non-routing errors
| 506    | Resources Unavailable                   | [RFC5176]	| Only in response
| 507    | Request Initiated                       | [RFC5176]	| Only in response to CoA-Request
| 508    | Multiple Session Selection Unsupported  | [RFC5176]	| Only in response to CoA-Request or Disconnect-Request
| 509    | Location-Info-Required                  | [RFC5580]	| Only in response to Access-Request
| 601    | Response Too Big                        | [RFC7930]	| Only in response to Access-Request, and is link-local

The values for Error-Cause are organized by by fatal / non-fatal and then client / server.  The assigned value could apply to all Request packets, or only some of them.  The assigned value could apply to all Response packets, or only some of them.  As such, each value is really a specific case all by itself.

The needs of Protocol-Error are likely different.  i.e. We probably need a separate series of numbers for Protocol-Error.

## Individual Definitions

The individual definitions are given below, with comments in _italics_.

"**Residual Session Context Removed**" is sent in response to a
Disconnect-Request if the user session is no longer active, but
residual session context was found and successfully removed.  This
value is only sent within a Disconnect-ACK and MUST NOT be sent
within a CoA-ACK, Disconnect-NAK or CoA-NAK.

"**Invalid EAP Packet (Ignored)**" is a non-fatal error that MUST NOT be
sent by implementations of this specification.  _Alan: This doesn't make a lot of sense, unless it's for Access-Request packets?_

"**Unsupported Attribute**" is a fatal error sent if a Request contains
an attribute (such as a Vendor-Specific or EAP-Message Attribute)
that is not supported.

"**Missing Attribute**" is a fatal error sent if critical attributes
(such as NAS or session identification attributes) are missing from a
Request.

"**NAS Identification Mismatch**" is a fatal error sent if one or more
NAS identification attributes (see [Section 3](https://datatracker.ietf.org/doc/html/rfc3576#section-3).) do not match the
identity of the NAS receiving the Request. _This error is specific to CoA-Request and Disconnect-Request._

"**Invalid Request**" is a fatal error sent if some other aspect of the
Request is invalid, such as if one or more attributes (such as EAP-
Message Attribute(s)) are not formatted properly.

"**Unsupported Service**" is a fatal error sent if a Service-Type
Attribute included with the Request is sent with an invalid or
unsupported value.

"**Unsupported Extension**" is a fatal error sent due to lack of support
for an extension such as Disconnect and/or CoA messages.  This will
typically be sent by a proxy receiving an ICMP port unreachable
message after attempting to forward a Request to the NAS.

"**Administratively Prohibited**" is a fatal error sent if the NAS is
configured to prohibit honoring of Request messages for the specified
session. _i.e. This session cannot be changed with CoA, or administratively disconnected via Disconnect._

"**Request Not Routable**" is a fatal error which MAY be sent by a RADIUS
proxy and MUST NOT be sent by a NAS.  It indicates that the RADIUS
proxy was unable to determine how to route the Request to the NAS.
For example, this can occur if the required entries are not present
in the proxy's realm routing table.

"**Session Context Not Found**" is a fatal error sent if the session
context identified in the Request does not exist on the NAS.

"**Session Context Not Removable**" is a fatal error sent in response to
a Disconnect-Request if the NAS was able to locate the session
context, but could not remove it for some reason.  It MUST NOT be
sent within a CoA-ACK, CoA-NAK or Disconnect-ACK, only within a
Disconnect-NAK.

"**Other Proxy Processing Error**" is a fatal error sent in response to a
Request that could not be processed by a proxy, for reasons other
than routing.

"**Resources Unavailable**" is a fatal error sent when a Request could
not be honored due to lack of available NAS resources (memory, non-
volatile storage, etc.).

"**Request Initiated**" is a fatal error sent in response to a Request
including a Service-Type Attribute with a value of "Authorize Only".
It indicates that the Disconnect-Request or CoA-Request has not been
honored, but that a RADIUS Access-Request including a Service-Type
Attribute with value "Authorize Only" is being sent to the RADIUS
server.

"**Location-Info-Required**" is a fatal error.  The RADIUS server has sent Requested-Location-Info in an Access-Challenge, but the next Access-Request does not contain Location-Information, or does not contain the requested Location-Information.

"**Response Too Big**" is a fatal error sent when a server receives Access-Request which is larger than it would like to accept.  _Alan: OK, so is this sent when the server reads a packet into a 4K buffer, and the RADIUS header says it's 16K long?  i.e. the UDP packet is truncated?  Is the server supposed to reply, when it cannot validate the packet signature?  This seems like an attack vector.  Or, if the server can receive the full packet, why reply with a "Response Too Big" value?_

## Do we need to change anything?

Considering that all of the errors are kept inside of the RADIUS trust network (i.e. never sent to the end user), then we can include many more useful errors.  For the purpose of the NAS, nearly all of the errors are the same.  But maybe we want to separate the errors into two groups:

* Fatal errors from the home server - request is canonically not capable of being addressed.  Note that these fatal errors MUST NOT be generated by a proxy!

* routing errors in the Proxy network - request can be sent down a different path.

The following table includes only the Error-Cause values which are appropriate for Protocol-Error.  It shows what type of error it is, fatal (home server), or routing (transient network issues).

If a NAS gets a routing error and cannot re-route the packet, then the error is treated as a fatal error.

| Value  | Description                             | Reference  | Type
|------  |-----------                              |----------  | -------
| 401    | Unsupported Attribute                   | [RFC5176]	| fatal
| 402    | Missing Attribute                       | [RFC5176]	| fatal
| 404    | Invalid Request                         | [RFC5176]	| fatal
| 405    | Unsupported Service                     | [RFC5176]	| fatal
| 406    | Unsupported Extension                   | [RFC5176]	| routing  -  _this is really "destination port is not reachable_
| 407    | Invalid Attribute Value                 | [RFC5176]	| fatal
| 502    | Request Not Routable (Proxy)            | [RFC5176]	| routing
| 505    | Other Proxy Processing Error            | [RFC5176]	| routing

Do we need other values for a proxy?  What other issues do we have?  Do we want to add more errors to indicate additional problems seen by the "next hop" server?  Or do they even matter?

Do we want to drop / rename "Unsupported Extension"?  Do we want to separate the error cases of "can't connect", with "all outbound connections are full"?

Can the errors be chained? When a server replies with a Protocol-Error, can the reply receiver trigger a Procol-Error? This might be useful with proxy chains.

Should we add:

* "Unsupported Request", when we receive (e.g.) an Accounting-Request, but don't want to support it?

* "No response", indicating that the proxy didn't receive a response?

* "Overload", indicating that the other end received the response, but can't send it?
  * overload should really be separate signalling on the client-server path.  i.e. not piggy-backing onto unrelated packets.  But doing it in each packet isn't completely terrible

* A new attribute type that the server can use for telling which attribute it considers faulty. See Diameter Failed-AVP for an example https://www.rfc-editor.org/rfc/rfc6733.html#section-7.5 This works in practive very well. Added by Heikki Vatiainen

* we likely need dedicated error ranges for "link local" errors.  Right now, they are mixed in with other numbers.  That way new numbers can be added, and clients don't need to be updated to understand these specific errors.

* A new attribute such as Server-Information (from Status-Realm).  If there's a link-local error such as "request not routable", the proxy should send the request to another server, but _not_ to a server which part of the "same" server pool.  e.g. for load balancing.  Maybe we can avoid this if we have a dedicated error range for link-local errors.  "Send to other server in the same pool", or "send it to a completely different server".

* Additional error causes:
  * Cannot modify the packet.
  * Can't add a proxy state.
  * All home servers are down
  * All home servers are full
  * Proxy didn't get a response.
  * accounting failure, or CoA-NAK failure - unable to take requested action




## Protocol-Error and NAK

RFC2865 is silent on what to do when a server received an Access-Request, and couldn't process it.  In contrast, RFC2866 says "silently discard".  RFC5176 also says that CoA / Disconnect packets are silently discarded if they contain Event-Timestamp with a weird value!  

In contrast, RFF8559 (CoA proxying) explicitly considers the problem when forwarding fails:

```
Section 5.2 CoA proxying

   ...

   If the proxy cannot find a destination for the request or if no
   Operator-Name attribute exists in the request, the proxy will return
   a CoA-NAK with Error-Cause 502 ("Request Not Routable").
```


For Access-Request, some implementations will synthesize an Access-Reject, on the theory that _a_ reply is better than _no_ reply.  The RADEXT WG had a number of discussions about this many years ago, but the issue was never completely finished.

If we want to fix accounting, we would also need to define an Accounting-NAK response.  It's likely easier to just stick with Protocol-Error there.