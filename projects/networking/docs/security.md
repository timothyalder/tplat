# Network Security

Network security focuses on protecting availability, integrity, and confidentiality in connected systems. Common attacks target bandwidth, routing, name resolution, and device access, so defenses usually combine filtering, redundancy, and monitoring.

## Firewalls

A firewall controls traffic between network segments by applying a rule set to each connection attempt. It can be implemented in software, hardware, or both, and it decides whether packets are allowed, dropped, or blocked. The goal is to prevent unauthorized or unwanted connections.

## IDS/IPS

An intrusion detection system (IDS) monitors traffic for suspicious activity and alerts an administrator when it detects a match. An intrusion prevention system (IPS) performs the same analysis, but it can also block or modify traffic automatically.

IDS and IPS tools usually rely on signatures or pattern matching. Because they inspect traffic passively, they are harder to detect than a firewall. In practice, IPS is used as a complement to IDS when automated prevention is required.

## Common Threats

Common threat vectors include:

* **Eavesdropping** — intercepting traffic passively.
* **Intrusion** — compromising a device and altering traffic actively.
* **Impersonation** — forging identity to gain access or modify content.
* **Extortion** — disrupting services to coerce payment or action.

Attackers can reach devices remotely through services such as SSH, Telnet, SNMP, or exposed management ports, or physically through cable access, interference, or hardware tampering.

### Attacks by Layer

* **Physical** — a vampire tap on a cable, or an antenna listening to a wireless signal.
* **Link** — impersonating a switch or router, and link-level denial of service.
* **Network** — IP spoofing and BGP hijacking.
* **Transport** — opening more TCP connections than the target can hold (SYN floods and the like).
* **Application** — where the interesting information is, and where requests for uncached data are expensive enough to make DoS cheap.

### Denial of Service

Denial-of-service attacks aim to exhaust bandwidth, state tables, or processing capacity. Common examples include UDP floods, ping of death, SYN floods, and amplification attacks such as Smurf.

Amplification attacks use reflector or broadcast behavior so that a small request generates a much larger response toward the victim. Mitigations usually rely on ingress filtering, upstream scrubbing services, and redundant delivery paths such as content delivery networks.

The further up the stack, the less traffic a DoS needs, since each request costs the target more — but the easier it is to mitigate. At the lower layers you need more capacity than the attacker. At the network layer you filter source addresses. At the application layer you cache. Most organisations buy these as a service from a CDN like Cloudflare.

### Replay Attacks

Replay attacks reuse previously observed authentication material, such as rolling codes from a key fob. They are prevented by adding a time-dependent or otherwise freshness-based element to the exchanged value.

### Man-in-the-Middle Attacks

Man-in-the-middle attacks place an attacker between two parties so traffic can be observed or modified. Common examples include DHCP poisoning, ARP spoofing, route hijacking, and DNS spoofing.

Many of these attacks are reduced by switch controls such as port security and dynamic ARP inspection, while DNSSEC helps protect DNS responses with cryptographic integrity and authentication.

## Ingress Filtering

Reverse path filtering checks an incoming packet's source address against the routing table: if we were sending to that address, which interface would we use? If it isn't the interface the packet arrived on, the source is probably spoofed and the packet is dropped. Applied at network edges, this stops most spoofing.

## What You Can't Trust

You can't trust a packet's source address, for the reasons above. You also can't trust its QoS markings (DSCP) without an agreement with the sender — their network might use a high-priority marking for critical infrastructure traffic, while yours uses it for voice. Without agreement, you reset or ignore them.

## Confidentiality and Integrity

* **Confidentiality** — if you aren't the intended recipient, you can't read the message. Achieved mostly with encryption, and occasionally with dedicated routing.
* **Integrity** — the recipient can be confident the message is what the sender sent. Achieved with cryptographic hashes, MACs and signatures. Checksums don't help here — they catch noise and bit flips, but anyone who can tamper with the data can recompute the checksum.

### Verifying a download

Changing one character of the input changes every digit of a cryptographic hash. Hashing the OpenSSL 3.3.0 source tarball with SHA-1 and SHA-256 produced the same values as the `.sha1` and `.sha256` files published alongside it:

```
sha1    34cdf3259fd2af83ab2c92ac30c56f79ff5ad59e
sha256  53e66b043322a606abf0087e7699a0e033a37fa13feb9742df35c3a33b18fb02
```

That only proves the download wasn't corrupted. If an attacker controlled the OpenSSL website, they'd replace the hashes along with the tarball. The `.asc` PGP signature is stronger — it's made with the OpenSSL team's private key, so an attacker can't produce a valid one. But it's only as good as your copy of their public key, so the whole mechanism relies on getting the right key from somewhere you trust at some point.

## Onion Routing

Tor fixes the sequence of relays a packet passes through, which looks like a dedicated circuit. However, a circuit reserves the whole physical path end to end. In Tor, each hop is an ordinary internet connection to the next relay, routed over whatever path IP chooses, and each relay only knows its neighbours.
