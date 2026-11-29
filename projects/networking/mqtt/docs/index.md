# MQTT

MQTT is the most common open IoT protocol being deployed today. It uses a publisher/subscriber model,
allowing for an almost-unbounded number of sources to publish information, each at their own rate, and
subscribers to receive information as desired. As such, it is designed to provide high-performance
communication mechanisms, with minimal delays and excellent scaling performance.

## Design

MQTT runs over TCP, so it isn't as lean as something over UDP — there's still the three-way handshake. Rather than text headers like HTTP, though, MQTT packets use a compact binary encoding. That makes raw packets hard to read, but tools like Wireshark decode them, so the protocol doesn't need to be human-readable to be debuggable. Simplicity matters because MQTT mostly runs on IoT devices with very limited compute and power.

## Topics

You don't need to create a topic — publishing to it is enough. `#` matches any number of levels below a point, and `+` matches exactly one level. With the Mosquitto command-line clients against the public test broker:

```
mosquitto_pub -h test.mosquitto.org -t 3310/<id>/somedir -m "Hello World"
mosquitto_sub -h test.mosquitto.org -t 3310/<id>/#
mosquitto_sub -h test.mosquitto.org -t 3310/+/lights/<room>/#
```

## QoS Levels

- **QoS 0** — fire and forget. No guarantee of delivery.
- **QoS 1** — at least once. The sender retransmits until it gets a PUBACK, so if the ACK is lost the receiver can get duplicates.
- **QoS 2** — exactly once, via a four-step exchange (PUBLISH, PUBREC, PUBREL, PUBCOMP). The receiver doesn't pass the message on until the release step.

QoS is set separately on each side of the broker because publisher and subscriber are independent clients — a sensor might publish at QoS 0 while a logger subscribes at QoS 2.

## Retained Messages

A retained message is sent to new subscribers as soon as they subscribe. A topic holds at most one retained message. It's useful when messages are published infrequently and subscribers come and go — for metadata about the topic, or the latest reading. For example, with weather data published once a day, retain means a new subscriber doesn't have to wait a day for its first value.

## On the Wire

With an `mqtt` display filter in Wireshark, a single `mosquitto_pub` shows up as four MQTT packets over one TCP connection:

1. Connect Command, client to broker.
1. Connect Ack, broker to client.
1. Publish Message, carrying the topic and payload.
1. Disconnect Req.

A subscriber holds its own TCP connection open and the broker pushes Publish messages down it as they arrive.
