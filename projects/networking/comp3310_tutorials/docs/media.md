# Transmission Media

Week 2 was about copper, fibre and wireless — why each degrades with distance and what you can do about it. The tutorial also introduced Wireshark and `arp`.

## Copper over distance

Data rate drops as distance increases. Cat 7 supports its rated data rate up to 100 m, whereas Cat 8 gets 40 Gb/s but only over about 30 m. Several things cause this:

- **Propagation delay.** Signals in copper travel at roughly 2/3 the speed of light, about 0.5 µs per 100 m. At 1 Gb/s that's hundreds of bits in flight on the wire, which matters for collision detection.
- **Noise.** A longer cable picks up more interference. At low frequencies (200–500 kHz) a phone line acts as an antenna and picks up AM radio.
- **Attenuation.** High frequencies are attenuated more over distance. You can see this in a home DSL connection's per-carrier SNR — high-frequency carriers might sit at 10:1 while the best low-frequency carriers are around 100000:1.
- **Skew.** In UTP, each pair is a slightly different length, so bits arrive at slightly different times. This is why pairs must be cut to the same length within a tolerance.

The fixes are differential signalling, shielding, and repeaters or amplifiers.

## dB, dBm and dBi

A bel is a base-10 logarithm of a ratio; a decibel is a tenth of that, since bels are too coarse.

- 100:1 is 2 B, or 20 dB.
- 10:1 is 1 B, or 10 dB.
- 2:1 is about 0.3 B, or 3 dB.
- 0.1:1 is −1 B, or −10 dB.

**dBm** is power relative to 1 mW — so 0 dBm is 1 mW (a reasonably safe laser pointer), 20 dBm is 100 mW, and −70 dBm is 10⁻⁷ mW. **dBi** is antenna gain relative to an isotropic radiator — how much more an antenna radiates in its best direction than one radiating equally in all directions. 20 dBi is 100× gain.

## Going further

- **Transmit more power.** Eventually there's too much power for the conductor or fibre to handle.
- **Pick a frequency the medium attenuates less.**
- **Amplify in-line.** Cheap for copper (op-amps) and for fibre (erbium-doped fibre amplifiers), but amplifiers boost noise along with the signal, so SNR degrades.
- **Regenerate.** A repeater every 50–100 km reconstructs the signal perfectly and retransmits it. This needs expensive optics and electronics, and adds delay. They're often in small unlabelled sheds with solar panels and no cooling — over the life cycle it's cheaper to run the electronics at the edge of their temperature range than to build and power a cooling system.

## Wireless transmitter limits

Physical size limits which frequencies are practical. A transmit antenna should be a decent fraction of the wavelength (around a quarter). AM radio at 666 kHz has a wavelength of about 450 m, so AM transmit masts are enormous — receivers are far less fussy, which is why a car doesn't need one. Deep-space links at around 2 GHz have a wavelength of about 15 cm, so the feed itself is small; most of the dish is a reflector that focuses the beam into a very tight direction. And in Australia, ACMA will stop you transmitting on most frequencies regardless.

## Cables

- **Coax** has a core, a dielectric, a shield and a jacket. The core carries the signal and the shield acts as ground. Thicker coax supports higher data rates but has a much larger minimum bend radius.
- **Cat 5 versus Cat 7.** Both are twisted pair; Cat 7 adds shielding per pair and overall, making it thicker and stiffer but better over distance.
- **Single-mode versus multi-mode fibre.** Single-mode is thin enough that light has only one path. Multi-mode has a wider core and many paths, which causes modal dispersion — the pulse spreads out. Graded-index multi-mode reduces this by giving the core a higher refractive index at the centre, so the shorter central path is slower and all paths arrive at roughly the same time. You can't reliably tell the two apart from the jacket; look at the core.

## Wireshark and ARP

A ping to a host with an `icmp` filter shows each echo request and reply. The first few take longer because the host first has to resolve the next hop's MAC address with ARP.

`arp -a` shows the local ARP cache — a mapping from IP addresses to MAC addresses for hosts on the same segment, plus the broadcast address mapped to `ff:ff:ff:ff:ff:ff`. IP addresses identify a host at the network layer; MAC addresses identify its interface at the link layer, and ARP is what maps one to the other. `nslookup` or `whois` on an IP from the cache tells you more about who it belongs to.
