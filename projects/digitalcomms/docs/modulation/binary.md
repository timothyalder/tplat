# Binary Modulation

Binary modulation sends one bit per signalling interval of $T_b$ seconds (the bit period). Two waveforms $s_1(t)$ and $s_2(t)$, both derived from the same sinusoidal carrier, represent the two bit values. The convention used throughout these notes is:

- bit `0` → $s_1(t)$
- bit `1` → $s_2(t)$

$T_b$ sets the bit rate $R = 1/T_b$, and also sets the bandwidth needed (see [Bandwidth of BPSK](#bandwidth-of-bpsk)).

The three schemes below each vary one property of the carrier: amplitude (BASK), phase (BPSK) or frequency (BFSK). All analysis uses the [signal space](./index.md) tools.

## Carrier energy

All three schemes use pulses of the form $\sqrt{2E_b/T_b}\cos(2\pi f_c t)$ on $[0, T_b]$. Its energy is

$$
\int_0^{T_b} \frac{2E_b}{T_b} \cos^2(2\pi f_c t)\, dt = \frac{2E_b}{T_b} \int_0^{T_b} \frac{1 + \cos(4\pi f_c t)}{2}\, dt = E_b
$$

assuming $f_c T_b$ is an integer, so the double-frequency term integrates over whole cycles to zero. In practice $f_c \gg 1/T_b$ (e.g. $f_c = 1$ GHz and $T_b = 1\ \mu$s gives 1000 carrier cycles per bit), so this holds well even when not exact.

The unit-energy basis function obtained by normalising this pulse is

$$
\Psi_1(t) = \begin{cases} \sqrt{2/T_b}\, \cos(2\pi f_c t) & 0 \le t \le T_b \\ 0 & \text{otherwise} \end{cases}
$$

## BASK (on–off keying)

Binary amplitude shift keying switches the carrier on or off:

$$
s_1(t) = \sqrt{\frac{2E_b}{T_b}} \cos(2\pi f_c t), \qquad s_2(t) = 0, \qquad 0 \le t \le T_b
$$

- One basis function, $\Psi_1(t)$. Vectors: $\mathbf{s}_1 = [\sqrt{E_b}]$, $\mathbf{s}_2 = [0]$.
- Energies $E_1 = E_b$, $E_2 = 0$, so with equally likely bits $E_{\text{ave}} = E_b / 2$.
- Distance $d_{1,2} = \sqrt{E_b}$.

BASK is common in optical links, where a laser or LED emitting photons for a bit period is "on" and emitting nothing is "off".

## BPSK

Binary phase shift keying sends the carrier with a 180° phase shift for bit `1`:

$$
s_1(t) = \sqrt{\frac{2E_b}{T_b}} \cos(2\pi f_c t), \qquad s_2(t) = \sqrt{\frac{2E_b}{T_b}} \cos(2\pi f_c t + \pi) = -s_1(t)
$$

- Still one basis function $\Psi_1(t)$. Vectors: $\mathbf{s}_1 = [\sqrt{E_b}]$, $\mathbf{s}_2 = [-\sqrt{E_b}]$.
- Both signals have energy $E_b$, so $E_{\text{ave}} = E_b$.
- Distance $d_{1,2} = 2\sqrt{E_b}$.

BPSK can be viewed as a version of BASK with antipodal amplitudes. Some texts map bit `1` to $+\sqrt{E_b}$ instead; the geometry is identical, only the labelling differs.

### Equivalent representations

The same 1D constellation can be scaled in whichever way is convenient:

| Representation | Points | Distance | $E_{\text{ave}}$ | Useful for |
| --- | --- | --- | --- | --- |
| Standard | $\pm\sqrt{E_b}$ | $2\sqrt{E_b}$ | $E_b$ | Linking to physical bit energy |
| Canonical (normalised) | $\pm 1$ | $2$ | $1$ | Comparing schemes at equal energy |
| Distance-based | $\pm d/2$ | $d$ | $d^2/4$ | Expressing everything in terms of $d$, which drives error rate |
| General | $\pm A$ | $2A$ | $A^2$ | Arbitrary scaling |

### Implementation

```mermaid
flowchart LR
    B[Bits] --> P["Baseband: rectangular pulse g(t), amplitude ±√(2Eb/Tb)"]
    P --> X((×))
    C["cos(2πfct)"] --> X
    X --> S["s(t)"]
```

The baseband stage produces a rectangular pulse $g(t)$ of height $\pm\sqrt{2E_b/T_b}$ each bit period. The passband stage multiplies by the carrier to shift it up to $f_c$.

## BFSK

Binary frequency shift keying uses two different carrier frequencies:

$$
s_1(t) = \sqrt{\frac{2E_b}{T_b}} \cos(2\pi f_1 t), \qquad s_2(t) = \sqrt{\frac{2E_b}{T_b}} \cos(2\pi f_2 t), \qquad 0 \le t \le T_b
$$

for example $f_1 = 1$ GHz and $f_2 = 1.05$ GHz, with both $f_1 T_b$ and $f_2 T_b$ integers.

The two signals are orthogonal:

$$
\langle s_1, s_2 \rangle = \frac{2E_b}{T_b} \int_0^{T_b} \cos(2\pi f_1 t) \cos(2\pi f_2 t)\, dt = \frac{E_b}{T_b} \int_0^{T_b} \left[ \cos(2\pi (f_1 + f_2) t) + \cos(2\pi (f_1 - f_2) t) \right] dt = 0
$$

provided $(f_1 + f_2)$ and $(f_1 - f_2)$ both fit a whole number of cycles in $T_b$. So BFSK needs **two** dimensions:

- Basis: $\Psi_1(t) = \sqrt{2/T_b}\cos(2\pi f_1 t)$, $\Psi_2(t) = \sqrt{2/T_b}\cos(2\pi f_2 t)$.
- Vectors: $\mathbf{s}_1 = [\sqrt{E_b}, 0]$, $\mathbf{s}_2 = [0, \sqrt{E_b}]$.
- $E_1 = E_2 = E_{\text{ave}} = E_b$.
- Distance $d_{1,2} = \sqrt{2E_b}$.

## Side-by-side

| Scheme | Dimensions | $E_{\text{ave}}$ | $d$ | $d^2 / E_{\text{ave}}$ |
| --- | --- | --- | --- | --- |
| BASK | 1 | $E_b/2$ | $\sqrt{E_b}$ | 2 |
| BPSK | 1 | $E_b$ | $2\sqrt{E_b}$ | 4 |
| BFSK | 2 | $E_b$ | $\sqrt{2E_b}$ | 2 |

The ratio $d^2/E_{\text{ave}}$ measures how much separation each unit of average energy buys. BPSK is twice as good as BASK and BFSK, and BFSK also uses two carrier frequencies, which costs extra bandwidth. That is why BFSK is less popular than BASK and BPSK.

Applications:

- BASK: optical communications.
- BPSK: the lowest-rate option in Wi-Fi (IEEE 802.11).
- BFSK: early telephone-line modems, which sent one of two tones.

## Bandwidth of BPSK

The BPSK baseband pulse is a rectangle of width $T_b$, whose Fourier transform is a sinc with first nulls at $\pm 1/T_b$. Defining bandwidth as the width of the main lobe out to the first null:

- Baseband bandwidth: $1/T_b$.
- Passband bandwidth (after shifting to $\pm f_c$, which mirrors the spectrum around the carrier): $2/T_b$.

Either way, bandwidth is inversely proportional to the bit duration: higher data rates need more bandwidth.

Real systems avoid rectangular pulses, because the sinc spectrum leaks energy well outside the band of interest and the waveform jumps abruptly between bits. Smoother pulse shapes such as the raised-cosine are used instead.
