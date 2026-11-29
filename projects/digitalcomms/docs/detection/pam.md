# PAM Detection

$M$-ary pulse amplitude modulation is one-dimensional, so its detector is a single correlator branch followed by a set of thresholds. This page derives its symbol and bit error rates in AWGN and uses them to compare modulation schemes. The constellation is defined in [PAM and QAM](../modulation/pam_qam.md).

## Constellation recap

The $m$-th of $M$ symbols is

$$
s_m(t) = a_m\sqrt{E_s}\,\Psi_1(t), \qquad a_m = M + 1 - 2m
$$

so the amplitudes are $\pm 1, \pm 3, \dots, \pm(M-1)$ times $\sqrt{E_s}$. Here $E_s$ is a scaling constant, not the energy of any particular symbol. Adjacent points are $d_{\min} = 2\sqrt{E_s}$ apart.

## Correlator output and ML detection

The single correlator branch gives

$$
r = \int_0^{T_s} r(t)\Psi_1(t)\,dt = a_m\sqrt{E_s} + n,
\qquad R \mid s_m \sim \mathcal{N}\left(a_m\sqrt{E_s}, \frac{N_0}{2}\right)
$$

The ML detector picks the symbol with the largest conditional PDF, $\hat{s} = \arg\max_{s_m} f(r \mid s_m)$. Since each PDF is Gaussian with equal variance, this is minimum distance detection:

$$
\hat{m} = \arg\min_m \lvert r - a_m\sqrt{E_s} \rvert
$$

The decision boundaries are where neighbouring PDFs cross: the midpoints $0, \pm 2\sqrt{E_s}, \pm 4\sqrt{E_s}, \dots$ between adjacent amplitudes.

## Symbol error rate

There are two kinds of symbol:

**Outer symbols** ($s_1$ and $s_M$) have one neighbour and one boundary. An error needs noise larger than $d_{\min}/2$ in one direction:

$$
P_{e,\text{outer}} = Q\left(\frac{d_{\min}/2}{\sqrt{N_0/2}}\right) = Q\left(\sqrt{\frac{2E_s}{N_0}}\right)
$$

**Inner symbols** (the other $M-2$) have a boundary on each side, so the error probability doubles:

$$
P_{e,\text{inner}} = 2Q\left(\sqrt{\frac{2E_s}{N_0}}\right)
$$

Averaging over all $M$ equally likely symbols:

$$
\text{SER} = \frac{2 \cdot Q(\cdot) + (M-2)\cdot 2Q(\cdot)}{M} = \frac{2M-2}{M}\,Q\left(\sqrt{\frac{2E_s}{N_0}}\right)
$$

The factor $\frac{2M-2}{M}$ is the average number of nearest neighbours per symbol.

### In terms of average energy

To compare fairly, express SER using the actual average symbol energy $E_{\text{ave}} = E_s(M^2-1)/3$, and then the energy per bit $E_b = E_{\text{ave}}/\log_2 M$:

$$
\boxed{\text{SER}_{M\text{-PAM}} = \frac{2M-2}{M}\,Q\left(\sqrt{\frac{6E_{\text{ave}}}{(M^2-1)N_0}}\right) = \frac{2M-2}{M}\,Q\left(\sqrt{\frac{6\log_2 M}{M^2-1}\cdot\frac{E_b}{N_0}}\right)}
$$

This is exact. For fixed $E_b/N_0$, the Q-function argument shrinks roughly like $\log_2 M / M^2$, so higher-order PAM needs much more energy for the same error rate.

$E_b/N_0$ is the SNR per bit and $E_{\text{ave}}/N_0$ is the SNR per symbol.

## Bit error rate

Two assumptions give a simple BER:

1. Gray mapping is used. This is always possible for PAM.
1. Symbol errors only happen between nearest neighbours. This is accurate at high SNR.

Under these assumptions a symbol error flips one of $k = \log_2 M$ bits, so

$$
\text{BER} \approx \frac{1}{\log_2 M}\cdot\frac{2M-2}{M}\,Q\left(\sqrt{\frac{6\log_2 M}{M^2-1}\cdot\frac{E_b}{N_0}}\right)
$$

BER falls with increasing $E_b/N_0$ and rises with increasing $M$.

### Example: how good is the nearest-neighbour assumption?

Take 4-PAM at $E_b/N_0 = 2$ (3 dB, a fairly low SNR), and suppose the outer symbol $s_1$ at $3\sqrt{E_s}$ is sent. Using $E_s = \frac{3\log_2 M}{M^2-1}E_b$, we get $E_s/N_0 = \frac{6}{15}\cdot 2 = 0.8$.

- Probability of any error (crossing the first boundary, distance $\sqrt{E_s}$): $p_{234} = Q\left(\sqrt{2E_s/N_0}\right) = Q(\sqrt{1.6}) \approx 0.103$.
- Probability of jumping past the neighbour to $s_3$ or $s_4$ (distance $3\sqrt{E_s}$): $p_{34} = Q\left(\sqrt{18E_s/N_0}\right) = Q(\sqrt{14.4}) \approx 7.4 \times 10^{-5}$.

So $p_2 = p_{234} - p_{34} \approx p_{234}$. Almost every error is to the adjacent symbol, even at 3 dB. At higher SNR the non-adjacent term shrinks even faster, so the approximation only gets better.

## Comparing modulation schemes

Error rate expressions all have the form (constant) $\times\,Q(\sqrt{c \cdot E_b/N_0})$. When comparing them:

- **The Q-function argument dominates.** It sets how soon and how steeply the curve falls. A small change in $c$ shifts the curve horizontally by a noticeable amount.
- **The leading constant matters much less.** It only shifts the curve vertically on a log scale.

This is increasingly true at high SNR. A quick comparison therefore ignores the constants and equates the Q-function arguments to find the extra $E_b/N_0$ one scheme needs to match another.

### Example: 8-PAM versus 4-PAM

$$
\text{SER}_{4\text{-PAM}} = 1.5\,Q\left(\sqrt{\tfrac{4}{5}\tfrac{E_b}{N_0}}\right),
\qquad
\text{SER}_{8\text{-PAM}} = 1.75\,Q\left(\sqrt{\tfrac{2}{7}\tfrac{E_b}{N_0}}\right)
$$

The constants are similar. Equating arguments, $\frac{4}{5}(E_b/N_0)_4 = \frac{2}{7}(E_b/N_0)_8$, so 8-PAM needs $2.8\times$ the energy per bit, or $10\log_{10}2.8 \approx 4.5$ dB more. The same holds for BER.

Alternatively, fix $E_b/N_0 = 3.5$:

- 4-PAM: $1.5\,Q(\sqrt{2.8}) = 1.5\,Q(1.673) \approx 0.071$
- 8-PAM: $1.75\,Q(1) \approx 0.278$.

### Example: 4-PAM versus BPSK

Compare $1.5\,Q\left(\sqrt{\frac{4}{5}\frac{E_b}{N_0}}\right)$ with $Q\left(\sqrt{2\frac{E_b}{N_0}}\right)$. Equating arguments, 4-PAM needs $2.5\times$ the energy per bit, about 4 dB more than BPSK, for the same error rate.

These comparisons look only at error performance for a given energy. They ignore data rate and bandwidth, which favour the higher-order schemes.
