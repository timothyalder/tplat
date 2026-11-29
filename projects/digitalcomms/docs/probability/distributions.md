# Random Variable Distributions

A probability distribution says how likely each possible (and impossible) value of an RV is. There are two standard ways to describe it:

- **Discrete RV:** the cumulative distribution function (CDF) $\Pr(X \le x)$, and the probability mass function (PMF) $\Pr(X = x)$.
- **Continuous RV:** the CDF, and the probability density function (PDF), which plays the role of "$\Pr(X = x)$".

## Probability Mass Function

For a discrete RV $X$ with possible values $x_1, x_2, \dots$, the PMF is

$$
P_i = \Pr(X = x_i)
$$

The index $i$ labels the value; it isn't the value itself. A fair dice has $P_1 = \dots = P_6 = 1/6$ and a fair coin has $P_1 = P_2 = 1/2$.

Properties:

- $P_i \ge 0$. Impossible outcomes have probability zero; everything else is positive, however small.
- $\sum_i P_i = 1$, because one of the outcomes is certain to happen.

## Cumulative Distribution Function

The CDF is the probability that $X$ is at most $x$, and has the same definition for discrete and continuous RVs:

$$
F_X(x) = \Pr(X \le x)
$$

Properties:

- $0 \le F_X(x) \le 1$
- non-decreasing: $x_1 \le x_2 \Rightarrow F_X(x_1) \le F_X(x_2)$
- $F_X(-\infty) = 0$ and $F_X(+\infty) = 1$

For a discrete RV the CDF is a staircase built from the PMF, and each step height is the probability of that value:

$$
F_X(a) = \sum_{i : x_i \le a} P_i, \qquad P_i = F_X(x_i) - F_X(x_{i-1})
$$

For the fair dice, $F_X(5) = P_1 + \dots + P_5 = 5/6$.

## Probability Density Function

For a continuous RV, the PDF is the derivative of the CDF:

$$
f_X(x) = \frac{dF_X(x)}{dx} = \lim_{\Delta \to 0} \frac{F_X(x + \Delta) - F_X(x)}{\Delta}
$$

It is the relative likelihood of $X$ landing in a tiny neighbourhood of $x$. It is **not** a probability: $\Pr(X = x) = 0$ for any single point of a continuous RV, and $f_X(x)$ can exceed 1. Where the CDF is flat, the PDF is zero.

Properties:

- $f_X(x) \ge 0$
- $\int_{-\infty}^{\infty} f_X(x)\,dx = 1$
- $\Pr(x_1 \le X \le x_2) = \int_{x_1}^{x_2} f_X(x)\,dx$, the area under the PDF
- $F_X(x) = \int_{-\infty}^{x} f_X(x')\,dx'$

## Mean and Moments

Often we don't need the full distribution; a few summary numbers will do.

The **mean** (expected value) is the probability-weighted average of the values:

$$
m_X = E[X] = \sum_i x_i \Pr(X = x_i) \qquad \text{or} \qquad E[X] = \int_{-\infty}^{\infty} x f_X(x)\,dx
$$

If the experiment were repeated infinitely many times, the mean is the average of the recorded values. For a constant $c$:

- $E[cX] = cE[X]$
- $E[c] = c$
- $E[X + c] = E[X] + c$

The **$n$-th moment** generalises the mean: $E[X^n] = \sum_i x_i^n \Pr(X = x_i)$ (or the integral of $x^n f_X(x)$). The first moment is the mean; the second, $E[X^2]$, is the mean square value, which relates to signal power.

**Central moments** measure spread about the mean: $E[(X - m_X)^n]$. The first central moment is always zero.

## Variance

The second central moment is the variance; its square root $\sigma_X$ is the standard deviation:

$$
\sigma_X^2 = E[(X - m_X)^2] = E[X^2] - m_X^2
$$

The second form follows from expanding the square and using linearity of expectation, and is usually easier to compute.

Properties, for a constant $c$:

- $\mathrm{Var}(cX) = c^2 \sigma_X^2$
- $\mathrm{Var}(c) = 0$: a fixed outcome has no randomness
- $\mathrm{Var}(X + c) = \sigma_X^2$: shifting doesn't change spread

Variance is a good indicator of how random an RV is. A widely spread RV has large variance. Other shape measures (skewness, kurtosis) exist but aren't needed here.

## Important Distributions

### Bernoulli

A discrete RV with two values: $\Pr(X = x_1) = p$ and $\Pr(X = x_2) = 1 - p$. The values are usually $\lbrace 0, 1 \rbrace$ or $\lbrace -1, +1 \rbrace$.

It models a binary data source (set $p = 0.5$ for equally likely bits) and also whether each bit is received in error over a binary channel.

### Poisson

A discrete RV counting how many events happen in an interval, when events arrive independently at a known average rate $\lambda$ per interval. Examples are calls to a hotline per hour, or packets arriving at a base station per minute.

$$
\Pr(X = k) = \frac{\lambda^k}{k!} e^{-\lambda}, \qquad k = 0, 1, 2, \dots
$$

Both the mean and variance equal $\lambda$. Its values are countably infinite.

**Example.** Calls arrive at an average of 3 per hour, so $\lambda = 3$:

- no calls in an hour: $\Pr(X = 0) = e^{-3} \approx 0.0498$
- ten calls in an hour: $\Pr(X = 10) = \frac{3^{10}}{10!} e^{-3} \approx 0.00081$

Over two hours the rate scales to $\lambda = 6$, giving $\Pr(X = 0) = e^{-6} \approx 0.0025$ and $\Pr(X = 10) \approx 0.0413$.

### Uniform

A continuous RV equally likely to fall anywhere in $[a, b]$:

$$
f_X(x) =
\begin{cases}
\frac{1}{b - a} & a \le x \le b \\
0 & \text{otherwise}
\end{cases}
\qquad
F_X(x) =
\begin{cases}
0 & x < a \\
\frac{x - a}{b - a} & a \le x \le b \\
1 & x > b
\end{cases}
$$

Mean $E[X] = (a + b)/2$ and variance $\sigma_X^2 = (b - a)^2/12$; a wider interval gives a larger variance.

It is the natural model when the range is known but nothing else, e.g. the random phase of a received sinusoid, uniform on $[0, 2\pi]$.

### Gaussian

Also called the normal distribution. It is the most important distribution in comms because it models thermal noise. By the central limit theorem, the sum of many small independent effects (such as the motion of many electrons) is approximately Gaussian.

$$
f_X(x) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left( -\frac{(x - m)^2}{2\sigma^2} \right), \qquad -\infty < x < \infty
$$

It is fully described by its mean $m$ and variance $\sigma^2$, written $\mathcal{N}(m, \sigma^2)$, and is symmetric about $m$. Noise is usually zero-mean, $\mathcal{N}(0, \sigma^2)$.

### The Q-function

The Gaussian CDF has no closed form, so we use the Q-function, the tail probability of a standard Gaussian $\mathcal{N}(0, 1)$:

$$
Q(x) = \int_x^{\infty} \frac{1}{\sqrt{2\pi}} e^{-t^2/2}\,dt
$$

For $X \sim \mathcal{N}(m, \sigma^2)$, normalising gives

$$
\Pr(X \ge x) = Q\left(\frac{x - m}{\sigma}\right), \qquad \Pr(X \le x) = 1 - Q\left(\frac{x - m}{\sigma}\right)
$$

Useful facts:

- $Q(0) = 0.5$ and $Q(1) \approx 0.1587$; values are tabulated or computed numerically.
- $Q(-x) = 1 - Q(x)$
- $Q(x) = \frac{1}{2}\,\mathrm{erfc}\left(\frac{x}{\sqrt{2}}\right)$, where $\mathrm{erfc}(x) = \frac{2}{\sqrt{\pi}} \int_x^{\infty} e^{-t^2}\,dt$

The Q-function matters because bit error rates in Gaussian noise come out as Q-functions of the signal-to-noise ratio.

**Example.** $X \sim \mathcal{N}(100, 16)$, so $\sigma = 4$. Then

$$
\Pr(X \ge 108) = Q\left(\frac{108 - 100}{4}\right) = Q(2) \approx 2.275 \times 10^{-2}
$$

### Rayleigh

A continuous, non-negative RV used to model the amplitude of signals received over wireless fading channels:

$$
f_X(x) = \frac{x}{\sigma^2} e^{-x^2 / (2\sigma^2)}, \qquad x \ge 0
$$

Mean $E[X] = \sigma\sqrt{\pi/2}$ and variance $\sigma_X^2 = \sigma^2 (2 - \pi/2)$. The parameter $\sigma$ is related to, but is not, the standard deviation.

## Simulating in MATLAB

Each distribution can be checked by generating samples and comparing a normalised histogram against the theoretical curve:

- Bernoulli bits: `randi([0,1], 1, N)`
- Poisson: `poissrnd(lambda, 1, N)` against `poisspdf`
- Uniform: `a + (b-a)*rand(1, N)` against `unifpdf`
- Gaussian: `mu + sqrt(var)*randn(1, N)` against `normpdf` and `normcdf`; `qfunc` and `erfc` are built in
- Rayleigh: `raylrnd(sigma, N, 1)` against `raylpdf`
