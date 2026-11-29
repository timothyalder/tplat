# Transport Layer

The transport layer provides end-to-end communication services for applications. It handles connection-oriented communication, reliability, flow control, congestion control, and multiplexing.

* Connection-oriented communication.
* In-order delivery.
* Reliability.
* Flow control.
* Congestion control.
* Multiplexing.

## TCP vs. UDP

The Transmission Control Protocol (TCP) ([RFC 793](https://tools.ietf.org/html/rfc793)) and User Datagram Protocol (UDP) ([RFC 768](https://tools.ietf.org/html/rfc768)) reside at the transport layer.

| Characteristic | TCP | UDP |
| --- | --- | --- |
| Transmission | Connection-oriented | Connectionless. |
| Connection establishment | Uses a three-way handshake. | Does not verify that the destination is listening. |
| Data delivery | Stream-based. | Packet-based. |
| Receipt of data | Uses sequence and acknowledgment numbers. | Does not track receipt. |
| Speed | More overhead, but reliable. | Faster, but unreliable. |

## Ports

Ports let one host run many transport-layer conversations at once — without them, the OS wouldn't know which socket an incoming segment belongs to. [NAT](./network.md#nat) also reuses them to share one public address between many hosts.

## TCP

TCP uses flags in the header. The three flags worth remembering first are SYN, ACK, and FIN.

```mermaid
---
title: "TCP Packet"
---
packet
0-15: "Source Port"
16-31: "Destination Port"
32-63: "Sequence Number"
64-95: "Acknowledgment Number"
96-99: "Data Offset"
100-105: "Reserved"
106: "URG"
107: "ACK"
108: "PSH"
109: "RST"
110: "SYN"
111: "FIN"
112-127: "Window"
128-143: "Checksum"
144-159: "Urgent Pointer"
160-191: "(Options and Padding)"
192-255: "Data (variable length)"
```

TCP is established through a three-way handshake. First, the client sends a synchronisation packet that establishes a starting sequence number. Window size, maximum segment size, and selective acknowledgements are also negotiated here.

The server responds with a packet that includes a SYN flag for sequence number negotiation and an ACK flag to acknowledge the received SYN packet. It can also include any TCP option changes it requires in the header options field.

The client then sends a TCP packet with an ACK flag to confirm the negotiation.

```mermaid
sequenceDiagram
    Client->>Server: SYN
    Server-->>Client: SYN + ACK
    Client-)Server: ACK
```

```mermaid
sequenceDiagram
    Client->>Server: FIN + ACK
    Server-->>Client: FIN + ACK
    Client-)Server: ACK
```

### Byte streams

TCP is a byte stream, so segment boundaries are invisible to the reader. A client that writes one byte every 0.1 s shows up in Wireshark as one segment per byte, but the server's `readLine` still assembles them into a single line — the output looks identical to a normal write, just slower. A line too big for one segment is sent as two, and each side ACKs both.

Connecting to a port with nothing listening gives `ConnectionRefusedError`.

### Timeouts and retries

A client blocked on a read from a server that has stopped replying hangs forever. Setting a socket read timeout (`socket.settimeout` in Python) lets the client detect the stall and carry on, and re-sending the request on timeout recovers a lost request. A real client should back off progressively between retries and eventually give up, since the failure may be permanent.

### Selective acknowledgement

TCP keeps the pipe full, so many segments are in flight at once. With only cumulative ACKs, a single loss means the receiver keeps ACKing the last in-order byte, and the sender can't tell what arrived after the gap — it may end up retransmitting everything from the loss onward. Selective acknowledgement (SACK) lets the receiver say exactly which ranges it has ("missing segment 2, but I've got 3–1000"), so the sender retransmits only the missing segment and carries on.

## Congestion

Congestion happens at routers, when traffic arrives faster than it can leave — say 10 Mb/s in and 1 Mb/s out. The output queue fills, and once it's full packets are dropped. It's caused by too many hosts competing for the same link, which is why one device can see congestion on its path while others, on different paths, don't.

Throughput counts every packet delivered. Goodput only counts useful data — it excludes retransmissions and protocol overhead.

Congestion shows up as:

* **Lost packets** — the host gets no ACK.
* **Rising latency** — usually noticed by the host as RTT increases.
* **Full queues** — noticed by the router.
* **ECN** — a router marks the Explicit Congestion Notification bits on packets passing through a congested queue. It doesn't mean you're causing the congestion, only that there's congestion on the path. The receiver echoes it back to the sender in its TCP ACKs ("ACK, and please slow down").

When it detects congestion, a router sets ECN on outgoing packets or drops packets, and a host slows down. Neither should generate new packets — more traffic is the last thing a congested network needs, which is why there's no ICMP "congestion" message.

## UDP

UDP is connectionless and message-oriented. It does not guarantee delivery, ordering, or retransmission, which keeps the protocol lightweight.

Each datagram is delivered whole or not at all, so the receiver's buffer size matters. A server that reads at most 16 bytes per datagram silently truncates anything longer — "Extraterrestrial" is exactly 16 ASCII characters and just fits, while "supercalifragilisticexpialidocious" is cut off. Non-ASCII text is cut off earlier than its character count suggests, because those characters take 2–4 bytes each in UTF-8; a French message was cut at `français préf\xc3`, midway through a multi-byte character.

Sending to a port with nothing listening gives `ConnectionRefusedError` — the OS gets an ICMP port unreachable back and reports it on the next socket call.
