# Network Security

Week 11 covered attacks at each layer, spoofing, trust, and the difference between confidentiality and integrity. The hands-on exercise was hashing a download and inspecting a TLS certificate.

## Monitoring over time and space

Views across space let you locate where a bottleneck is. Views over time let you tell whether a problem is new, recurring or a long-term trend.

## Attacks by layer

- **Physical** — a vampire tap on a cable, or an antenna listening to a wireless signal.
- **Link** — impersonating a switch or router, and link-level denial of service.
- **Network** — IP spoofing and BGP hijacking.
- **Transport** — opening more TCP connections than the target can hold (SYN floods and the like).
- **Application** — where the interesting information is, and where requests for uncached data are expensive enough to make DoS cheap.

The further up the stack, the less traffic a DoS needs, since each request costs the target more — but the easier it is to mitigate. At the lower layers you need more capacity than the attacker. At the network layer you filter source addresses. At the application layer you cache. Most organisations buy these as a service from a CDN like Cloudflare.

## Ingress filtering

Reverse path filtering checks an incoming packet's source address against the routing table: if we were sending to that address, which interface would we use? If it isn't the interface the packet arrived on, the source is probably spoofed and the packet is dropped. Applied at network edges, this stops most spoofing.

## What you can't trust

You can't trust a packet's source address, for the reasons above. You also can't trust its QoS markings (DSCP) without an agreement with the sender — their network might use a high-priority marking for critical infrastructure traffic, while yours uses it for voice. Without agreement, you reset or ignore them.

## Confidentiality and integrity

- **Confidentiality** — if you aren't the intended recipient, you can't read the message. Achieved mostly with encryption, and occasionally with dedicated routing.
- **Integrity** — the recipient can be confident the message is what the sender sent. Achieved with cryptographic hashes, MACs and signatures. Checksums don't help here — they catch noise and bit flips, but anyone who can tamper with the data can recompute the checksum.

## Onion routing versus a circuit

Tor fixes the sequence of relays a packet passes through, which looks like a dedicated circuit. However, a circuit reserves the whole physical path end to end. In Tor, each hop is an ordinary internet connection to the next relay, routed over whatever path IP chooses, and each relay only knows its neighbours.

## Hands-on: hashes and signatures

Changing one character of the input (2024 to 2023 in a header) changes every digit of the hash.

The demo's hashing program reads the file in 1024-byte blocks and feeds each to the digest. Running it over the OpenSSL 3.3.0 source tarball with `sha1` and `sha256` produced the same values as the `.sha1` and `.sha256` files published alongside it:

```
sha1    34cdf3259fd2af83ab2c92ac30c56f79ff5ad59e
sha256  53e66b043322a606abf0087e7699a0e033a37fa13feb9742df35c3a33b18fb02
```

That only proves the download wasn't corrupted. If an attacker controlled the OpenSSL website, they'd replace the hashes along with the tarball. The `.asc` PGP signature is stronger — it's made with the OpenSSL team's private key, so an attacker can't produce a valid one. But it's only as good as your copy of their public key, so the whole mechanism relies on getting the right key from somewhere you trust at some point.
