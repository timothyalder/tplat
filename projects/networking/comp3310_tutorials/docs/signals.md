# Signals and Modulation

Week 1 covered how bits get onto a physical carrier — keying, constellations and the limits on data rate.

## Why the frequency view matters

Electronics is very good at generating and measuring sine waves. You can modify the amplitude, frequency and phase of a carrier efficiently and extract that information at the other end, far more efficiently than with on-off keying (OOK). OOK can only go faster by using narrower pulses, and at some point — sooner than you'd think — that stops being physically practical. Waves, on the other hand, can carry more data by using more frequencies and more amplitude levels.

## Bands

- **Baseband** — a single constant carrier. With two levels (OOK) you get 1 bit per symbol.
- **Passband** — a single-frequency carrier, with data encoded by ASK and PSK.
- **Broadband** — effectively many carriers across a range of frequencies, each of which can itself be ASK/PSK modulated.

## FDM versus FSK

These solve different problems. Frequency-division multiplexing (FDM) carries multiple signals in parallel; frequency-shift keying (FSK) encodes a single signal using frequency, the same way ASK uses amplitude. FSK is awkward to decode compared to ASK or PSK. FDM, comparatively, is easy to demultiplex — just use a bandpass filter — and gives a higher aggregate data rate than time-division multiplexing at the cost of more transmit energy.

## ASK with four levels

To send `01 00 11 00 10 00 01 00` with four amplitude levels, map amplitudes 0.5, 1.0, 1.5 and 2.0 to `00`, `01`, `10` and `11`. The carrier frequency stays constant and the amplitude steps through 1.0, 0.5, 2.0, 0.5, 1.5, 0.5, 1.0, 0.5.

## QAM constellations

A quadrature amplitude modulation (QAM) constellation combines ASK and PSK. Each point is a symbol: its distance from the origin is the amplitude and its angle is the phase. 16-QAM has 16 points and carries 4 bits per symbol. Neighbouring points are usually given Gray-coded bit patterns, so the most likely error — mistaking a point for its neighbour — only flips one bit.

A 35-point constellation could be built, but it's wasteful. It needs 6 bits to index, yet only uses 35 of the 64 possible 6-bit values. Constellation sizes are powers of two (4, 16, 64, 256) so every bit pattern maps to exactly one point.

## Nyquist limit

For a noiseless channel, the maximum data rate is 2 × B × log2(V) bit/s, where B is the bandwidth and V is the number of signal levels. A 1 MHz signal with 8 amplitude levels gives:

```
2 × 1 MHz × log2(8) = 6 Mb/s
```

Once noise is involved, Shannon's limit applies instead: B × log2(1 + S/N).

## Why encode bits at all

Encoding is about reliable transmission. A good line code maps bit patterns to avoid long runs of the same level and signals bits with transitions. Frequent transitions keep the sender's and receiver's clocks synchronised, and also avoid the "did the other end die?" ambiguity you get from a long flat signal.

## Hands-on

The first exercise was just getting the course's demo programs running. The useful takeaway was cleaning up a stuck server process:

```
ps a | grep python
kill <PID>
```
