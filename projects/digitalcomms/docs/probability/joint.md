# Joint Distributions and Functions of Random Variables

A comms system rarely involves just one RV. The transmitted symbol and the noise are two RVs; noise samples at different times are many more. This page covers how to describe several RVs together, how to measure the relationship between them, and how the distribution changes when an RV is passed through a function (such as an amplifier).

## Joint PMF

Rolling two dice gives a sample space of pairs $\lbrace (1,1), (1,2), \dots, (6,6) \rbrace$. Define $X$ for the first dice and $Y$ for the second. The joint PMF is

$$
\Pr(X = x, Y = y)
$$

read as "the probability that $X = x$ **and** $Y = y$". It can be laid out as a table with one row per $x$ and one column per $y$; all the entries sum to 1.

If $X$ and $Y$ are **independent**, the joint PMF factorises into the product of the individual PMFs:

$$
\Pr(X = x, Y = y) = \Pr(X = x)\Pr(Y = y)
$$

For two fair dice every pair has probability $1/36$; for a dice and a coin every pair has probability $1/12$. The RVs don't need to be the same kind.

In general, though, the joint distribution **cannot** be recovered from the individual ones. Tomorrow's maximum temperature and whether there's an afternoon thunderstorm are dependent (hot days make storms more likely), so knowing $\Pr(X = 40) = 0.02$ and $\Pr(Y = 1) = 0.05$ isn't enough to find $\Pr(X = 40, Y = 1)$.

## Marginalisation

Given the joint PMF, the individual (marginal) PMF of one RV is found by summing out the other:

$$
\Pr(X = x) = \sum_{y} \Pr(X = x, Y = y), \qquad \Pr(Y = y) = \sum_{x} \Pr(X = x, Y = y)
$$

In table form, this is summing along a row or column. For the dice, $\Pr(X = 1) = \sum_{y=1}^{6} 1/36 = 1/6$.

Summary of joint PMF properties:

- $0 \le \Pr(X = x, Y = y) \le 1$
- marginals come from summing over the other variable
- $\sum_x \sum_y \Pr(X = x, Y = y) = 1$

## Joint CDF

The joint CDF sums the joint PMF over everything below and to the left of $(x, y)$:

$$
\Pr(X \le x, Y \le y) = \sum_{x' \le x} \sum_{y' \le y} \Pr(X = x', Y = y')
$$

The marginal CDF lets the other variable range over everything: $\Pr(X \le x) = \sum_{x' \le x} \sum_{\text{all } y'} \Pr(X = x', Y = y')$. For two dice, $\Pr(X \le 3, Y \le 2) = 6/36 = 1/6$ and $\Pr(X \le 3) = 18/36 = 1/2$.

## Conditional PMF and Bayes' Rule

The conditional probability of $Y$ given $X$ is the joint probability renormalised by the probability of the condition:

$$
\Pr(Y = y \mid X = x) = \frac{\Pr(X = x, Y = y)}{\Pr(X = x)}
$$

Empirically: out of the days with a 40 degree maximum, what fraction had a storm? Expanding the denominator by marginalisation gives Bayes' rule:

$$
\Pr(Y = y \mid X = x) = \frac{\Pr(X = x, Y = y)}{\sum_{y'} \Pr(X = x, Y = y')}
$$

and similarly with $X$ and $Y$ swapped.

**Example.** If $\Pr(X = 40, Y = 1) = 0.005$ and $\Pr(X = 40) = 0.02$, then $\Pr(Y = 1 \mid X = 40) = 0.005 / 0.02 = 0.25$. Knowing it's 40 degrees raises the storm probability from 0.05 to 0.25. Conditioning can raise or lower a probability.

Bayes' rule is the basis of MAP detection later: the receiver picks the symbol with the highest probability given what it received.

## Independence

$X$ and $Y$ are independent if, for **every** pair of values,

$$
\Pr(Y = y \mid X = x) = \Pr(Y = y) \quad \text{and} \quad \Pr(X = x \mid Y = y) = \Pr(X = x)
$$

which is equivalent to the joint PMF factorising everywhere. Holding for only some values isn't enough.

## Covariance and Correlation

**Covariance** measures how two RVs vary together, after removing their means:

$$
\mathrm{COV}(X, Y) = E[(X - m_X)(Y - m_Y)] = E[XY] - m_X m_Y
$$

where $E[XY] = \sum_x \sum_y xy \Pr(X = x, Y = y)$.

The **correlation coefficient** normalises this to the range $[-1, 1]$ and measures linear dependence:

$$
\rho_{X,Y} = \frac{\mathrm{COV}(X, Y)}{\sigma_X \sigma_Y}
$$

Three related terms:

- **Uncorrelated:** $\mathrm{COV}(X, Y) = 0$, i.e. $E[XY] = m_X m_Y$.
- **Orthogonal:** $E[XY] = 0$. This is different from uncorrelated unless one of the means is zero.
- **Independent:** the joint distribution factorises.

For example, if $X$ is 0 or 2 with equal probability and $Y = 1$ is a constant, then $\mathrm{COV}(X, Y) = 0$; a constant carries no information about $X$.

### Independent versus Uncorrelated

If $X$ and $Y$ are independent, the double sum for $E[XY]$ splits into $E[X]E[Y]$, so the covariance is zero. **Independence implies uncorrelatedness.**

The converse is false in general. Uncorrelated only rules out a *linear* relationship; there can still be a non-linear one (see the $Y = X^2$ example below). The independent RVs are a subset of the uncorrelated ones.

The one important exception is the jointly Gaussian case, where uncorrelated does imply independent.

## Continuous RVs

Everything above carries over by replacing sums with integrals (and only dividing where the denominator is non-zero).

$$
F_{X,Y}(x, y) = \Pr(X \le x, Y \le y) = \int_{-\infty}^{x} \int_{-\infty}^{y} f_{X,Y}(x', y')\,dy'\,dx', \qquad f_{X,Y}(x, y) = \frac{\partial^2 F_{X,Y}(x, y)}{\partial x\,\partial y}
$$

The order of integration can be swapped. Marginals integrate out the other variable:

$$
f_X(x) = \int_{-\infty}^{\infty} f_{X,Y}(x, y)\,dy, \qquad F_X(x) = F_{X,Y}(x, \infty)
$$

and the joint PDF integrates to 1 over the whole plane.

### Jointly Gaussian RVs

For zero-mean jointly Gaussian $X \sim \mathcal{N}(0, \sigma_X^2)$ and $Y \sim \mathcal{N}(0, \sigma_Y^2)$ with correlation coefficient $\rho$:

$$
f_{X,Y}(x, y) = \frac{1}{2\pi\sigma_X\sigma_Y\sqrt{1 - \rho^2}} \exp\left( -\frac{1}{2(1 - \rho^2)} \left[ \frac{x^2}{\sigma_X^2} + \frac{y^2}{\sigma_Y^2} - \frac{2\rho xy}{\sigma_X\sigma_Y} \right] \right)
$$

For non-zero means, replace $x$ with $x - m_X$ and $y$ with $y - m_Y$. As $\rho$ grows, the elliptical contours of the PDF tilt and stretch along a line.

Setting $\rho = 0$ makes the cross term vanish and the PDF splits into $f_X(x) f_Y(y)$. So for jointly Gaussian RVs, **uncorrelated means independent**. This is why Gaussian noise samples are so convenient to work with.

## Functions of a Random Variable

If $Y = g(X)$ and we know the distribution of $X$, what is the distribution of $Y$?

### Discrete Case

Collect all the $x$ values that map to each $y$ and add their probabilities.

**Example.** $X$ takes $\pm 2$ with probability $1/8$ each and $-1, 0, 1$ with probability $1/4$ each. For $Y = X^2$:

- $\Pr(Y = 0) = \Pr(X = 0) = 1/4$
- $\Pr(Y = 1) = \Pr(X = -1) + \Pr(X = 1) = 1/2$
- $\Pr(Y = 4) = \Pr(X = -2) + \Pr(X = 2) = 1/4$

Here $X$ and $Y$ are uncorrelated, since $E[X] = 0$ and $E[XY] = E[X^3] = 0$ by symmetry. They are clearly not independent, though: knowing $X$ fixes $Y$ exactly.

### Continuous Case

Start from the CDF, $\Pr(Y \le y) = \Pr(g(X) \le y)$. For the PDF, if $x_i$ are all the solutions of $g(x) = y$:

$$
f_Y(y) = \sum_i \frac{f_X(x_i)}{\lvert g'(x_i) \rvert}
$$

The absolute value keeps the PDF positive; the derivative accounts for how $g$ stretches or squashes intervals.

**Linear function of a Gaussian.** Let $Y = aX + b$ with $X \sim \mathcal{N}(0, \sigma_X^2)$. There is one solution, $x = (y - b)/a$, and $g'(x) = a$, so

$$
f_Y(y) = \frac{1}{\lvert a \rvert} f_X\left(\frac{y - b}{a}\right) = \frac{1}{\sqrt{2\pi a^2 \sigma_X^2}} \exp\left( -\frac{(y - b)^2}{2 a^2 \sigma_X^2} \right)
$$

So $Y \sim \mathcal{N}(b, a^2\sigma_X^2)$: a linear function of a Gaussian is still Gaussian. Amplifying and offsetting Gaussian noise keeps it Gaussian.

**Linear function of a uniform.** With $X \sim U(c, d)$ and $a > 0$, the same formula gives $Y$ uniform on $[ac + b, ad + b]$ with height $1/(a(d - c))$. The interval is stretched by $a$ and shifted by $b$, and the height scales down so the area stays 1.

## Mean of a Function of an RV

There are two ways to find $E[Y]$ when $Y = g(X)$:

1. Find $f_Y(y)$ first, then compute $\int y f_Y(y)\,dy$.
1. Skip $f_Y$ and compute $E[g(X)] = \int g(x) f_X(x)\,dx$ directly.

The second is usually easier. For the uniform example, both give $E[Y] = a(c + d)/2 + b$.

The variance follows from the properties of variance: $\sigma_X^2 = (d - c)^2/12$, so $\sigma_Y^2 = a^2 (d - c)^2 / 12$.

Working out $E[XY] = E[X(aX + b)]$ and dividing the covariance by $\sigma_X \sigma_Y$ gives $\rho = 1$ (for $a > 0$). That makes sense: $Y$ is an exact linear function of $X$, which is the strongest possible linear dependence.
