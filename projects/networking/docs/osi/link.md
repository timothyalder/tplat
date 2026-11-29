# Data Link Layer

The data link layer transfers frames between nodes on the same local network segment. It also defines how devices identify one another on the local link and how frames move across the physical medium, and it can detect and sometimes correct errors from the physical layer.

The data link layer handles:

* Frame encapsulation.
* Physical addressing.
* Flow and error control.
* Access methods, switching, and VLAN support.

## Multiplexing

* **Time-division (TDM)** splits a carrier in time. In one second, ten signals might each get 0.1 s.
* **Frequency/wavelength-division (FDM/WDM)** gives each signal its own frequency band, so they transmit in parallel.
* **Spatial-division (SDM)** uses separate physical carriers — separate wires or fibres.
* **Statistical multiplexing** doesn't reserve fixed slots. It relies on demand varying over time, so capacity is handed out as senders need it. It's common in wireless because bandwidth is scarce, and frequency hopping (as in Bluetooth) is a form of it.

## Framing

If a frame starts with its length and that length gets corrupted, the receiver loses sync and misreads every frame after it. A flag byte marking the start and end of each frame lets the receiver resynchronise by waiting for the next flag. A flag byte inside the payload is escaped with an escape byte — which means escape bytes in the payload need escaping too.

## Medium Access

* **Collision detection (CSMA/CD)** — wait for the medium to be clear, transmit, and listen while transmitting. On a collision, stop immediately, send a jam signal, and back off a random time before retrying. Binary exponential backoff sets the range: after one collision wait 0–1 slots, after two 0–3, after three 0–7, and so on.
* **Collision avoidance (CSMA/CA)** — used where you can't listen while transmitting (wireless). Wait for the medium to be clear, then wait a further random time before transmitting, so senders that were all waiting on the same busy medium don't all fire at once.

### Hidden terminals and RTS/CTS

Say A and C can both hear B but not each other. If both send to B they collide at B, and neither knows the other exists. With RTS/CTS, A sends a request-to-send to B, and B replies with a clear-to-send that both A and C hear. C hears a CTS it didn't ask for, so it knows someone it can't hear is about to transmit to B.

The CTS carries the message length N so C knows how long to stay quiet. A host newly joining the network waits the longest possible message duration before sending its first RTS, so it can't collide with a transfer already in progress.

## Wi-Fi

Wi-Fi frames start with a slow, fixed-rate preamble and header. The preamble wakes the receiver up and lets it lock on before the much faster payload. The header is sent at a rate every station can decode, and says what kind of frame it is and what rate the rest is sent at — which changes dynamically because the receiver is often moving and interference varies. Frames are one of:

* **Control frames** — coordinating the medium (RTS, CTS, ACK).
* **Management frames** — longer-term state between station and access point (beacons, association).
* **Data frames** — the payload.

On a Mac, the Wireless Diagnostics sniffer can capture these and Wireshark can open the capture.

### 2.4 GHz versus 5 GHz channels

The 2.4 GHz band has 14 channels spaced 5 MHz apart, but each is about 22 MHz wide, so only three (1, 6 and 11) don't overlap. Any other combination introduces interference. The 5 GHz band has far more spectrum and its 20 MHz channels don't overlap, so allocation is much cleaner.

## MAC Addresses

Media Access Control (MAC) addresses live at the data link layer. They are 48-bit, six-octet identifiers represented in hexadecimal format.

## ARP

Address Resolution Protocol (ARP) maps an IP address to a MAC address on the local network.

When a host needs to send an IPv4 packet to another node on the same segment, it broadcasts an ARP request containing the target IP address. The host with that address replies with its MAC address.

```
SENT (0.0074s) ARP who-has 10.129.2.18 tell 10.10.14.2
RCVD (0.0309s) ARP reply 10.129.2.18 is-at DE:AD:00:00:BE:EF
```

`arp -a` shows the local ARP cache, including the broadcast address mapped to `ff:ff:ff:ff:ff:ff`. In a Wireshark capture of a ping, the first echo requests take longer because the host first has to resolve the next hop's MAC address with ARP.

### Gratuitous ARP

A gratuitous ARP is the host asking about its own address — "who has x? Tell x". It's sent when a host joins the network or changes address, so that neighbours and switches learn its MAC, any cached mapping for a reused IP gets updated, and any other host already using that address will reply and reveal a conflict.

### Security

Because ARP requests are broadcast, a malicious device can reply with a false MAC address and redirect traffic. This attack is known as **ARP spoofing**. It is often used to impersonate the default gateway, which can lead to denial of service, man-in-the-middle interception, or session hijacking.

Defenses usually compare ARP replies against trusted mappings or watch for conflicting IP-to-MAC associations. On managed switches, dynamic ARP inspection can help block forged replies.
