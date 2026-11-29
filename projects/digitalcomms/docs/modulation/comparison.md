# Comparing Modulation Schemes

This page pulls the modulation and detection material together and sets out a consistent way to compare schemes on data rate, bandwidth, energy and error performance.

## Recap

```mermaid
flowchart LR
    B[Bits] --> MOD["Modulator: k bits → sm(t)"]
    MOD --> CH["AWGN channel"]
    CH --> DEM["Correlator demodulator → r"]
    DEM --> DET["ML / minimum-distance detector"]
    DET --> BH[Detected bits]
```

- **Modulation** maps bits to waveforms. Binary schemes map one bit per interval; $M$-ary schemes map $k = \log_2 M$ bits per symbol.
- One-dimensional schemes (BPSK, PAM) use the single basis $\Psi_1(t) = \sqrt{2/T_s}\cos(2\pi f_c t)$. Two-dimensional schemes (QPSK, M-PSK, QAM) add $\Psi_2(t) = \sqrt{2/T_s}\sin(2\pi f_c t)$. QAM, $s_m(t) = I_m\sqrt{E_s}\Psi_1(t) + Q_m\sqrt{E_s}\Psi_2(t)$, is the most general and contains the others as special cases. See [Modulation](./index.md), [Binary Modulation](./binary.md), [QPSK and M-ary PSK](./mpsk.md) and [PAM and QAM](./pam_qam.md).
- **Demodulation and detection** are treated as one process. A correlator demodulator has one branch per basis function and outputs a vector $\mathbf{r}$. The maximum likelihood (ML) detector picks the $s_m$ maximising $f(\mathbf{r} \mid s_m)$; over AWGN this is equivalent to choosing the constellation point nearest to $\mathbf{r}$. Details are in [Detection](../detection/index.md).

## Error rate results over AWGN

- For binary schemes the symbol error rate (SER) equals the bit error rate (BER).
- Exact results exist for BPSK (BER), QPSK (BER and SER), PAM (SER) and rectangular QAM (SER). Otherwise approximations are used.
- Error rates are best written in terms of the SNR per symbol $E_{\text{ave}}/N_0$ or SNR per bit $E_b/N_0$, where $N_0/2$ is the noise power spectral density. Using average energies matters for schemes like PAM and QAM where symbols have different energies.

### High-SNR approximation

Assume all errors are between nearest-neighbour symbols. This is accurate at moderate to high SNR and reduces the work to counting:

- the average number of nearest neighbours per symbol (for SER), and
- the average number of bit differences between nearest neighbours (for BER).

With Gray mapping each nearest-neighbour error costs exactly one bit, so $\text{BER} \approx \text{SER}/\log_2 M$. Gray mapping is desirable but not always possible for arbitrary constellations.

The approximate BERs used below are:

| Scheme | BER |
| --- | --- |
| BPSK, QPSK | $Q\left(\sqrt{2E_b/N_0}\right)$ (exact) |
| M-PSK | $\dfrac{2}{\log_2 M}\,Q\left(\sqrt{\dfrac{2\log_2 M\, E_b}{N_0}}\sin\dfrac{\pi}{M}\right)$ |
| Rectangular M-QAM | $\dfrac{4}{\log_2 M}\left(1 - \dfrac{1}{\sqrt{M}}\right)Q\left(\sqrt{\dfrac{3\log_2 M}{M - 1}\dfrac{E_b}{N_0}}\right)$ |

The QAM row gives $\tfrac{3}{4}Q\left(\sqrt{\tfrac{4}{5}E_b/N_0}\right)$ for 16-QAM and $\tfrac{7}{12}Q\left(\sqrt{\tfrac{2}{7}E_b/N_0}\right)$ for 64-QAM.

QPSK has the same BER as BPSK as a function of $E_b/N_0$: it is two independent BPSK streams on orthogonal carriers.

## The comparison method

Two figures of merit:

- **Bandwidth efficiency** $R/W$ in bits/s/Hz: bits sent per second per hertz of spectrum. Higher is better.
- **Energy efficiency**, measured by the required SNR per bit $E_b/N_0$ to hit a target error rate. Lower is better.

The rule is: **fix the error performance**, then compare $R/W$ against required $E_b/N_0$. Each scheme becomes a point on a plot with $E_b/N_0$ (dB) on the horizontal axis and $R/W$ on the vertical axis. The ideal is the top-left corner. Usually one scheme beats another on one axis and loses on the other, so there is a trade-off between bandwidth efficiency and energy efficiency.

The target BER depends on the required quality of service; here it is $10^{-5}$.

### Bandwidth efficiency

Using the rule of thumb that bandwidth is the reciprocal of the symbol period, $W \approx 1/T_s$. An $M$-ary scheme sends $\log_2 M$ bits per $T_s$, so $R = \log_2 M / T_s$ and

$$
\frac{R}{W} = \log_2 M
$$

for BPSK ($M = 2$, 1 bit/s/Hz), M-PSK and rectangular M-QAM alike.

### Worked example: BPSK

- Required SNR: solve $Q\left(\sqrt{2E_b/N_0}\right) = 10^{-5}$, giving $E_b/N_0 \approx 9.59$ dB (a Q-function table gets close enough).
- Bandwidth efficiency: one bit per $T_b$ with $W = 1/T_b$, so $R/W = 1$.
- BPSK sits at (9.59 dB, 1 bit/s/Hz).

QPSK has the same BER expression, so the same 9.59 dB, but sends 2 bits per $T_s$ in bandwidth $1/T_s$: (9.59 dB, 2 bits/s/Hz). QPSK doubles bandwidth efficiency for free in energy terms.

## Results at BER = $10^{-5}$

| Scheme | $R/W$ (bits/s/Hz) | Required $E_b/N_0$ (dB) | Notes |
| --- | --- | --- | --- |
| BPSK | 1 | 9.59 | Baseline |
| QPSK | 2 | 9.59 | Twice the rate of BPSK at no energy cost |
| 8-PSK | 3 | 12.97 | +3.4 dB for one more bit/s/Hz |
| 16-PSK | 4 | 17.43 | Points crowded on the circle |
| 16-QAM | 4 | 13.43 | Same $R/W$ as 16-PSK, about 4 dB less energy |
| 64-QAM | 6 | 17.78 | Similar energy to 16-PSK, 50% more throughput |

Observations:

- Beyond QPSK, every extra bit/s/Hz costs extra $E_b/N_0$: higher-order schemes trade energy for spectrum.
- PSK's cost grows faster than QAM's. At 4 bits/s/Hz, 16-QAM needs about 4 dB less than 16-PSK, consistent with the distance-based [16-QAM vs 16-PSK comparison](./pam_qam.md#worked-example-16-qam-vs-16-psk). 64-QAM gets 6 bits/s/Hz for roughly what 16-PSK spends on 4.
- Other practical factors also matter. PSK's constant envelope lets the transmitter use a cheaper, less linear power amplifier, whereas QAM needs linear amplification over a wide dynamic range. Higher orders also demand more accurate synchronisation and channel estimation.

## Context: the Shannon limit

This goes slightly beyond the core material, but it is worth knowing where the plot's boundary lies. For an AWGN channel with spectral efficiency $\eta = R/W$, reliable communication is possible only if

$$
\frac{E_b}{N_0} \ge \frac{2^{\eta} - 1}{\eta}
$$

which is 0 dB at $\eta = 1$, 1.76 dB at $\eta = 2$, 5.74 dB at $\eta = 4$ and 10.2 dB at $\eta = 6$, approaching $\ln 2$ (−1.59 dB) as $\eta \to 0$. All the uncoded schemes above sit roughly 8–10 dB to the right of this curve at BER $10^{-5}$; channel coding is how practical systems close that gap.
