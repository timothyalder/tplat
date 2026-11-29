# Routing

Week 9 covered MQTT's design choices and then routing — unicast, broadcast and multicast, sink trees, and the trade-off between link-state and distance-vector algorithms.

## Why MQTT is compact

MQTT runs over TCP, so it isn't as lean as something over UDP — there's still the three-way handshake. Rather than text headers like HTTP, though, MQTT packets use a compact binary encoding. That makes raw packets hard to read, but tools like Wireshark decode them, so the protocol doesn't need to be human-readable to be debuggable. Simplicity matters because MQTT mostly runs on IoT devices with very limited compute and power.

## QoS levels

- **QoS 0** — fire and forget. No guarantee of delivery.
- **QoS 1** — at least once. The sender retransmits until it gets a PUBACK, so if the ACK is lost the receiver can get duplicates.
- **QoS 2** — exactly once, via a four-step exchange (PUBLISH, PUBREC, PUBREL, PUBCOMP). The receiver doesn't pass the message on until the release step.

QoS is set separately on each side of the broker because publisher and subscriber are independent clients — a sensor might publish at QoS 0 while a logger subscribes at QoS 2.

## Retained messages

A retained message is sent to new subscribers as soon as they subscribe. A topic holds at most one retained message. It's useful when messages are published infrequently and subscribers come and go — for metadata about the topic, or the latest reading. For example, with weather data published once a day, retain means a new subscriber doesn't have to wait a day for its first value.

## Unicast, broadcast and multicast

- **Unicast** — one source to one destination. The normal case.
- **Broadcast** — one source to everyone on a network segment.
- **Multicast** — one source to a set of subscribers. Hosts join a group with IGMP, and routers have to build a distribution tree, duplicate packets at branch points, and keep the tree current as paths change. It's a lot of extra work for routers, which is why multicast is rare across the internet.

## Source and sink trees

Both are sets of optimal paths. A source tree is the optimal paths **from** one node to every other node; a sink tree is the optimal paths **to** one node from every other node. "Optimal" depends on the metric — hop count, MTU, available bandwidth, or an arbitrary (or real, if you're renting the links) cost per link.

## Path optimality

Any sub-path of a shortest path is itself a shortest path. If it weren't, there'd be a shorter route between those two points, and the overall shortest path would use it instead.

## Dijkstra versus distance-vector

Dijkstra's algorithm works outward from a source to find optimal paths, but it needs the whole topology — every node and link. That doesn't scale. In distance-vector (Bellman-Ford), each router only tells its neighbours its current best distances, and a router updates its table whenever a neighbour offers a shorter route. No router needs the whole graph, so it scales much better. BGP, which routes the internet, is a path-vector protocol built on the same idea.
