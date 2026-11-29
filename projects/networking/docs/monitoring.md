# Network Monitoring

Monitoring answers two questions: where a problem is, and whether it's new. Views across space locate a bottleneck. Views over time tell you whether a problem is new, recurring or a long-term trend.

## Limits of End-to-End Feedback

TCP and ICMP only give feedback about the path between two hosts that are talking to each other. You can't see congestion elsewhere without opening a connection over that path — and probing the whole network to find congestion would just make it worse.

## SNMP

SNMP uses a manager–agent model. Agents run on routers, switches, servers and printers, collect management data, and answer the manager's queries or push traps when something happens. It solves the problem of seeing inside network elements that aren't on your path, and it gives a standard data format you don't have to parse per vendor.

The data is a tree of key–value pairs, often tables whose size you don't know ahead of time. `GetNext` returns the entry after a given key, so you can walk a table without knowing its size.

With SNMP you can query your own devices and get standardised answers. You can't query anyone else's devices, and on its own it doesn't fix congestion or change routing — it tells you which router is busiest, not what to do about it. Use SNMPv3, since earlier versions send community strings in the clear.

## Beyond Your Own Network

Operators don't expose their network internals, so you only see the part you control. The workaround is vantage points that others offer from the outside — looking glass servers, which let you query routing state from a point in someone else's network, and network probes deployed across many networks to measure performance from many places.

For capturing and inspecting the traffic itself, see [Network Traffic Analysis](./analysis/index.md).
