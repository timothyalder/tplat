# QPSK and M-ary PSK

BFSK doubles the bandwidth of BPSK by using a second carrier frequency, which could instead carry a second bit stream. QPSK gets two bit streams without any extra bandwidth by using two orthogonal carriers at the **same** frequency: $\cos(2\pi f_c t)$ and $\sin(2\pi f_c t)$. M-ary PSK then generalises from 4 phases to $M$.

## Symbols and bits

An $M$-ary scheme has $M = 2^k$ constellation points, called **symbols**, each carrying $k = \log_2 M$ bits.

- Each symbol lasts $T_s$ seconds, the **symbol period**.
- The **bit period** is the average time per bit, $T_b = T_s / \log_2 M$, so $T_s = T_b \log_2 M$.
- The raw data rate is $R = 1/T_b$.
- $E_s$ is the energy per symbol and $E_b = E_s / \log_2 M$ the energy per bit.

## QPSK basis

Sine and cosine are orthogonal over whole cycles, since $\int_0^{2\pi} \cos x \sin x\, dx = \tfrac{1}{2} \int_0^{2\pi} \sin 2x\, dx = 0$. Normalising each gives two orthonormal basis functions on $[0, T_s]$:

$$
\Psi_1(t) = \sqrt{\frac{2}{T_s}} \cos(2\pi f_c t), \qquad \Psi_2(t) = \sqrt{\frac{2}{T_s}} \sin(2\pi f_c t)
$$

with $\langle \Psi_1, \Psi_2 \rangle = \frac{2}{T_s}\int_0^{T_s} \tfrac{1}{2}\sin(4\pi f_c t)\, dt = 0$ when $T_s$ spans a whole number of cycles.

## QPSK constellation

Two bits per symbol gives four points, one per quadrant, all at radius $\sqrt{E_s}$:

| $m$ | Bits | $\mathbf{s}_m$ | Phase |
| --- | --- | --- | --- |
| 1 | `00` | $\left[\sqrt{E_s/2},\ \sqrt{E_s/2}\right]$ | $\pi/4$ |
| 2 | `01` | $\left[-\sqrt{E_s/2},\ \sqrt{E_s/2}\right]$ | $3\pi/4$ |
| 3 | `11` | $\left[-\sqrt{E_s/2},\ -\sqrt{E_s/2}\right]$ | $5\pi/4$ |
| 4 | `10` | $\left[\sqrt{E_s/2},\ -\sqrt{E_s/2}\right]$ | $7\pi/4$ |

Expanding $\mathbf{s}_1$ with the identity $\cos A \cos B + \sin A \sin B = \cos(A - B)$:

$$
s_1(t) = \sqrt{\frac{E_s}{2}}\Psi_1(t) + \sqrt{\frac{E_s}{2}}\Psi_2(t) = \sqrt{\frac{2E_s}{T_s}}\left[\cos\tfrac{\pi}{4}\cos(2\pi f_c t) + \sin\tfrac{\pi}{4}\sin(2\pi f_c t)\right] = \sqrt{\frac{2E_s}{T_s}} \cos\left(2\pi f_c t - \frac{\pi}{4}\right)
$$

and in general

$$
s_m(t) = \sqrt{\frac{2E_s}{T_s}} \cos\left(2\pi f_c t - \frac{(2m-1)\pi}{4}\right), \qquad m = 1, 2, 3, 4
$$

So all four signals are the same carrier with different phases. Expanding back out:

$$
s_m(t) = \underbrace{\sqrt{\frac{2E_s}{T_s}}\cos\frac{(2m-1)\pi}{4}}_{\text{in-phase, } I} \cos(2\pi f_c t) + \underbrace{\sqrt{\frac{2E_s}{T_s}}\sin\frac{(2m-1)\pi}{4}}_{\text{quadrature, } Q} \sin(2\pi f_c t)
$$

Whatever multiplies the cosine is the **in-phase (I)** component; whatever multiplies the sine is the **quadrature (Q)** component.

## QPSK as two BPSKs

Because the I and Q coefficients are each $\pm\sqrt{E_s/T_s}$, QPSK is just two independent BPSK streams on orthogonal carriers:

```mermaid
flowchart LR
    B[Bits] --> SP[Serial to parallel]
    SP -->|1st bit| PI["Pulse ±√(Es/Ts)"]
    SP -->|2nd bit| PQ["Pulse ±√(Es/Ts)"]
    PI --> MI((×))
    PQ --> MQ((×))
    CI["cos(2πfct)"] --> MI
    CQ["sin(2πfct)"] --> MQ
    MI --> SUM((+))
    MQ --> SUM
    SUM --> S["s(t)"]
```

In the time domain, consecutive symbols show phase jumps of $\pi/2$ or $\pi$ at symbol boundaries.

## QPSK characterisation

- Energy: $E_m = E_s/2 + E_s/2 = E_s$ for every symbol, so $E_{\text{ave}} = E_s$.
- Nearest neighbours (adjacent quadrants): $d = 2\sqrt{E_s/2} = \sqrt{2E_s}$.
- Diagonal pairs: $d = 2\sqrt{E_s}$.
- So $d_{\min} = \sqrt{2E_s}$.

Exercises from the same constellation in other scalings:

- **Distance-based**: points at $(\pm d/2, \pm d/2)$, so each has energy $d^2/2$.
- **General**: points at $(\pm A, \pm A)$, so energy $2A^2$, $d_{\min} = 2A$ and the diagonal distance is $2\sqrt{2}A$.

## Gray mapping

Noise moves the received point away from the transmitted symbol, and the most likely error is to a **nearest** neighbour. If $\mathbf{s}_1$ is sent, confusing it with $\mathbf{s}_2$ or $\mathbf{s}_4$ is far more likely than with $\mathbf{s}_3$. To minimise bit errors, adjacent symbols should differ in as few bits as possible.

**Gray mapping** labels the constellation so that nearest neighbours differ in exactly one bit. The QPSK labelling above (`00`, `01`, `11`, `10` going around) is Gray.

A Gray code for $k$ bits can be built by reflection:

1. Start with `0` and `1` for the rightmost bit.
1. To add a bit, mirror the existing list below itself, set the new leftmost bit to `0` above the mirror and `1` below.
1. Repeat until $k$ bits are determined.

For $k = 3$ this gives `000, 001, 011, 010, 110, 111, 101, 100`, which is the order the labels go around the 8-PSK circle.

## M-ary PSK

Replacing 4 by $M$ in the QPSK formula:

$$
s_m(t) = \sqrt{\frac{2E_s}{T_s}} \cos\left(2\pi f_c t - \frac{(2m-1)\pi}{M}\right), \qquad m = 1, \dots, M
$$

$M$ is a power of two (8-PSK, 16-PSK, ...). BPSK and QPSK are the $M = 2$ and $M = 4$ cases. Information is carried only in the phase; every symbol has the same amplitude.

Regardless of $M$, only two basis functions are needed ($\Psi_1$ and $\Psi_2$ as above), and

$$
\mathbf{s}_m = \left[\sqrt{E_s}\cos\frac{(2m-1)\pi}{M},\ \sqrt{E_s}\sin\frac{(2m-1)\pi}{M}\right]
$$

so the symbols are equally spaced on a circle of radius $\sqrt{E_s}$. The I and Q pulse amplitudes are $\sqrt{2E_s/T_s}\cos\frac{(2m-1)\pi}{M}$ and $\sqrt{2E_s/T_s}\sin\frac{(2m-1)\pi}{M}$; the transmitter structure is the same as QPSK but with multi-level I/Q amplitudes.

### Characterisation

- Energy: $E_m = E_s(\cos^2\theta_m + \sin^2\theta_m) = E_s$ for all $m$, so $E_{\text{ave}} = E_s$.
- Minimum distance (chord between adjacent points on the circle):

$$
d_{\min} = 2\sqrt{E_s}\sin\frac{\pi}{M}
$$

Check: $M = 4$ gives $2\sqrt{E_s}\cdot\frac{1}{\sqrt{2}} = \sqrt{2E_s}$, matching QPSK.

### Trade-offs

- **More bits per symbol**: increasing $M$ raises the data rate for the same symbol period and bandwidth.
- **Shrinking distance**: for fixed $E_s$, $d_{\min}$ falls roughly as $1/M$. Adjacent symbols differ by ever-smaller phase steps, so detection errors rise unless power is increased substantially.
- **Constant envelope**: since amplitude carries no information, every symbol needs the same transmit power. The power amplifier does not need to be linear over a wide dynamic range, so cheaper amplifiers can be used.

On balance the distance penalty outweighs the constant-envelope benefit for large $M$. [QAM](./pam_qam.md) packs symbols more efficiently by using amplitude as well as phase.

## Applications

- BPSK and QPSK: very widely used when data-rate needs are modest and transmit power is limited, e.g. Wi-Fi (IEEE 802.11), Bluetooth, Zigbee (IEEE 802.15).
- 8-PSK: satellite digital TV (DVB-S2).
- Beyond 8-PSK: rarely used, because the points on the circle get too close unless huge transmit power is spent.
