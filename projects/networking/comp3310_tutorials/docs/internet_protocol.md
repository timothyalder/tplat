# The Internet Protocol

Week 5 covered IP itself — the standards process, traceroute, subnetting, ARP and NAT. The hands-on exercise added timeouts and retries to a TCP client talking to a deliberately unreliable server.

## Rough consensus and running code

The IETF wants rough consensus because full consensus takes too long and the technology needs to move. Consensus still matters because a protocol is only useful if lots of people use it — the more implementations, the more useful it is. Running code proves it actually works.

## Traceroute

Traceroute sends probes with an incrementing IP TTL. Each router decrements the TTL, and the router that takes it to 0 drops the packet and sends back an ICMP Time Exceeded message from its own address. TTL 1 reveals the first router, TTL 2 the second, and so on until the destination replies (with an ICMP Echo Reply or Port Unreachable, depending on the probe type).

## Subnetting

IPv4 addresses are 32 bits. A /25 netmask is 25 ones followed by 7 zeros:

```
11111111.11111111.11111111.10000000 = 255.255.255.128
```

That leaves 7 host bits — 128 addresses, of which the all-zeros (network) and all-ones (broadcast) addresses are reserved, so 126 usable hosts. Because the 25th bit is the last network bit, a /25 can only start at A.B.C.0 or A.B.C.128. Taking A.B.C.0/25, the network address is A.B.C.0, the broadcast is A.B.C.127, and the gateway is conventionally the first usable address, A.B.C.1.

The same process for `125.34.0.7/20`:

```
/20 mask      11111111.11111111.11110000.00000000 = 255.255.240.0
network       125.34.0.0
broadcast     125.34.15.255
usable hosts  2^12 - 2 = 4094
gateway       likely 125.34.0.1
```

## Gratuitous ARP

A normal ARP request says "who has IP x? Tell IP y", and includes the sender's MAC. A gratuitous ARP is the host asking about its own address — "who has x? Tell x". It's sent when a host joins the network or changes address, so that neighbours and switches learn its MAC, any cached mapping for a reused IP gets updated, and any other host already using that address will reply and reveal a conflict.

## Ports and NAT

Ports let one host run many transport-layer conversations at once — without them, the OS wouldn't know which socket an incoming segment belongs to. NAT reuses ports to hide many private hosts behind one public IPv4 address, mostly because there aren't enough IPv4 addresses to go around. The NAT device rewrites the source address and port of outgoing packets and keeps a table to map replies back.

## Not everything in IP is transport

An IP packet's payload is identified by the protocol field. Usually that's a transport protocol — UDP, TCP, SCTP — but not always. ICMP rides directly in IP and carries control and error messages, not application data.

## Timeouts exercise

The demo server stops replying after the third request, and a client blocked on `readline` hangs forever. Setting a socket read timeout (`socket.settimeout` in Python) lets the client detect the stall and carry on. Re-sending the request on timeout recovers the lost request too. A real client would back off progressively between retries and eventually give up, since the failure may be permanent.
