# MQTT on the Wire

Week 8 introduced the MQTT tooling used for the third assignment ([MQTT](../../mqtt/docs/index.md)), using the Mosquitto command-line clients against the public test broker.

## Publishing and subscribing

With Mosquitto installed through Homebrew, the clients live in `/usr/local/opt/mosquitto/bin`.

```
mosquitto_pub -h test.mosquitto.org -t 3310/<id>/somedir -m "Hello World"
mosquitto_sub -h test.mosquitto.org -t 3310/<id>/#
```

You don't need to create a topic — publishing to it is enough. `#` matches any number of levels below a point, and `+` matches exactly one level. So every light from every student, and every light in a particular room, are:

```
mosquitto_sub -h test.mosquitto.org -t 3310/+/lights/#
mosquitto_sub -h test.mosquitto.org -t 3310/+/lights/<room>/#
```

To unsubscribe, kill the `mosquitto_sub` process.

## In Wireshark

With an `mqtt` display filter, a single `mosquitto_pub` shows up as four MQTT packets over one TCP connection:

1. Connect Command, client to broker.
1. Connect Ack, broker to client.
1. Publish Message, carrying the topic and payload.
1. Disconnect Req.

A subscriber holds its own TCP connection open and the broker pushes Publish messages down it as they arrive.
