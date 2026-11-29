# OSI Network Model

The Open Systems Interconnection (OSI) model is a reference framework for describing how data moves from the physical medium to the application.

Each layer has a specific responsibility and serves the layer above it while relying on the layer below it. Layers 1 through 4 focus on transporting data between hosts, while layers 5 through 7 handle interpretation, management, and presentation.

## Why Layer

Layering gives abstraction: each layer offers a generic service, so protocols can be designed independently, and it's a good guide for deciding where a given function belongs.

It's imperfect, though. Some protocols span layers, and every layer adds overhead — headers, trailers, encryption, compression and segmentation. Every device that unpacks all of that adds delay. You can limit how much each device inspects, but some deep packet inspection is still needed for security. Good design knows how much to unpack and where.
