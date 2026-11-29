# Detection

Once a [modulator](../modulation/index.md) has mapped $k$ bits to a symbol vector and sent it as a waveform, the receiver has to undo that process in the presence of noise. This section covers how the receiver does that and how often it gets it wrong.

- [BPSK and QPSK Detection](bpsk_qpsk.md): the error probability derivation in full, plus symbol versus bit errors and Gray coding.
- [PAM Detection](pam.md): symbol and bit error rates for $M$-PAM, and how to compare modulation schemes.
- [QAM Detection](qam.md): exact results for rectangular QAM and the nearest-neighbour approximation for any constellation.

## Demodulation and detection

The receiver does two jobs, which are often lumped together as "demodulation":

1. **Demodulation** turns the received waveform $r(t)$ into an $N$-dimensional vector $\mathbf{r} = [r_1, \dots, r_N]$, the received symbol.
1. **Detection** decides which constellation point (and therefore which $k$ bits) was most likely sent, given $\mathbf{r}$.

Both ends share the same basis signals and bit-to-symbol mapping. Without noise the received vector lands exactly on a constellation point and detection is trivial.

## AWGN channel model

The channel adds white Gaussian noise:

$$
r(t) = s(t) + n(t)
$$

The noise process $n(t)$ has these properties:

- zero mean at every $t$
- flat two-sided power spectral density $N_0/2$ at all frequencies
- autocorrelation $\mathbb{E}[n(t)n(t-\tau)] = \frac{N_0}{2}\delta(\tau)$, so samples at any two distinct times are uncorrelated
- Gaussian amplitude at any instant.

Mean and autocorrelation completely describe a Gaussian process. See [random processes](../probability/random_processes.md) for background.

## Correlator demodulator

The correlator projects $r(t)$ onto each of the $N$ unit-energy basis signals $\Psi_i(t)$ over a symbol period. Each branch output measures how strongly the received signal correlates with that basis signal. The matched filter demodulator is an equivalent, equally optimal implementation. These notes use the correlator because it is easier to analyse.

```mermaid
flowchart LR
    R["r(t)"] --> M1["× Ψ1(t)"] --> I1["∫ over 0..Ts"] --> D["Detector"]
    R --> M2["× Ψ2(t)"] --> I2["∫ over 0..Ts"] --> D
    R --> MN["× ΨN(t)"] --> IN["∫ over 0..Ts"] --> D
    D --> B["decided bits"]
```

Branch $i$ outputs

$$
r_i = \int_0^{T_s} r(t)\Psi_i(t)\,dt = s_{m,i} + n_i,
\qquad n_i = \int_0^{T_s} n(t)\Psi_i(t)\,dt
$$

### Noise at the correlator output

Each $n_i$ is an integral of Gaussian noise, which behaves like a sum of Gaussian random variables, so it is Gaussian too. Its mean is zero because $n(t)$ is zero mean. Its variance follows from the delta autocorrelation and unit-energy basis:

$$
\mathrm{Var}[n_i] = \int_0^{T_s}\int_0^{T_s} \frac{N_0}{2}\delta(t-t')\Psi_i(t)\Psi_i(t')\,dt\,dt'
= \frac{N_0}{2}\int_0^{T_s}\Psi_i^2(t')\,dt' = \frac{N_0}{2}
$$

So every branch sees $N_i \sim \mathcal{N}(0, N_0/2)$. The noise components on orthogonal branches are also independent of each other. The received component, given that $s_m$ was sent, is therefore

$$
R_i \mid s_m \sim \mathcal{N}\left(s_{m,i}, \frac{N_0}{2}\right),
\qquad
f(r_i \mid s_m) = \frac{1}{\sqrt{\pi N_0}} e^{-(r_i - s_{m,i})^2/N_0}
$$

## Maximum likelihood detection

The maximum likelihood (ML) detector picks the symbol that makes the observed $\mathbf{r}$ most probable:

$$
\hat{m} = \arg\max_m f(\mathbf{r} \mid s_m)
$$

Because the branches are independent, the joint PDF factorises into a product. In two dimensions:

$$
f(\mathbf{r} \mid s_m) = \frac{1}{\pi N_0} e^{-\lVert \mathbf{r} - \mathbf{s}_m \rVert^2 / N_0}
$$

The exponential decreases with distance, so maximising the likelihood is the same as minimising the Euclidean distance:

$$
\hat{m} = \arg\min_m \lVert \mathbf{r} - \mathbf{s}_m \rVert
$$

**In AWGN, ML detection is minimum distance detection.** This does not hold for every channel. When all symbols are equally likely, ML also minimises the probability of error.

## Decision regions

Minimum distance detection splits the signal space into decision regions, one per symbol. A region contains every point closer to its symbol than to any other symbol. The boundaries are the perpendicular bisectors between neighbouring points, which is also where neighbouring conditional PDFs cross. The receiver only needs to check which region $\mathbf{r}$ falls in. For BPSK that is just the sign of $r$.

An error occurs when noise pushes $\mathbf{r}$ out of the region of the symbol that was actually sent.

## The Q-function

Error probabilities are areas under Gaussian tails, expressed with the Q-function: the tail probability of a standard normal.

$$
Q(x) = \int_x^\infty \frac{1}{\sqrt{2\pi}} e^{-t^2/2}\,dt
$$

It has no closed form, but is tabulated and built into most maths software. Useful properties for $X \sim \mathcal{N}(m, \sigma^2)$:

- $Q(-x) = 1 - Q(x)$
- $\Pr(X \ge x) = Q\left(\frac{x - m}{\sigma}\right)$
- $\Pr(X \le x) = 1 - Q\left(\frac{x - m}{\sigma}\right)$.

With noise standard deviation $\sigma = \sqrt{N_0/2}$, a boundary at distance $d_{\min}/2$ from the sent symbol gives the building block for every result in this section:

$$
\Pr(\text{cross one boundary}) = Q\left(\frac{d_{\min}/2}{\sqrt{N_0/2}}\right) = Q\left(\sqrt{\frac{d_{\min}^2}{2N_0}}\right)
$$

## Signal-to-noise ratio and decibels

Error rates depend on the ratio of signal energy to noise density:

- SNR per bit: $E_b/N_0$
- SNR per symbol: $E_{\text{ave}}/N_0$, with $E_{\text{ave}} = E_b \log_2 M$.

Plots normally use decibels, $\left(E_b/N_0\right)_{\text{dB}} = 10\log_{10}(E_b/N_0)$. A ratio of 1 is 0 dB, 2 is about 3 dB, 4 is about 6 dB and 10 is 10 dB.
