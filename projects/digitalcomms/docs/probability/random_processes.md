# Random Processes

Noise in a receiver isn't a single random number; it is a random *signal* that changes over time. A random process (RP) extends the idea of a random variable to signals, and gives us the tools to model noise in a comms system.

## What Is a Random Process?

Consider $X(t) = A\cos(2\pi t + \Theta)$, where the phase $\Theta$ is an RV. Each value of $\Theta$ gives a different deterministic sinusoid, so $X(t)$ is a random process.

There are two equivalent ways to view an RP:

- **Collection of signals:** each outcome of the random experiment produces a whole time-domain waveform. Each waveform is called a **sample function** or **realisation**.
- **Collection of RVs:** at every fixed time $t_0$, $X(t_0)$ is an ordinary RV. The RP is the family of these RVs indexed by time.

The difference from an RV: an RV maps an outcome to a number, while an RP maps an outcome to a function of time. RPs are also called stochastic processes or random signals.

## Describing a Random Process

**Analytical description:** write down the formula for the realisations, as in the sinusoid above. It is very informative but usually impossible for real-world signals.

**Statistical description:** give the joint PDF of $X(t_1), \dots, X(t_k)$ for any set of times. This is complete but rarely obtainable, and says little about what a single realisation looks like.

In practice we settle for two statistical averages, the mean and the autocorrelation, which can be estimated by averaging across many realisations.

### Mean

The mean of an RP is a deterministic function of time, found by averaging across realisations at each instant:

$$
m_X(t) = E[X(t)] = \int_{-\infty}^{\infty} x f_{X(t)}(x)\,dx
$$

where $f_{X(t)}$ is the first-order PDF. An RP doesn't have a single "mean value" in general; it only has one at a specific time $t_0$.

### Autocorrelation

The autocorrelation is the expected product of the process observed at two times:

$$
R_X(t_1, t_2) = E[X(t_1)X(t_2)] = \int_{-\infty}^{\infty} \int_{-\infty}^{\infty} x_1 x_2 f_{X(t_1), X(t_2)}(x_1, x_2)\,dx_1\,dx_2
$$

using the second-order (joint) PDF. In practice, it is estimated by averaging $X(t_1)X(t_2)$ over many realisations.

### Example: Random-Phase Sinusoid

Let $X(t) = A\cos(2\pi f_c t + \Theta)$ with $\Theta$ uniform on $[0, 2\pi]$, so $f_\Theta(\theta) = 1/(2\pi)$.

Mean: averaging a cosine over a full period of phase gives zero.

$$
E[X(t)] = \int_0^{2\pi} A\cos(2\pi f_c t + \theta) \frac{1}{2\pi}\,d\theta = 0
$$

Autocorrelation: use the product-to-sum identity $\cos a \cos b = \tfrac{1}{2}[\cos(a - b) + \cos(a + b)]$.

$$
R_X(t_1, t_2) = \frac{A^2}{2} E[\cos(2\pi f_c (t_1 - t_2))] + \frac{A^2}{2} E[\cos(2\pi f_c (t_1 + t_2) + 2\Theta)]
$$

The second expectation integrates a cosine over two full periods of $\theta$, so it is zero. The first has nothing random in it. With $\tau = t_1 - t_2$:

$$
R_X(t_1, t_2) = \frac{A^2}{2}\cos(2\pi f_c \tau)
$$

The mean doesn't depend on time, and the autocorrelation depends only on the gap $\tau$, not on $t_1$ and $t_2$ individually.

## Stationarity

A process is **stationary** if its statistics don't depend on when you observe it. Stationary processes come from stable physical phenomena that have settled into steady-state behaviour.

### Strict-Sense Stationary

$X(t)$ is strictly stationary if every joint distribution is unchanged by a time shift:

$$
F_{X(t_1 + \tau), \dots, X(t_k + \tau)}(x_1, \dots, x_k) = F_{X(t_1), \dots, X(t_k)}(x_1, \dots, x_k)
$$

for all shifts $\tau$, all $k$, and all choices of $t_1, \dots, t_k$. This is a very strong condition that few real processes meet.

### Wide-Sense Stationary

$X(t)$ is wide-sense stationary (WSS) if just the first two statistics are shift-invariant:

1. the mean is constant: $m_X(t) = m_X$
1. the autocorrelation depends only on $\tau = t_1 - t_2$

Most RPs in digital comms are treated as WSS. The random-phase sinusoid above is WSS.

### Autocorrelation of a WSS Process

For a WSS process the autocorrelation is a function of one variable:

$$
R_X(\tau) = E[X(t)X(t - \tau)]
$$

Properties:

- even: $R_X(\tau) = R_X(-\tau)$
- peaks at zero: $\lvert R_X(\tau) \rvert \le R_X(0)$
- $R_X(0) = E[X^2(t)]$, the mean square value (average power)

$R_X(\tau)$ says how similar the process is to itself $\tau$ seconds later. If it's large, a large value now makes a large value $\tau$ seconds away likely. A process that varies quickly has an autocorrelation that falls off quickly.

### Example: Modulating a WSS Process

Let $Y(t) = X(t)\cos(2\pi f_c t + \Theta)$, where $X(t)$ is WSS, $\Theta$ is uniform on $[0, 2\pi]$, and the two are independent. This is a message mixed onto a carrier with random phase.

$$
R_Y(\tau) = E[X(t)X(t - \tau)]\,E[\cos(2\pi f_c t + \Theta)\cos(2\pi f_c (t - \tau) + \Theta)]
$$

Independence lets the expectation split. Applying product-to-sum to the cosines, the sum term averages to zero over $\Theta$, leaving

$$
R_Y(\tau) = \frac{R_X(\tau)}{2}\cos(2\pi f_c \tau)
$$

### Cross-Correlation

For two processes:

$$
R_{XY}(t, u) = E[X(t)Y(u)], \qquad R_{YX}(t, u) = E[Y(t)X(u)]
$$

$X(t)$ and $Y(t)$ are **jointly WSS** if each is WSS and the cross-correlation depends only on the time difference $t - u$.

## Ergodicity

There are two ways to average a WSS process:

- **Ensemble (statistical) average:** many realisations, one instant. For a WSS process this is the same at every instant.
- **Time average:** one realisation, averaged over all time.

If the time average of every realisation equals the ensemble mean, the process is **mean-ergodic**. Full ergodicity requires this for every function $g$:

$$
\lim_{T \to \infty} \frac{1}{T} \int_{-T/2}^{T/2} g(x(t))\,dt = E[g(X(t))]
$$

This matters practically: for an ergodic process, the mean and autocorrelation can be measured from a single long recording, rather than needing many independent realisations.

## Noise in a Communication System

Noise is any unwanted signal. It can be external (atmospheric, man-made interference) or internal, from spontaneous fluctuations of current and voltage in electronic circuits. Internal noise sets a basic limit on detecting signals.

The two main kinds of internal noise:

- **Shot noise:** from the discrete nature of current flow in diodes and transistors; appears as sudden fluctuations.
- **Thermal noise:** from the random thermal motion of electrons in a conductor; appears as continuous small fluctuations. It has zero mean, is approximately white, and its amplitude is very nearly Gaussian.

Noise is random and evolves over time, so it is modelled as a random process.

### Why Gaussian: the Central Limit Theorem

Thermal noise is the combined effect of a huge number of electrons, and sums of many independent RVs tend towards a Gaussian.

If $X_1, \dots, X_n$ are independent with means $m_i$ and variances $\sigma_i^2$, then the PDF of

$$
Y = \frac{1}{\sqrt{n}} \sum_{i=1}^{n} \frac{X_i - m_i}{\sigma_i}
$$

converges to $\mathcal{N}(0, 1)$. In the special case where the $X_i$ are independent and identically distributed (i.i.d.) with mean $m$ and variance $\sigma^2$, the sample average $\frac{1}{n}\sum X_i$ converges to $\mathcal{N}(m, \sigma^2/n)$.

### Gaussian Process

A Gaussian process $N(t)$ has a Gaussian PDF at any time $t$:

$$
f_N(n) = \frac{1}{\sqrt{2\pi}\,\sigma_N} \exp\left( -\frac{(n - m_N)^2}{2\sigma_N^2} \right)
$$

and samples at any set of times are jointly Gaussian. Useful properties:

- If it is WSS, it is also strictly stationary.
- Uncorrelated samples are independent, carrying over the jointly Gaussian result from [Joint Distributions](./joint.md).
- The mean and autocorrelation completely describe it.

### White Process

A white process has all frequency components at equal power: its power spectral density is flat, and its autocorrelation is an impulse.

$$
S_W(f) = \frac{N_0}{2}, \qquad R_W(\tau) = \frac{N_0}{2}\delta(\tau)
$$

$N_0$ has units of W/Hz. The impulse autocorrelation means samples at any two distinct times are uncorrelated. True white noise would have infinite power, so it is an abstraction, but thermal noise is very close to white over any finite bandwidth of interest.

## The AWGN Model

Putting it together, thermal noise is modelled as **Additive White Gaussian Noise (AWGN)**, the predominant noise model in comms analysis and design:

- **Additive:** the noise is simply added to the signal, with no multiplicative effect.
- **White:** equal strength at all frequencies, so $R_N(\tau) = \frac{N_0}{2}\delta(\tau)$.
- **Gaussian:** zero-mean Gaussian random process in time.

The simplest channel model is then the AWGN channel, where the received signal is the transmitted signal plus noise:

$$
r(t) = s(t) + n(t)
$$

Because the noise is Gaussian and white, its samples are independent Gaussians, which is what makes error probabilities in later topics reduce to Q-functions.

## Wireline Examples

- **Copper wire** carries electrical signals and is preferred over short distances (roughly under 100 m) because it's cheap. Thermal noise dominates.
- **Optical fibre** uses an LED or laser diode to convert the electrical signal to light, glass fibre to carry it, and a photodetector to convert it back. It is preferred over long distances for its low attenuation. Shot noise dominates.
