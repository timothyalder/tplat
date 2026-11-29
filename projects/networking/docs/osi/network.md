# Network Layer

The network layer is responsible for packet forwarding between hosts, including routing through intermediate routers. It provides:

* Connectionless communication.
* Host addressing.
* Message forwarding.

## Internet Protocol

The Internet Protocol (IP), introduced in [RFC 791](https://tools.ietf.org/html/rfc791), exists at the network layer. IP routes packets, encapsulates data, and fragments and reassembles datagrams when they reach the destination host. By design, IP is connectionless and provides no guarantee that data will reach its intended recipient.

### IPv4

An IPv4 address is a 32-bit, four-octet number represented in decimal format.

### IPv6

IPv6 was created as the long-term successor to IPv4. It provides a much larger address space for networked systems and is represented as a 128-bit, 16-octet hexadecimal address.

IPv4 space was extended for a time through variable-length subnet masks (VLSM) and Classless Inter-Domain Routing (CIDR), but IPv6 removed the need to conserve address space in the same way.

### Subnetting

A /25 netmask is 25 ones followed by 7 zeros:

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

### NAT

NAT hides many private hosts behind one public IPv4 address, mostly because there aren't enough IPv4 addresses to go around. The NAT device rewrites the source address and port of outgoing packets and keeps a table to map replies back.

### Protocol field

An IP packet's payload is identified by the protocol field. Usually that's a transport protocol — UDP, TCP, SCTP — but not always. ICMP rides directly in IP and carries control and error messages, not application data.

### TTL

Time to live (TTL) limits the lifespan of a packet so it cannot circulate indefinitely.

When a device originates an IP packet, it assigns an initial TTL value. The common default TTL values are:

* 64 for Linux and macOS systems.
* 128 for Windows systems.
* 255 for network devices such as routers.

## ICMP

The Internet Control Message Protocol (ICMP), introduced in [RFC 792](https://tools.ietf.org/html/rfc792), is used by network devices to send error messages and operational information indicating success or failure when communicating with another IP address.

For example, when a router forwards an IP datagram, it decrements the TTL field by one. If the result is 0, the packet is discarded and an ICMP time exceeded message is sent to the source address.

### Traceroute

Traceroute uses this behaviour to map a path. It sends probes with an incrementing TTL, and the router that takes each probe's TTL to 0 sends back an ICMP Time Exceeded message from its own address. TTL 1 reveals the first router, TTL 2 the second, and so on until the destination replies (with an ICMP Echo Reply or Port Unreachable, depending on the probe type).

## Routing

### Unicast, broadcast and multicast

* **Unicast** — one source to one destination. The normal case.
* **Broadcast** — one source to everyone on a network segment.
* **Multicast** — one source to a set of subscribers. Hosts join a group with IGMP, and routers have to build a distribution tree, duplicate packets at branch points, and keep the tree current as paths change. It's a lot of extra work for routers, which is why multicast is rare across the internet.

### Source and sink trees

Both are sets of optimal paths. A source tree is the optimal paths **from** one node to every other node; a sink tree is the optimal paths **to** one node from every other node. "Optimal" depends on the metric — hop count, MTU, available bandwidth, or an arbitrary (or real, if you're renting the links) cost per link.

Any sub-path of a shortest path is itself a shortest path. If it weren't, there'd be a shorter route between those two points, and the overall shortest path would use it instead.

### Link state versus distance vector

Dijkstra's algorithm works outward from a source to find optimal paths, but it needs the whole topology — every node and link. That doesn't scale. In distance-vector (Bellman-Ford), each router only tells its neighbours its current best distances, and a router updates its table whenever a neighbour offers a shorter route. No router needs the whole graph, so it scales much better. BGP, which routes the internet, is a path-vector protocol built on the same idea.

## DNS

DNS (Domain Name System) translates domain names, such as `apache.org`, into IP addresses, such as `95.216.26.30`, so that network routing can occur. It is the first step in almost every internet connection.

### DNS lookup

When an application needs to resolve a hostname, it first checks local caches in the browser and operating system. If there is no valid entry, the query is sent to a recursive resolver, such as an ISP resolver, router, or public DNS service like 1.1.1.1 or 8.8.8.8.

The resolver handles the full resolution process by querying a hierarchy of DNS servers: root servers, then TLD servers such as `.org`, and finally the authoritative nameserver for the domain. The authoritative server returns the final record, which is cached according to the TTL.

```
App → OS cache → Recursive resolver → Root → TLD → Authoritative → IP
```

### Zones and domains

A domain is a delegated chunk of the DNS namespace. A zone is the set of resource records actually served by one set of name servers — it can cover a whole domain or only part of it, with the rest delegated to other zones.

In `www.anu.edu.au.`, `.au` is the country-code TLD and `edu` is a second-level domain — generic, but not top-level. You can't tell from the name alone which label is the hostname. `www` is the obvious guess, but the way to know is to look up an A record — if a name has an address, it's a host you can connect to. A name like `cbs.anu.edu.au` can be both a host and a domain at once: it can have its own A record and also have names registered beneath it.

### Resolving from the root

Authoritative name servers won't recurse — they only answer one level down. To do the resolver's job by hand:

1. Get the address of a root server from the root hints file. The root `.` has its own 13 named name servers.
1. Ask a root server for the `au` name servers, without recursion:

    ```
    dig @<root-server-ip> +norecurse +tcp au ns
    ```

1. The answer lists the `.au` name servers, and the additional section carries glue records with their IP addresses.
1. Swap in one of those addresses and ask for the next level (`edu.au`), then `anu.edu.au`, and so on until you reach the name you want.

### Common record types

* **A**: IPv4 address.
* **AAAA**: IPv6 address.
* **CNAME**: Alias to another domain.
* **MX**: Mail routing.
* **NS**: Authoritative name servers.
* **TXT**: Metadata such as verification and SPF records.

### Packet-level behavior

DNS queries typically use UDP port 53 and include transaction IDs to match requests and responses. Multiple queries for the same domain are common, such as both A and AAAA records.

Example:

```
A? apache.org
AAAA? apache.org
A 95.216.26.30, A 207.244.88.140
```

This means the domain resolves to multiple IPv4 addresses, which is common in CDNs and load-balancing setups.
