# RADIUS over TLS issues.

## NULL cipher suites

Industrial control systems may suggest using TLS with NULL cipher suites (IEC 62351-8:2020 allows TLS_RSA_WITH_NULL_SHA256).  The purpose is apparently to allow network intrusion detection systems to inspect the traffic.  Which means that they don't need TLS MITM solutions.

However, if the default secret "radsec" is used, this means that the RADIUS packets are not just sent in the clear (NULL cipher suite), but also that the User-Password attributes can be trivially decoded.

This is a pretty large disaster.


## Post Quantum when both certificates and keyshare are PQ secure
Edit on 2025-11-01: Added a paragraph named **Zeroth**. It's possible to be partly PQ secure without PQ certificates. Hybrid key exchange is already, and often automatically, available.

I ([Heikki Vatiainen](https://github.com/h-vn)) made a short investigation on how the use of Post Quantum (PQ) cryptographic algorithms affects Radius over TLS.

It seems that the changes mostly affect the TLS handshake when certificates are used. While the cipher suites, such as the ones defined in the TLS 1.3 RFC 8446, remain the same, asymmetric operations, such as key agreement and proof of private key possession, use the PQ algorithms.

Things I noticed:

**Zeroth**, added on 2025-11-01: TLS 1.3 can already do traditional key exchange with next-generation key exchange. A widely, and often automatically, used method is [x25519mlkem768](https://datatracker.ietf.org/doc/html/draft-ietf-tls-ecdhe-mlkem#name-x25519mlkem768) shown below. This solves the problem with saving data now and decrypting it later. Because time machines do not exist, PQ secure certificates for private key possession are not needed until the traditional algorithms are broken. A key exchange done in the past remains secure even when a traditional protocol was used for private key possession.

**First**, a PQ TLS handshake transfers a lot more data then a non-PQ
handshake. Messages of a non-PQ TLS 1.3 handshake with just end-entity
certificates can fit within a single TCP segment. A PQ message may
require multiple TCP messages. The amount of handshake data can be ten
times larger in a PQ handshake.

**Second**, a certificate that works with peers that are PQ aware does not
(ever?) work with non-PQ aware peers. For example, using a certificate
with a ML-DSA-87 public key on a server with OpenSSL 3.5.1 succeeds
when the client uses OpenSSL 3.5.1. When the client uses OpenSSL older
than 3.5.0, the client receives a '`handshake failure`' alert and the
server logs '`no suitable signature algorithm`'.

In both cases the client was using exactly the same configuration with
a certificate with a P-256 elliptic curve public key. With older
OpenSSL the handshake fails immediately after the Client Hello because
the client does not advertise any signature algorithms that the server
uses for its private key possession proof.

**Third**, EC and PQ certificates can be mixed. As noted above, with
OpenSSL 3.5 the server can use a ML-DSA-87 certificate while the
client uses a P-256 certificate.

**Fourth**, it's been a while since new certificate types have been
introduced. Introduction of certificates with PQ algorithms may cause
surprising problems in the future since there have been few changes
in the certificate algorithms recently.

**Fifth**, testing was done with Radiator and radsecproxy. Neither
required any code changes or special configuration. The only change
was to point the certificate and private key to ML-DSA-87 or P-256
keys and link against OpenSSL 3.5.x for the PQ algorithms.

**Sixth**, trying to understand what PQ use requires quickly brings up a
lot of drafts describing work that's still in progress. Any text trying
to give advice on PQ in [draft-ietf-radext-radiusdtls-bis](https://datatracker.ietf.org/doc/draft-ietf-radext-radiusdtls-bis/) would be
soon out-of-date.

To put it differently, I'd say at this point PQ could be considered a
TLS layer matter. If any guidance is needed, that could be done
separately later.


### Setting up testing
The certifcates and keys were created with OpenSSL 3.5.1 with the
following commands:

```
openssl req -x509 -new -nodes -subj /CN=radsec-test -days 365 -text -out cert-ml.pem -keyout key-ml.pem -newkey ML-DSA-87
openssl x509 -in cert-ml.pem -out cert-ml.der -outform der

openssl req -x509 -new -nodes -subj /CN=radsec-test -days 365 -text -out cert-ec.pem -keyout key-ec.pem -newkey ec -pkeyopt ec_paramgen_curve:P-256
openssl x509 -in cert-ec.pem -out cert-ec.der -outform der
```

The resulting certificates have similar subject and extension
information. The size difference results from the type of the keypair
and, in case of certificate, how it is signed.

```
-rw-r--r--  1 hvn  staff    388 Jul 21 00:35 cert-ec.der
-rw-r--r--  1 hvn  staff   7472 Jul 21 00:35 cert-ml.der
-rw-r--r--  1 hvn  staff    174 Jul 21 12:47 key-ec.der
-rw-r--r--  1 hvn  staff   4998 Jul 21 12:47 key-ml.der
-rw-r--r--  1 hvn  staff   3996 Jul 21 23:29 ec.pcapng
-rw-r--r--  1 hvn  staff  32512 Jul 22 00:03 ml.pcapng
```

### PQ handshake
Between 40 and 50 IP layer messages sent and received.
29717 octets captured (sent + received: half + half)

Parameters negotiated with the handshake:
* Cipher Suite: TLS_EAS_256_GCM_SHA384
* Key Share Group: X25519MLKEM768
* Certificate verify signature algorithm for both server and client: mldsa87

```
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            6e:f3:96:7e:f6:5f:eb:ec:17:b8:92:a5:fc:04:03:3a:e2:d2:c9:fd
        Signature Algorithm: ML-DSA-87
        Issuer: CN=radsec-test
        Validity
            Not Before: Jul 20 21:07:11 2025 GMT
            Not After : Jul 20 21:07:11 2026 GMT
        Subject: CN=radsec-test
        Subject Public Key Info:
            Public Key Algorithm: ML-DSA-87
                ML-DSA-87 Public-Key:
                pub:
[ cut 173 lines ]
        X509v3 extensions:
            X509v3 Subject Key Identifier:
                90:4B:F7:07:A9:C7:6C:B1:02:06:E9:40:14:B5:9F:86:BC:FB:9A:C4
            X509v3 Authority Key Identifier:
                90:4B:F7:07:A9:C7:6C:B1:02:06:E9:40:14:B5:9F:86:BC:FB:9A:C4
            X509v3 Basic Constraints: critical
                CA:TRUE
    Signature Algorithm: ML-DSA-87
    Signature Value:
[ cut 258 lines ]
```

Handshake summary
```
1	0.000000	172.20.3.130	172.16.172.16	TCP	68	51948 → 2083 [SYN, ECE, CWR] Seq=0 Win=65535 Len=0 MSS=1460 WS=64 TSval=856959903 TSecr=0 SACK_PERM
2	0.010496	172.16.172.16	172.20.3.130	TCP	68	2083 → 51948 [SYN, ACK, ECE] Seq=0 Ack=1 Win=65535 Len=0 MSS=1287 WS=64 TSval=2859815712 TSecr=856959903 SACK_PERM
3	0.010549	172.20.3.130	172.16.172.16	TCP	56	51948 → 2083 [ACK] Seq=1 Ack=1 Win=131328 Len=0 TSval=856959913 TSecr=2859815712
4	0.020096	172.16.172.16	172.20.3.130	TCP	56	[TCP Window Update] 2083 → 51948 [ACK] Seq=1 Ack=1 Win=131328 Len=0 TSval=2859815722 TSecr=856959913
5	0.118736	172.20.3.130	172.16.172.16	TCP	1331	51948 → 2083 [ACK] Seq=1 Ack=1 Win=131328 Len=1275 TSval=856960022 TSecr=2859815722 [TCP PDU reassembled in 6]
6	0.118831	172.20.3.130	172.16.172.16	TLSv1.3	228	Client Hello
7	0.128624	172.16.172.16	172.20.3.130	TCP	56	2083 → 51948 [ACK] Seq=1 Ack=1276 Win=130112 Len=0 TSval=2859815831 TSecr=856960022
8	0.137631	172.16.172.16	172.20.3.130	TCP	56	2083 → 51948 [ACK] Seq=1 Ack=1448 Win=130944 Len=0 TSval=2859815840 TSecr=856960022
9	0.146453	172.16.172.16	172.20.3.130	TLSv1.3	1331	Server Hello, Change Cipher Spec, Encrypted Extensions
10	0.146536	172.16.172.16	172.20.3.130	TLSv1.3	1331	Certificate Request
11	0.146564	172.16.172.16	172.20.3.130	TCP	1331	2083 → 51948 [ACK] Seq=2551 Ack=1448 Win=131072 Len=1275 TSval=2859815848 TSecr=856960022 [TCP PDU reassembled in 16]
12	0.146582	172.16.172.16	172.20.3.130	TCP	1331	2083 → 51948 [ACK] Seq=3826 Ack=1448 Win=131072 Len=1275 TSval=2859815848 TSecr=856960022 [TCP PDU reassembled in 16]
13	0.146599	172.16.172.16	172.20.3.130	TCP	1331	2083 → 51948 [ACK] Seq=5101 Ack=1448 Win=131072 Len=1275 TSval=2859815848 TSecr=856960022 [TCP PDU reassembled in 16]
14	0.146616	172.16.172.16	172.20.3.130	TCP	1331	2083 → 51948 [ACK] Seq=6376 Ack=1448 Win=131072 Len=1275 TSval=2859815848 TSecr=856960022 [TCP PDU reassembled in 16]
15	0.146772	172.20.3.130	172.16.172.16	TCP	56	51948 → 2083 [ACK] Seq=1448 Ack=7651 Win=124992 Len=0 TSval=856960049 TSecr=2859815848
16	0.147481	172.16.172.16	172.20.3.130	TLSv1.3	1331	Certificate
17	0.147506	172.20.3.130	172.16.172.16	TCP	56	51948 → 2083 [ACK] Seq=1448 Ack=8926 Win=123776 Len=0 TSval=856960050 TSecr=2859815848
18	0.147546	172.16.172.16	172.20.3.130	TCP	1331	2083 → 51948 [ACK] Seq=8926 Ack=1448 Win=131072 Len=1275 TSval=2859815848 TSecr=856960022 [TCP PDU reassembled in 25]
19	0.147599	172.20.3.130	172.16.172.16	TCP	56	51948 → 2083 [ACK] Seq=1448 Ack=10201 Win=122560 Len=0 TSval=856960050 TSecr=2859815848
20	0.149127	172.20.3.130	172.16.172.16	TCP	56	[TCP Window Update] 51948 → 2083 [ACK] Seq=1448 Ack=10201 Win=131072 Len=0 TSval=856960052 TSecr=2859815848
21	0.151689	172.16.172.16	172.20.3.130	TCP	1331	2083 → 51948 [ACK] Seq=10201 Ack=1448 Win=131072 Len=1275 TSval=2859815848 TSecr=856960022 [TCP PDU reassembled in 25]
22	0.151739	172.20.3.130	172.16.172.16	TCP	56	51948 → 2083 [ACK] Seq=1448 Ack=11476 Win=129856 Len=0 TSval=856960055 TSecr=2859815848
23	0.151743	172.16.172.16	172.20.3.130	TCP	1331	2083 → 51948 [ACK] Seq=11476 Ack=1448 Win=131072 Len=1275 TSval=2859815848 TSecr=856960022 [TCP PDU reassembled in 25]
24	0.151779	172.20.3.130	172.16.172.16	TCP	56	51948 → 2083 [ACK] Seq=1448 Ack=12751 Win=128640 Len=0 TSval=856960055 TSecr=2859815848
25	0.160849	172.16.172.16	172.20.3.130	TLSv1.3	900	Certificate Verify, Finished
26	0.160890	172.20.3.130	172.16.172.16	TCP	56	51948 → 2083 [ACK] Seq=1448 Ack=13595 Win=130240 Len=0 TSval=856960064 TSecr=2859815859
27	0.165389	172.20.3.130	172.16.172.16	TLSv1.3	1331	Change Cipher Spec
28	0.165464	172.20.3.130	172.16.172.16	TCP	1331	51948 → 2083 [ACK] Seq=2723 Ack=13595 Win=131072 Len=1275 TSval=856960068 TSecr=2859815859 [TCP PDU reassembled in 32]
29	0.165503	172.20.3.130	172.16.172.16	TCP	1331	51948 → 2083 [ACK] Seq=3998 Ack=13595 Win=131072 Len=1275 TSval=856960068 TSecr=2859815859 [TCP PDU reassembled in 32]
30	0.165620	172.20.3.130	172.16.172.16	TCP	1331	51948 → 2083 [ACK] Seq=5273 Ack=13595 Win=131072 Len=1275 TSval=856960068 TSecr=2859815859 [TCP PDU reassembled in 32]
31	0.165642	172.20.3.130	172.16.172.16	TCP	1331	51948 → 2083 [ACK] Seq=6548 Ack=13595 Win=131072 Len=1275 TSval=856960068 TSecr=2859815859 [TCP PDU reassembled in 32]
32	0.165696	172.20.3.130	172.16.172.16	TLSv1.3	1331	Certificate
33	0.165720	172.20.3.130	172.16.172.16	TCP	1331	51948 → 2083 [ACK] Seq=9098 Ack=13595 Win=131072 Len=1275 TSval=856960068 TSecr=2859815859 [TCP PDU reassembled in 36]
34	0.165753	172.20.3.130	172.16.172.16	TCP	1331	51948 → 2083 [ACK] Seq=10373 Ack=13595 Win=131072 Len=1275 TSval=856960068 TSecr=2859815859 [TCP PDU reassembled in 36]
35	0.165767	172.20.3.130	172.16.172.16	TCP	1331	51948 → 2083 [ACK] Seq=11648 Ack=13595 Win=131072 Len=1275 TSval=856960068 TSecr=2859815859 [TCP PDU reassembled in 36]
36	0.165819	172.20.3.130	172.16.172.16	TLSv1.3	825	Certificate Verify, Finished
37	0.177498	172.16.172.16	172.20.3.130	TCP	56	2083 → 51948 [ACK] Seq=13595 Ack=2723 Win=129856 Len=0 TSval=2859815880 TSecr=856960068
38	0.179817	172.16.172.16	172.20.3.130	TCP	56	2083 → 51948 [ACK] Seq=13595 Ack=5273 Win=128640 Len=0 TSval=2859815880 TSecr=856960068
39	0.179852	172.16.172.16	172.20.3.130	TCP	56	2083 → 51948 [ACK] Seq=13595 Ack=9098 Win=124992 Len=0 TSval=2859815880 TSecr=856960068
40	0.179867	172.16.172.16	172.20.3.130	TCP	56	2083 → 51948 [ACK] Seq=13595 Ack=10373 Win=123776 Len=0 TSval=2859815880 TSecr=856960068
41	0.179874	172.16.172.16	172.20.3.130	TCP	56	2083 → 51948 [ACK] Seq=13595 Ack=11648 Win=122560 Len=0 TSval=2859815880 TSecr=856960068
42	0.179880	172.16.172.16	172.20.3.130	TCP	56	2083 → 51948 [ACK] Seq=13595 Ack=13692 Win=120576 Len=0 TSval=2859815881 TSecr=856960068
43	0.179893	172.16.172.16	172.20.3.130	TCP	56	[TCP Window Update] 2083 → 51948 [ACK] Seq=13595 Ack=13692 Win=131072 Len=0 TSval=2859815881 TSecr=856960068
```

### EC handshake
About 15 IP layer messages sent and received.
2277 octets captured (sent + received: half + half)

Parameters negotiated with the handshake:
* Cipher Suite: TLS_EAS_256_GCM_SHA384
* Key Share Group: x25519
* Certificate verify signature algorithm for both server and client: ecdsa_secp256r1_sha256

```
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            5c:dd:7b:a6:fa:4a:02:d7:1b:6a:24:3f:f4:51:1f:23:ed:1b:38:64
        Signature Algorithm: ecdsa-with-SHA256
        Issuer: CN=radsec-test
        Validity
            Not Before: Jul 20 21:35:40 2025 GMT
            Not After : Jul 20 21:35:40 2026 GMT
        Subject: CN=radsec-test
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
                pub:
[ cut 5 lines ]
                ASN1 OID: prime256v1
                NIST CURVE: P-256
        X509v3 extensions:
            X509v3 Subject Key Identifier:
                74:C5:82:E6:4B:EB:19:6B:7F:7F:6E:47:BA:8B:56:8A:3D:2E:8E:B7
            X509v3 Authority Key Identifier:
                74:C5:82:E6:4B:EB:19:6B:7F:7F:6E:47:BA:8B:56:8A:3D:2E:8E:B7
            X509v3 Basic Constraints: critical
                CA:TRUE
    Signature Algorithm: ecdsa-with-SHA256
    Signature Value:
[ cut 4 lines ]
```

Handshake summary
```
1	0.000000	172.20.3.130	172.16.172.16	TCP	68	51484 → 2083 [SYN, ECE, CWR] Seq=0 Win=65535 Len=0 MSS=1460 WS=64 TSval=1118972996 TSecr=0 SACK_PERM
2	0.009732	172.16.172.16	172.20.3.130	TCP	68	2083 → 51484 [SYN, ACK, ECE] Seq=0 Ack=1 Win=65535 Len=0 MSS=1287 WS=64 TSval=3082846146 TSecr=1118972996 SACK_PERM
3	0.009788	172.20.3.130	172.16.172.16	TCP	56	51484 → 2083 [ACK] Seq=1 Ack=1 Win=131328 Len=0 TSval=1118973005 TSecr=3082846146
4	0.019250	172.16.172.16	172.20.3.130	TCP	56	[TCP Window Update] 2083 → 51484 [ACK] Seq=1 Ack=1 Win=131328 Len=0 TSval=3082846155 TSecr=1118973005
5	0.116596	172.20.3.130	172.16.172.16	TLSv1.3	281	Client Hello
6	0.125980	172.16.172.16	172.20.3.130	TCP	56	2083 → 51484 [ACK] Seq=1 Ack=226 Win=131136 Len=0 TSval=3082846262 TSecr=1118973113
7	0.134800	172.16.172.16	172.20.3.130	TLSv1.3	920	Server Hello, Change Cipher Spec, Encrypted Extensions, Certificate Request, Certificate, Certificate Verify, Finished
8	0.134867	172.20.3.130	172.16.172.16	TCP	56	51484 → 2083 [ACK] Seq=226 Ack=865 Win=130496 Len=0 TSval=1118973131 TSecr=3082846267
9	0.141072	172.20.3.130	172.16.172.16	TLSv1.3	660	Change Cipher Spec, Certificate, Certificate Verify, Finished
10	0.154095	172.16.172.16	172.20.3.130	TCP	56	2083 → 51484 [ACK] Seq=865 Ack=830 Win=130560 Len=0 TSval=3082846289 TSecr=1118973137
```

The pcpang files with TLS keying material are available but can't be attached here because of GitHub's file type restrictions.