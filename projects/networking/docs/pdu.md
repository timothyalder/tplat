# Protocol Data Unit

A protocol data unit (PDU) is a single unit of information transmitted among peer entities of a computer network.

```mermaid
flowchart LR

subgraph Bit
    Physical
end

subgraph Frame
    Link
end

subgraph Packet
    Network
end

subgraph Segment[Segment / Datagram]
    Transport
end

subgraph Data
    Session
    Presentation
    Application
end

Bit --> Frame --> Packet --> Segment --> Data
```

## PDUs and SDUs

Protocols exchange **protocol data units** with their peer at the same layer. A lower layer provides a **service** to the layer above, which hands it a **service data unit** through an API. So the network layer uses the link layer's service to reach a host it isn't directly connected to (A to C via B), and the transport layer uses the network layer's service to deliver its segments.
