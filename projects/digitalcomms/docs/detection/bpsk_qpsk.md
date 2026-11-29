# BPSK and QPSK Detection

BPSK and QPSK are the simplest cases of the [general detection framework](index.md). They are worth working through in full because every later error rate result reuses the same steps. The constellations themselves are covered in [M-PSK](../modulation/mpsk.md).

## BPSK

### Signals

BPSK uses one unit-energy basis signal over a bit period $T_b$:

$$
\Psi_1(t) = \sqrt{\frac{2}{T_b}}\cos(2\pi f_c t), \qquad 0 \le t \le T_b
$$

Bit 0 is sent as $s_1(t) = \sqrt{E_b}\Psi_1(t)$ and bit 1 as $s_2(t) = -\sqrt{E_b}\Psi_1(t)$. As vectors, $s_1 = [\sqrt{E_b}]$ and $s_2 = [-\sqrt{E_b}]$.

### Correlator output

Without noise the correlator returns exactly $\pm\sqrt{E_b}$, since $\Psi_1$ has unit energy. With AWGN, if $s_1$ was sent:

$$
r = \int_0^{T_b}\left(\sqrt{E_b}\Psi_1(t) + n(t)\right)\Psi_1(t)\,dt = \sqrt{E_b} + n,
\qquad N \sim \mathcal{N}\left(0, \frac{N_0}{2}\right)
$$

The conditional PDFs are two Gaussians with the same variance, centred on the two constellation points:

$$
f(r \mid s_1) = \frac{1}{\sqrt{\pi N_0}} e^{-(r - \sqrt{E_b})^2/N_0},
\qquad
f(r \mid s_2) = \frac{1}{\sqrt{\pi N_0}} e^{-(r + \sqrt{E_b})^2/N_0}
$$

### ML decision rule

Decide bit 0 when $f(r \mid s_1) > f(r \mid s_2)$. Comparing exponents, this happens when

$$
(r - \sqrt{E_b})^2 < (r + \sqrt{E_b})^2 \iff \lvert r - \sqrt{E_b} \rvert < \lvert r + \sqrt{E_b} \rvert
$$

so $r$ is closer to $+\sqrt{E_b}$. The decision boundary sits at $r = 0$, halfway between the points. The receiver does not need to evaluate any PDFs:

- $r \ge 0$: decide bit 0 ($s_1$)
- $r < 0$: decide bit 1 ($s_2$).

### Error probability

If $s_2$ was sent, an error happens when noise pushes $r$ above zero:

$$
\Pr(\text{error} \mid s_2) = \Pr(r \ge 0 \mid s_2) = Q\left(\frac{0 - (-\sqrt{E_b})}{\sqrt{N_0/2}}\right) = Q\left(\sqrt{\frac{2E_b}{N_0}}\right)
$$

By symmetry, $\Pr(\text{error} \mid s_1) = 1 - Q\left(-\sqrt{2E_b/N_0}\right)$, which is the same value. Averaging over equally likely bits gives the BPSK bit error rate:

$$
\boxed{\text{BER}_{\text{BPSK}} = Q\left(\sqrt{\frac{2E_b}{N_0}}\right)}
$$

In distance terms, $d_{\min}/2 = \sqrt{E_b}$, so this is $Q\left(\frac{d_{\min}/2}{\sqrt{N_0/2}}\right)$. The single parameter that matters is $E_b/N_0$.

## QPSK

### Constellation and demodulator

QPSK uses two orthonormal basis signals (in-phase $\Psi_1$ and quadrature $\Psi_2$), so the correlator has two branches. The four symbols sit at $\left(\pm\sqrt{E_s/2}, \pm\sqrt{E_s/2}\right)$ with Gray mapping:

| Symbol | Bits | In-phase | Quadrature |
| --- | --- | --- | --- |
| $s_1$ | 00 | $+\sqrt{E_s/2}$ | $+\sqrt{E_s/2}$ |
| $s_2$ | 01 | $-\sqrt{E_s/2}$ | $+\sqrt{E_s/2}$ |
| $s_3$ | 11 | $-\sqrt{E_s/2}$ | $-\sqrt{E_s/2}$ |
| $s_4$ | 10 | $+\sqrt{E_s/2}$ | $-\sqrt{E_s/2}$ |

The two branch outputs are

$$
r_1 = s_{m,1} + n_1, \qquad r_2 = s_{m,2} + n_2,
\qquad N_1, N_2 \sim \mathcal{N}\left(0, \frac{N_0}{2}\right)
$$

with $n_1$ and $n_2$ independent. Simulated scatter plots show the received points forming Gaussian clouds around each constellation point. With large $E_s$ the clouds are well separated. With small $E_s$ they overlap and errors become common.

### Two independent BPSK detectors

With this mapping, the first bit depends only on the quadrature component and the second bit depends only on the in-phase component. QPSK therefore splits into two BPSK decisions:

- $r_2 \ge 0$: first bit is 0, otherwise 1
- $r_1 \ge 0$: second bit is 0, otherwise 1.

This is exactly ML detection, as each quadrant of the plane is the decision region of one symbol.

### Bit error rate

Each bit is a BPSK decision with $d_{\min}/2 = \sqrt{E_s/2}$, so

$$
\text{BER}_{\text{QPSK}} = Q\left(\frac{\sqrt{E_s/2}}{\sqrt{N_0/2}}\right) = Q\left(\sqrt{\frac{E_s}{N_0}}\right) = Q\left(\sqrt{\frac{2E_b}{N_0}}\right)
$$

using $E_s = 2E_b$. **QPSK has the same BER as BPSK for the same energy per bit** while carrying twice as many bits per symbol.

### Symbol error rate

A symbol is correct only if both bits are correct. As the two decisions are independent:

$$
\Pr(\text{correct symbol}) = \left(1 - Q\left(\sqrt{\frac{2E_b}{N_0}}\right)\right)^2
$$

$$
\text{SER}_{\text{QPSK}} = 2Q\left(\sqrt{\frac{2E_b}{N_0}}\right) - Q^2\left(\sqrt{\frac{2E_b}{N_0}}\right) \approx 2Q\left(\sqrt{\frac{2E_b}{N_0}}\right)
$$

The squared term is negligible once $E_b/N_0 \gg 1$. The factor of 2 counts the two nearest neighbours of each symbol. Errors to the diagonally opposite symbol are much less likely and are ignored.

## Gray coding and SER versus BER

Comparing the two results, $\text{SER} \approx 2 \times \text{BER}$. A symbol error therefore costs only one of the two bits. This is because of Gray mapping: adjacent symbols differ in exactly one bit, and most symbol errors are to an adjacent symbol.

The same reasoning generalises. For any $M$-ary scheme with Gray mapping, an error to a nearest neighbour corrupts one of the $k = \log_2 M$ bits, so

$$
\text{BER} \approx \frac{\text{SER}}{\log_2 M}
$$

This approximation is used throughout [PAM detection](pam.md) and [QAM detection](qam.md).

## Reading BER plots

BER and SER are plotted on a log scale against $E_b/N_0$ in dB. For QPSK, the simulated BER matches $Q\left(\sqrt{2E_b/N_0}\right)$ closely. The approximate SER $2Q(\cdot)$ is indistinguishable from the exact SER except at very low SNR. Both curves fall steeply once $E_b/N_0$ passes a few dB.
