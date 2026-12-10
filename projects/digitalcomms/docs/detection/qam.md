# QAM Detection

QAM is two-dimensional, so detection combines the two-branch correlator used for [QPSK](bpsk_qpsk.md) with the multi-level thresholds used for [PAM](pam.md). Rectangular QAM has an exact error rate. Any other constellation can be handled with a high-SNR approximation based on nearest neighbours. The constellations are defined in [PAM and QAM](../modulation/pam_qam.md).

## Signal model and correlator output

A general QAM symbol is

$$
s_m(t) = I_m\sqrt{E_s}\,\Psi_1(t) + Q_m\sqrt{E_s}\,\Psi_2(t),
\qquad \mathbf{s}_m = \left[I_m\sqrt{E_s},\ Q_m\sqrt{E_s}\right]
$$

where $\Psi_1$ and $\Psi_2$ are the orthonormal cosine and sine carriers. After AWGN, the in-phase branch gives

$$
r_I = \int_0^{T_s} r(t)\Psi_1(t)\,dt = I_m\sqrt{E_s} + \underbrace{\int_0^{T_s} Q_m\sqrt{E_s}\,\Psi_2(t)\Psi_1(t)\,dt}_{0} + n_I
$$

The cross term vanishes because the basis signals are orthogonal. The quadrature branch works the same way, so

$$
R_I \mid s_m \sim \mathcal{N}\left(I_m\sqrt{E_s}, \frac{N_0}{2}\right),
\qquad
R_Q \mid s_m \sim \mathcal{N}\left(Q_m\sqrt{E_s}, \frac{N_0}{2}\right)
$$

## ML detection

The noise terms $n_I$ and $n_Q$ are uncorrelated Gaussians, and therefore independent. The joint likelihood is the product of the two branch PDFs:

$$
f(r_I, r_Q \mid s_m) = f(r_I \mid s_m)\,f(r_Q \mid s_m)
= \frac{1}{\pi N_0} e^{-\left[(r_I - I_m\sqrt{E_s})^2 + (r_Q - Q_m\sqrt{E_s})^2\right]/N_0}
= \frac{1}{\pi N_0} e^{-\lVert \mathbf{r} - \mathbf{s}_m \rVert^2/N_0}
$$

Maximising this is the same as choosing the closest constellation point:

$$
\hat{m} = \arg\min_m \lVert \mathbf{r} - \mathbf{s}_m \rVert
$$

The decision regions are bounded by the perpendicular bisectors between neighbouring points. For a rectangular grid they form a grid of rectangles. For irregular constellations, draw the bisector between each pair of nearby points and keep the region around each point.

## Rectangular QAM: exact SER

When $M = L^2$ with $L$ a power of two, the constellation is a square grid. Its in-phase and quadrature coordinates are each an independent $L$-PAM. QPSK is the $L = 2$ case: two BPSKs. 16-QAM is two 4-PAMs.

### Energy relation

Summing $I_m^2 + Q_m^2$ over the grid, each of the $L$ in-phase values appears $L$ times, and likewise for quadrature. So the average QAM energy is the sum of two $L$-PAM average energies:

$$
E_{\text{ave}}^{M\text{-QAM}} = 2E_{\text{ave}}^{L\text{-PAM}}
$$

### SER

A QAM symbol is correct only if both independent PAM decisions are correct:

$$
\text{SER}_{M\text{-QAM}} = 1 - \left(1 - \text{SER}_{L\text{-PAM}}\right)^2
$$

Substitute $L = \sqrt{M}$ and $E_{\text{ave}}^{L\text{-PAM}} = E_{\text{ave}}^{M\text{-QAM}}/2$ into the [PAM result](pam.md):

$$
\text{SER}_{L\text{-PAM}} = \frac{2\sqrt{M}-2}{\sqrt{M}}\,Q\left(\sqrt{\frac{3}{M-1}\cdot\frac{E_{\text{ave}}}{N_0}}\right)
$$

$$
\boxed{\text{SER}_{M\text{-QAM}} = 1 - \left(1 - \frac{2\sqrt{M}-2}{\sqrt{M}}\,Q\left(\sqrt{\frac{3\log_2 M}{M-1}\cdot\frac{E_b}{N_0}}\right)\right)^2}
$$

using $E_{\text{ave}} = E_b\log_2 M$, since each symbol carries $\log_2 M$ bits.

### BER

With Gray mapping and nearest-neighbour errors, $\text{BER} \approx \text{SER}/\log_2 M$.

## General QAM: high-SNR approximation

Most constellations have no neat exact formula. At high SNR, errors are almost always to a nearest neighbour (a point at distance $d_{\min}$), so count only those.

Let $M_{d_{\min}}$ be the number of nearest neighbours per symbol, averaged over all symbols. Each nearest neighbour contributes one boundary at distance $d_{\min}/2$, so

$$
\text{SER} \approx M_{d_{\min}}\,Q\left(\frac{d_{\min}/2}{\sqrt{N_0/2}}\right) = M_{d_{\min}}\,Q\left(\sqrt{\frac{d_{\min}^2}{2N_0}}\right)
$$

For bits, let $\Delta$ be the average number of differing bits between nearest-neighbour pairs. With Gray mapping, $\Delta = 1$. Then

$$
\text{BER} \approx \frac{\Delta}{\log_2 M}\,M_{d_{\min}}\,Q\left(\sqrt{\frac{d_{\min}^2}{2N_0}}\right)
$$

### Recipe

1. Express $E_{\text{ave}}$ (or $E_b$) in terms of the constellation parameter, usually $E_s$.
1. Find $d_{\min}$ in terms of $E_s$.
1. Count nearest neighbours for each symbol and average them to get $M_{d_{\min}}$. This gives the SER.
1. Count bit differences across every nearest-neighbour pair and average them to get $\Delta$. This gives the BER.
1. Rewrite the Q-function argument in terms of $E_{\text{ave}}/N_0$ or $E_b/N_0$.

The same recipe works for any modulation scheme, not just QAM.

### Example: 8-point square ring

Take four points on the axes at distance $\sqrt{E_s}$ and four corners at $(\pm\sqrt{E_s}, \pm\sqrt{E_s})$, which is a $3\times 3$ grid without its centre. Each point has exactly two neighbours at $d_{\min} = \sqrt{E_s}$, so $M_{d_{\min}} = 2$. The average energy is $E_{\text{ave}} = \frac{4E_s + 4\cdot 2E_s}{8} = 1.5E_s$, giving

$$
\text{SER} \approx 2Q\left(\sqrt{\frac{E_s}{2N_0}}\right) = 2Q\left(\sqrt{\frac{E_{\text{ave}}}{3N_0}}\right)
$$

### Worked example: 8-QAM with irregular mapping

Consider this constellation, in units of $\sqrt{E_s}$:

| Symbol | Bits | Position | Energy ($E_s$) |
| --- | --- | --- | --- |
| $s_1$ | 000 | $(2, \sqrt{3})$ | 7 |
| $s_2$ | 001 | $(0, \sqrt{3})$ | 3 |
| $s_3$ | 011 | $(-2, \sqrt{3})$ | 7 |
| $s_4$ | 110 | $(-2, -\sqrt{3})$ | 7 |
| $s_5$ | 111 | $(0, -\sqrt{3})$ | 3 |
| $s_6$ | 101 | $(2, -\sqrt{3})$ | 7 |
| $s_7$ | 010 | $(-1, 0)$ | 1 |
| $s_8$ | 100 | $(1, 0)$ | 1 |

**Energy.** $E_{\text{ave}} = \frac{36}{8}E_s = 4.5E_s = 3E_b$, so $E_s = \frac{2}{3}E_b$.

**Minimum distance.** Points along a row are 2 apart, and the inner points are $\sqrt{1 + 3} = 2$ from the nearby outer ones. So $d_{\min} = 2\sqrt{E_s}$.

**Neighbours.** The corners $s_1, s_3, s_4, s_6$ each have 2 nearest neighbours. The middle points $s_2, s_5$ each have 4. The inner points $s_7, s_8$ each have 5. That gives $M_{d_{\min}} = \frac{4\cdot 2 + 2\cdot 4 + 2\cdot 5}{8} = \frac{26}{8}$ and

$$
\text{SER} \approx \frac{26}{8}\,Q\left(\frac{2\sqrt{E_s}}{\sqrt{2N_0}}\right) = \frac{26}{8}\,Q\left(\sqrt{\frac{2E_s}{N_0}}\right) = \frac{26}{8}\,Q\left(\sqrt{\frac{4E_b}{3N_0}}\right)
$$

**Bit differences.** The 13 nearest-neighbour pairs contain 8 pairs differing in one bit ($s_1s_2$, $s_1s_8$, $s_2s_3$, $s_3s_7$, $s_4s_5$, $s_4s_7$, $s_5s_6$, $s_6s_8$) and 5 differing in two bits ($s_2s_7$, $s_2s_8$, $s_5s_7$, $s_5s_8$, $s_7s_8$). So $\Delta = \frac{8 + 10}{13} = \frac{18}{13}$. This mapping is not Gray, and it costs extra bit errors:

$$
\text{BER} \approx \frac{18/13}{3}\cdot\frac{26}{8}\,Q\left(\sqrt{\frac{4E_b}{3N_0}}\right) = \frac{3}{2}\,Q\left(\sqrt{\frac{4E_b}{3N_0}}\right)
$$
