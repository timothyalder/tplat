# Physical Layer

The physical layer defines the electrical, mechanical, and procedural interface to the transmission medium. It covers connectors, signalling, line coding, frequencies, and other low-level transmission details.

## Signals and Modulation

Electronics is very good at generating and measuring sine waves. You can modify the amplitude, frequency and phase of a carrier efficiently and extract that information at the other end, far more efficiently than with on-off keying (OOK). OOK can only go faster by using narrower pulses, and at some point — sooner than you'd think — that stops being physically practical. Waves, on the other hand, can carry more data by using more frequencies and more amplitude levels.

### Bands

- **Baseband** — a single constant carrier. With two levels (OOK) you get 1 bit per symbol.
- **Passband** — a single-frequency carrier, with data encoded by ASK and PSK.
- **Broadband** — effectively many carriers across a range of frequencies, each of which can itself be ASK/PSK modulated.

### FDM versus FSK

These solve different problems. Frequency-division multiplexing (FDM) carries multiple signals in parallel; frequency-shift keying (FSK) encodes a single signal using frequency, the same way ASK uses amplitude. FSK is awkward to decode compared to ASK or PSK. FDM, comparatively, is easy to demultiplex — just use a bandpass filter — and gives a higher aggregate data rate than time-division multiplexing at the cost of more transmit energy.

### ASK with four levels

To send `01 00 11 00 10 00 01 00` with four amplitude levels, map amplitudes 0.5, 1.0, 1.5 and 2.0 to `00`, `01`, `10` and `11`. The carrier frequency stays constant and the amplitude steps through 1.0, 0.5, 2.0, 0.5, 1.5, 0.5, 1.0, 0.5.

### QAM constellations

A quadrature amplitude modulation (QAM) constellation combines ASK and PSK. Each point is a symbol: its distance from the origin is the amplitude and its angle is the phase. 16-QAM has 16 points and carries 4 bits per symbol. Neighbouring points are usually given Gray-coded bit patterns, so the most likely error — mistaking a point for its neighbour — only flips one bit.

A 35-point constellation could be built, but it's wasteful. It needs 6 bits to index, yet only uses 35 of the 64 possible 6-bit values. Constellation sizes are powers of two (4, 16, 64, 256) so every bit pattern maps to exactly one point.

### Nyquist and Shannon limits

For a noiseless channel, the maximum data rate is 2 × B × log2(V) bit/s, where B is the bandwidth and V is the number of signal levels. A 1 MHz signal with 8 amplitude levels gives:

```
2 × 1 MHz × log2(8) = 6 Mb/s
```

Once noise is involved, Shannon's limit applies instead: B × log2(1 + S/N).

### Line coding

Encoding is about reliable transmission. A good line code maps bit patterns to avoid long runs of the same level and signals bits with transitions. Frequent transitions keep the sender's and receiver's clocks synchronised, and also avoid the "did the other end die?" ambiguity you get from a long flat signal.

## Transmission Media

### Copper over distance

Data rate drops as distance increases. Cat 7 supports its rated data rate up to 100 m, whereas Cat 8 gets 40 Gb/s but only over about 30 m. Several things cause this:

- **Propagation delay.** Signals in copper travel at roughly 2/3 the speed of light, about 0.5 µs per 100 m. At 1 Gb/s that's hundreds of bits in flight on the wire, which matters for collision detection.
- **Noise.** A longer cable picks up more interference. At low frequencies (200–500 kHz) a phone line acts as an antenna and picks up AM radio.
- **Attenuation.** High frequencies are attenuated more over distance. You can see this in a home DSL connection's per-carrier SNR — high-frequency carriers might sit at 10:1 while the best low-frequency carriers are around 100000:1.
- **Skew.** In UTP, each pair is a slightly different length, so bits arrive at slightly different times. This is why pairs must be cut to the same length within a tolerance.

The fixes are differential signalling, shielding, and repeaters or amplifiers. The [Last-Mile Network Design](../../last_mile/docs/index.md) report works through these limits for a real copper line.

### dB, dBm and dBi

A bel is a base-10 logarithm of a ratio; a decibel is a tenth of that, since bels are too coarse.

- 100:1 is 2 B, or 20 dB.
- 10:1 is 1 B, or 10 dB.
- 2:1 is about 0.3 B, or 3 dB.
- 0.1:1 is −1 B, or −10 dB.

**dBm** is power relative to 1 mW — so 0 dBm is 1 mW (a reasonably safe laser pointer), 20 dBm is 100 mW, and −70 dBm is 10⁻⁷ mW. **dBi** is antenna gain relative to an isotropic radiator — how much more an antenna radiates in its best direction than one radiating equally in all directions. 20 dBi is 100× gain.

### Going further

- **Transmit more power.** Eventually there's too much power for the conductor or fibre to handle.
- **Pick a frequency the medium attenuates less.**
- **Amplify in-line.** Cheap for copper (op-amps) and for fibre (erbium-doped fibre amplifiers), but amplifiers boost noise along with the signal, so SNR degrades.
- **Regenerate.** A repeater every 50–100 km reconstructs the signal perfectly and retransmits it. This needs expensive optics and electronics, and adds delay. They're often in small unlabelled sheds with solar panels and no cooling — over the life cycle it's cheaper to run the electronics at the edge of their temperature range than to build and power a cooling system.

### Wireless transmitter limits

Physical size limits which frequencies are practical. A transmit antenna should be a decent fraction of the wavelength (around a quarter). AM radio at 666 kHz has a wavelength of about 450 m, so AM transmit masts are enormous — receivers are far less fussy, which is why a car doesn't need one. Deep-space links at around 2 GHz have a wavelength of about 15 cm, so the feed itself is small; most of the dish is a reflector that focuses the beam into a very tight direction. And in Australia, ACMA will stop you transmitting on most frequencies regardless.

### Cables

- **Coax** has a core, a dielectric, a shield and a jacket. The core carries the signal and the shield acts as ground. Thicker coax supports higher data rates but has a much larger minimum bend radius.
- **Cat 5 versus Cat 7.** Both are twisted pair; Cat 7 adds shielding per pair and overall, making it thicker and stiffer but better over distance.
- **Single-mode versus multi-mode fibre.** Single-mode is thin enough that light has only one path. Multi-mode has a wider core and many paths, which causes modal dispersion — the pulse spreads out. Graded-index multi-mode reduces this by giving the core a higher refractive index at the centre, so the shorter central path is slower and all paths arrive at roughly the same time. You can't reliably tell the two apart from the jacket; look at the core.
