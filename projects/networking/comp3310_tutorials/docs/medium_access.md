# Multiplexing and Medium Access

Week 3 covered how multiple senders share one medium, how frames are delimited, and the hidden terminal problem. The hands-on exercise was a UDP client and server.

## Multiplexing

- **Time-division (TDM)** splits a carrier in time. In one second, ten signals might each get 0.1 s.
- **Frequency/wavelength-division (FDM/WDM)** gives each signal its own frequency band, so they transmit in parallel.
- **Spatial-division (SDM)** uses separate physical carriers — separate wires or fibres.
- **Statistical multiplexing** doesn't reserve fixed slots. It relies on demand varying over time, so capacity is handed out as senders need it. It's common in wireless because bandwidth is scarce, and frequency hopping (as in Bluetooth) is a form of it. In this course, "statistical multiplexing" generally meant the time domain.

## Frame flags versus a length field

If a frame starts with its length and that length gets corrupted, the receiver loses sync and misreads every frame after it. A flag byte marking the start and end of each frame lets the receiver resynchronise by waiting for the next flag. A flag byte inside the payload is escaped with an escape byte — which means escape bytes in the payload need escaping too.

## Collision avoidance versus detection

- **Collision detection (CSMA/CD)** — wait for the medium to be clear, transmit, and listen while transmitting. On a collision, stop immediately, send a jam signal, and back off a random time before retrying. Binary exponential backoff sets the range: after one collision wait 0–1 slots, after two 0–3, after three 0–7, and so on.
- **Collision avoidance (CSMA/CA)** — used where you can't listen while transmitting (wireless). Wait for the medium to be clear, then wait a further random time before transmitting, so senders that were all waiting on the same busy medium don't all fire at once.

## Hidden terminals and RTS/CTS

Say A and C can both hear B but not each other. If both send to B they collide at B, and neither knows the other exists. With RTS/CTS, A sends a request-to-send to B, and B replies with a clear-to-send that both A and C hear. C hears a CTS it didn't ask for, so it knows someone it can't hear is about to transmit to B.

The CTS carries the message length N so C knows how long to stay quiet. A host newly joining the network waits the longest possible message duration before sending its first RTS, so it can't collide with a transfer already in progress.

## UDP exercise

- Sending to a server that isn't running gives `ConnectionRefusedError` — the OS gets an ICMP port unreachable back and reports it on the next socket call.
- The demo server reads at most 16 bytes per datagram while the client reads up to 1024. "Extraterrestrial" is exactly 16 ASCII characters, so it just fits. "supercalifragilisticexpialidocious" is truncated, and the client times out waiting for a reply it never gets.
- French and Mandarin text gets cut off earlier than the character count suggests because non-ASCII characters take 2–4 bytes each in UTF-8. The French message was cut at `français préf\xc3` — mid-way through a multi-byte character.
- Raising the server's read size fixes the truncation. Switching the client to send UTF-16 while the server still decodes UTF-8 produces garbage replies.
