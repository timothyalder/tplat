# PAM and QAM

BASK and BPSK are both one-dimensional: a single basis function $\Psi_1(t) = \sqrt{2/T_b}\cos(2\pi f_c t)$ with two points on a line. PAM extends this to $M$ points on the line. QAM extends it to arbitrary points in the 2D plane spanned by cosine and sine carriers, using both amplitude and phase.

## PAM

$M$-ary pulse amplitude modulation (M-PAM) places $M$ equally spaced symbols on one axis, each carrying $\log_2 M$ bits. The basis is the same as BPSK but over a symbol period:

$$
\Psi_1(t) = \begin{cases} \sqrt{2/T_s}\, \cos(2\pi f_c t) & 0 \le t \le T_s \\ 0 & \text{otherwise} \end{cases}
$$

The symbols are odd multiples of $\sqrt{E_s}$:

$$
s_m(t) = a_m \sqrt{E_s}\, \Psi_1(t) = a_m \sqrt{\frac{2E_s}{T_s}}\cos(2\pi f_c t), \qquad a_m = M + 1 - 2m, \qquad m = 1, \dots, M
$$

For 4-PAM, $a_m \in \lbrace 3, 1, -1, -3 \rbrace$, so $\mathbf{s}_m \in \lbrace 3\sqrt{E_s}, \sqrt{E_s}, -\sqrt{E_s}, -3\sqrt{E_s} \rbrace$.

Here $E_s$ is a scaling constant, **not** the energy of every symbol: outer symbols use more energy than inner ones.

### Characterisation

- Symbol energy: $E_m = (M + 1 - 2m)^2 E_s$. For 4-PAM, $E_1 = E_4 = 9E_s$ and $E_2 = E_3 = E_s$.
- Average energy (equally likely symbols):

$$
E_{\text{ave}} = \frac{E_s}{M}\sum_{m=1}^{M}(M + 1 - 2m)^2 = \frac{(M^2 - 1)}{3}E_s
$$

- Distance: $d_{m,n} = |a_m - a_n|\sqrt{E_s} = 2|n - m|\sqrt{E_s}$, so $d_{\min} = 2\sqrt{E_s}$ between adjacent symbols.

For 4-PAM, $E_{\text{ave}} = 5E_s$ for $d_{\min} = 2\sqrt{E_s}$; compare BPSK at $E_{\text{ave}} = E_s$ for the same distance. Extra bits per symbol cost energy quickly because $E_{\text{ave}}$ grows as $M^2$.

### Implementation and Gray mapping

Groups of $k = \log_2 M$ bits select the amplitude level $a_m$, which scales a rectangular baseband pulse before multiplication by the carrier. PAM always admits a Gray mapping: PSK places symbols around a circle and PAM along a line, so the same reflected Gray code works (for example `00, 01, 11, 10` along a 4-PAM line).

## QAM

As $M$ grows, PSK crams symbols onto a single circle and they get very close together. Quadrature amplitude modulation uses the whole plane instead. It is the most general 2D scheme, and includes BASK, BPSK, PAM, QPSK and M-PSK as special cases.

With the same two basis functions as [QPSK](./mpsk.md),

$$
\Psi_1(t) = \sqrt{\frac{2}{T_s}}\cos(2\pi f_c t), \qquad \Psi_2(t) = \sqrt{\frac{2}{T_s}}\sin(2\pi f_c t), \qquad 0 \le t \le T_s
$$

a QAM symbol is

$$
s_m(t) = I_m\sqrt{E_s}\,\Psi_1(t) + Q_m\sqrt{E_s}\,\Psi_2(t), \qquad \mathbf{s}_m = \left[\sqrt{E_s}I_m,\ \sqrt{E_s}Q_m\right]
$$

where the normalised in-phase and quadrature coordinates $I_m$ and $Q_m$ can be chosen independently. This freedom allows many constellation shapes:

- $M = 4$: QPSK is QAM with $I_m = \cos\frac{(2m-1)\pi}{4}$, $Q_m = \sin\frac{(2m-1)\pi}{4}$. Other 4-point layouts are possible, e.g. points on the axes.
- $M = 8$: e.g. 7 points on a circle plus one at the origin. Compared with 8-PSK this gives a larger $d_{\min}$, and the centre symbol costs no energy.
- $M = 16$: the rectangular grid is standard, but circular and other irregular layouts exist.

The transmitter needs two branches (I and Q) in both baseband and passband processing, as for QPSK, but each branch now has multiple amplitude levels.

### Design considerations

- Lower energy is better; larger distance between points is better. These conflict, so fix one and optimise the other: for a given $E_{\text{ave}}$, maximise $d_{\min}$.
- Errors mostly occur between adjacent symbols, so $d_{\min}$ matters most. Spacing as many symbols as possible at a uniform distance helps.
- The two key performance parameters of any constellation are therefore $E_{\text{ave}}$ and $d_{\min}$.

### Characterisation

A QAM scheme can be specified by a look-up table of normalised $(I_m, Q_m)$ pairs. Then:

$$
E_m = (I_m^2 + Q_m^2)E_s, \qquad E_{\text{ave}} = \frac{E_s}{M}\sum_{m=1}^{M}(I_m^2 + Q_m^2)
$$

$$
d_{m,n} = \sqrt{(I_m - I_n)^2 + (Q_m - Q_n)^2}\,\sqrt{E_s}, \qquad d_{\min} = \min_{m \neq n} d_{m,n}
$$

$E_{\text{ave}}$ assumes equally likely symbols. In general these do not simplify further.

### Worked example: 8-QAM on a square

Take the look-up table with points at the four corners and four edge midpoints of a square:

| $m$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $I_m$ | 1 | 0 | −1 | −1 | −1 | 0 | 1 | 1 |
| $Q_m$ | 1 | 1 | 1 | 0 | −1 | −1 | −1 | 0 |

- Corners ($m$ odd): $E_m = 2E_s$. Edge midpoints ($m$ even): $E_m = E_s$.
- $E_{\text{ave}} = \frac{1}{8}(4 \times 2E_s + 4 \times E_s) = 1.5E_s$.
- $d_{\min} = d_{1,2} = \sqrt{E_s}$.

A Gray mapping exists for this layout (going around the ring with the 3-bit Gray sequence works, since each symbol's nearest neighbours are the two adjacent ring points).

## Rectangular QAM

A rectangular $M$-QAM is a 2D grid where every row and column is an $L$-PAM with $L = \sqrt{M}$. So $M$ must be an even power of two: 16, 64, 256, ...

For 16-QAM, each axis takes levels $\lbrace -3, -1, 1, 3 \rbrace \times \sqrt{E_s}$.

### Gray mapping for 16-QAM

The two leftmost bits pick the quadrant using QPSK Gray labels (`00` top right, `01` top left, `11` bottom left, `10` bottom right). The two rightmost bits are Gray-mapped inside the top-right quadrant and then mirrored across the axes into the other quadrants, so neighbours across a boundary still differ by only one bit:

| $Q$ (rows), $I$ (columns) | $-3$ | $-1$ | $+1$ | $+3$ |
| --- | --- | --- | --- | --- |
| $+3$ | `0100` | `0101` | `0001` | `0000` |
| $+1$ | `0110` | `0111` | `0011` | `0010` |
| $-1$ | `1110` | `1111` | `1011` | `1010` |
| $-3$ | `1100` | `1101` | `1001` | `1000` |

Gray mapping is not guaranteed to exist for every QAM layout, but it does for rectangular QAM.

### Worked example: 16-QAM vs 16-PSK

With 16-QAM points at $\lbrace \pm 1, \pm 3 \rbrace \sqrt{E_s^{\text{QAM}}}$ on each axis:

- 4 points have energy $18E_s^{\text{QAM}}$, 8 have $10E_s^{\text{QAM}}$, and 4 have $2E_s^{\text{QAM}}$, so $E_{\text{ave}}^{\text{QAM}} = \frac{4 \times 18 + 8 \times 10 + 4 \times 2}{16}E_s^{\text{QAM}} = 10E_s^{\text{QAM}}$.
- $d_{\min}^{\text{QAM}} = 2\sqrt{E_s^{\text{QAM}}}$.

16-PSK has $E_{\text{ave}}^{\text{PSK}} = E_s^{\text{PSK}}$ and $d_{\min}^{\text{PSK}} = 2\sqrt{E_s^{\text{PSK}}}\sin\frac{\pi}{16} \approx 0.39\sqrt{E_s^{\text{PSK}}}$.

For the same error performance, set the minimum distances equal:

$$
0.39\sqrt{E_s^{\text{PSK}}} = 2\sqrt{E_s^{\text{QAM}}} \implies E_s^{\text{PSK}} \approx 26E_s^{\text{QAM}}
$$

So $E_{\text{ave}}^{\text{PSK}} / E_{\text{ave}}^{\text{QAM}} \approx 26/10 \approx 2.6$ (about 4 dB). 16-PSK needs roughly two and a half times the energy of 16-QAM for the same $d_{\min}$, which is why QAM dominates at high orders.

## Applications

- Wi-Fi: IEEE 802.11a (1999) used BPSK, QPSK, 16-QAM and 64-QAM for rates from 9 to 54 Mbit/s; 802.11ac (2013) goes up to 256-QAM and 802.11ax (2019) up to 1024-QAM.
- 4G cellular: 16-, 64- and 256-QAM.
- Point-to-point microwave backhaul between base stations: high-order QAM such as 256-QAM.
