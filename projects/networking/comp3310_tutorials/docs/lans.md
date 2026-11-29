# LANs and Layering

Week 4 covered Wi-Fi framing, the layer model, and the difference between PDUs and SDUs. The hands-on exercise was a TCP client and server, watched in Wireshark.

## Wi-Fi preambles and headers

Wi-Fi frames start with a slow, fixed-rate preamble and header. The preamble wakes the receiver up and lets it lock on before the much faster payload. The header is sent at a rate every station can decode, and says what kind of frame it is and what rate the rest is sent at — which changes dynamically because the receiver is often moving and interference varies. Frames are one of:

- **Control frames** — coordinating the medium (RTS, CTS, ACK).
- **Management frames** — longer-term state between station and access point (beacons, association).
- **Data frames** — the payload.

On a Mac, the Wireless Diagnostics sniffer can capture these and Wireshark can open the capture.

## 2.4 GHz versus 5 GHz channels

The 2.4 GHz band has 14 channels spaced 5 MHz apart, but each is about 22 MHz wide, so only three (1, 6 and 11) don't overlap. Any other combination introduces interference. The 5 GHz band has far more spectrum and its 20 MHz channels don't overlap, so allocation is much cleaner.

## Why layer, and why not too much

The layer model gives abstraction: each layer offers a generic service, so protocols can be designed independently, and it's a good guide for deciding where a given function belongs.

It's imperfect, though. Some protocols span layers, and every layer adds overhead — headers, trailers, encryption, compression and segmentation. Every device that unpacks all of that adds delay. You can limit how much each device inspects, but some deep packet inspection is still needed for security. Good design knows how much to unpack and where.

## PDUs and SDUs

Protocols exchange **protocol data units** with their peer at the same layer. A lower layer provides a **service** to the layer above, which hands it a **service data unit** through an API. So the network layer uses the link layer's service to reach a host it isn't directly connected to (A to C via B), and the transport layer uses the network layer's service to deliver its segments.

## TCP exercise

- Connecting to a server that isn't running gives `ConnectionRefusedError`.
- The demo's `slowSend` writes one byte every 0.1 s, so Wireshark shows one TCP segment per byte. The receiver's `readLine` still assembles them into a single line, so the output looks identical to a normal write — it's just much slower. A normal write sends the whole line in one segment. TCP is a byte stream, so packet boundaries are invisible to the reader; UDP, comparatively, delivers each datagram whole.
- Piping in a large lorem ipsum file, each line is big enough to need two segments. The client sends two segments, the server ACKs them, the server sends the echoed reply in two segments, and the client ACKs those.
- Typing interactively, the client only sends `BYE` on Ctrl-D. With a file on stdin it reaches EOF and sends `BYE` on its own.
