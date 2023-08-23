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

## Captive portals and "free" vs "paid"

Also if the local network wishes to offer some "free" access vs "paid" access, then it is up to them to figure out to separate that in RADIUS accounting messages.

e.g. airplane which offers "free" access to the airplane web site, but everything else is paid.  Any document which defines sessions should explain how to implement this.

For example, having two outbound interfaces in the captive portal.  One "free" and one "paid".  The "free" should likely be a private network, and the "paid" just accessing the internet.

TBD: how people do this today?