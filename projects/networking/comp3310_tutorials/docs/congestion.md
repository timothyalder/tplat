# Congestion and Measurement

Week 10 covered where congestion happens, how hosts and routers detect it, and what SNMP can and can't tell you.

## Where congestion happens

Congestion happens at routers, when traffic arrives faster than it can leave — say 10 Mb/s in and 1 Mb/s out. The output queue fills, and once it's full packets are dropped. It's caused by too many hosts competing for the same link, which is why one device can see congestion on its path while others, on different paths, don't.

## Throughput and goodput

Throughput counts every packet delivered. Goodput only counts useful data — it excludes retransmissions and protocol overhead.

## Detecting congestion

- **Lost packets** — the host gets no ACK.
- **Rising latency** — usually noticed by the host as RTT increases.
- **Full queues** — noticed by the router.
- **ECN** — a router marks the Explicit Congestion Notification bits on packets passing through a congested queue. It doesn't mean you're causing the congestion, only that there's congestion on the path. The receiver echoes it back to the sender in its TCP ACKs ("ACK, and please slow down").

When it detects congestion, a router sets ECN on outgoing packets or drops packets, and a host slows down. Neither should generate new packets — more traffic is the last thing a congested network needs, which is why there's no ICMP "congestion" message.

## SACK

TCP keeps the pipe full, so many segments are in flight at once. With only cumulative ACKs, a single loss means the receiver keeps ACKing the last in-order byte, and the sender can't tell what arrived after the gap — it may end up retransmitting everything from the loss onward. Selective acknowledgement lets the receiver say exactly which ranges it has ("missing segment 2, but I've got 3–1000"), so the sender retransmits only the missing segment and carries on.

## Why end-to-end feedback isn't enough

TCP and ICMP only give feedback about the path between two hosts that are talking to each other. You can't see congestion elsewhere without opening a connection over that path — and probing the whole network to find congestion would just make it worse.

## SNMP

SNMP uses a manager–agent model. Agents run on routers, switches, servers and printers, collect management data, and answer the manager's queries or push traps when something happens. It solves the problem of seeing inside network elements that aren't on your path, and it gives a standard data format you don't have to parse per vendor.

The data is a tree of key–value pairs, often tables whose size you don't know ahead of time. `GetNext` returns the entry after a given key, so you can walk a table without knowing its size.

With SNMP you can query your own devices and get standardised answers. You can't query anyone else's devices, and on its own it doesn't fix congestion or change routing — it tells you which router is busiest, not what to do about it.

## Why it doesn't scale across the internet

Operators don't expose their network internals, so you only see the part you control. The workaround is vantage points that others offer from the outside — looking glass servers, which let you query routing state from a point in someone else's network, and network probes deployed across many networks to measure performance from many places.
