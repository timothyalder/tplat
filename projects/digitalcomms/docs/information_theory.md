# Information Theory

Modulation and channel coding each trade data rate against error rate in their own way. Information theory asks
what the best possible trade is: how much information a source really produces, and how fast data can be sent
through a noisy channel with arbitrarily few errors. It also gives the "bit" its precise meaning as a unit of
information.

## Information and uncertainty

A message carries information only if it resolves something the receiver did not already know. If the receiver
already knows the outcome, there is no information. So an **information source** is modelled as a discrete random
variable $X$ with outcomes $\lbrace x_1, \dots, x_K \rbrace$ and probabilities $p(x) = \Pr\lbrace X = x \rbrace$, and
the amount of information it produces is measured by how uncertain its outcome is.

## Entropy

The **entropy** of a discrete random variable is

$$
H(X) = -\sum_{x} p(x) \log p(x) = \mathbb{E}\left[ -\log p(X) \right].
$$

With $\log_2$ the unit is bits; with $\ln$ it is nats. Base 2 is assumed throughout.

Properties:

- $H(X) \ge 0$, with equality only when one outcome is certain.
- $H(X)$ depends only on the probabilities, not on the outcome values. A variable taking 3 or 5 with probabilities
  $m$ and $1-m$ has the same entropy as one taking 1 or 0.
- For $K$ outcomes, $H(X) \le \log_2 K$, with equality when all outcomes are equally likely.

### Example: Bernoulli source

If $X = 1$ with probability $m$ and $0$ with probability $1 - m$,

$$
H(X) = -m \log_2 m - (1-m) \log_2 (1-m).
$$

This binary entropy function is 0 at $m = 0$ and $m = 1$ (no uncertainty) and peaks at 1 bit when $m = 1/2$.

## Joint and conditional entropy

For a pair $(X, Y)$ with joint distribution $p(x, y)$:

$$
H(X, Y) = -\sum_{x}\sum_{y} p(x, y) \log p(x, y),
$$

$$
H(Y \mid X) = -\sum_{x}\sum_{y} p(x, y) \log p(y \mid x) = \sum_{x} p(x) H(Y \mid X = x).
$$

$H(X, Y)$ is the total uncertainty in the pair; $H(Y \mid X)$ is what remains uncertain about $Y$ once $X$ is known.

- $\max\lbrace H(X), H(Y) \rbrace \le H(X, Y) \le H(X) + H(Y)$, with the upper bound reached when $X$ and $Y$ are
  independent.
- Conditioning never increases entropy: $H(Y \mid X) \le H(Y)$.
- Chain rule: $H(X, Y) = H(X) + H(Y \mid X) = H(Y) + H(X \mid Y)$.

Conditional probabilities come from the joint table via Bayes' rule, $p(y \mid x) = p(x, y)/p(x)$, with the
marginal $p(x) = \sum_y p(x, y)$ from the law of total probability.

## Mutual information

The **mutual information** is how much knowing one variable reduces uncertainty about the other:

$$
I(X; Y) = \sum_{x}\sum_{y} p(x, y) \log \frac{p(x, y)}{p(x)\,p(y)}.
$$

Equivalent forms and properties:

$$
I(X; Y) = H(X) - H(X \mid Y) = H(Y) - H(Y \mid X) = H(X) + H(Y) - H(X, Y).
$$

- It is symmetric, $I(X; Y) = I(Y; X)$, and non-negative, zero only for independent variables.
- $I(X; X) = H(X)$: a variable tells you everything about itself.

In a communication link, $X$ is the channel input and $Y$ the output, and $I(X; Y)$ is the information per channel
use that actually gets through.

### Worked example

Joint distribution (rows $Y$, columns $X$):

| | $X=1$ | $X=2$ | $X=3$ | $X=4$ | $p(y)$ |
| --- | --- | --- | --- | --- | --- |
| $Y=1$ | 1/8 | 1/16 | 1/32 | 1/32 | 1/4 |
| $Y=2$ | 1/16 | 1/8 | 1/32 | 1/32 | 1/4 |
| $Y=3$ | 1/16 | 1/16 | 1/16 | 1/16 | 1/4 |
| $Y=4$ | 1/4 | 0 | 0 | 0 | 1/4 |
| $p(x)$ | 1/2 | 1/4 | 1/8 | 1/8 | |

- $H(X) = \tfrac{1}{2}(1) + \tfrac{1}{4}(2) + 2 \cdot \tfrac{1}{8}(3) = 7/4$ bits; $H(Y) = 2$ bits.
- Given $X = 1$, $Y$ has distribution $(1/4, 1/8, 1/8, 1/2)$ with entropy $7/4$; given $X = 2, 3$ or $4$ the
  conditional entropy is $3/2$. So $H(Y \mid X) = \tfrac{1}{2}\cdot\tfrac{7}{4} + \tfrac{1}{2}\cdot\tfrac{3}{2} = 13/8$
  bits.
- $H(X, Y) = H(X) + H(Y \mid X) = 27/8$ bits, which matches summing $-p \log_2 p$ over the table directly.
- $H(X \mid Y) = H(X, Y) - H(Y) = 11/8$ bits.
- $I(X; Y) = H(Y) - H(Y \mid X) = H(X) - H(X \mid Y) = 3/8$ bits.

## Continuous variables: differential entropy

For a continuous variable with PDF $f(x)$, replace sums with integrals:

$$
h(X) = -\int f(x) \log f(x)\, dx,
$$

and similarly for $h(X, Y)$, $h(Y \mid X)$ and $I(X; Y)$. Lowercase $h$ marks **differential entropy**.

**Uniform on $[0, a]$:** $f(x) = 1/a$, so $h(X) = \log_2 a$. This is negative for $a < 1$, unlike discrete
entropy. Other differences: $h(aX) = h(X) + \log_2 \lvert a \rvert$, whereas $H(aX) = H(X)$ for discrete $X$. Mutual
information keeps its meaning and stays non-negative.

**Gaussian with variance $\sigma^2$:** $h(X) = \tfrac{1}{2}\log_2(2\pi e \sigma^2)$, the largest differential entropy
of any distribution with that variance. This is what makes Gaussian signalling optimal on the AWGN channel.

## Source coding

Source coding represents a source's output as efficiently as possible in bits. The source coding theorem says the
average codeword length $\bar{\ell}$ of any uniquely decodable code satisfies

$$
\bar{\ell} \ge H(X) \text{ bits per symbol},
$$

and codes exist (by coding long blocks of symbols) that get arbitrarily close to $H(X)$. Entropy is therefore the
irreducible information content of the source. Variable-length codes such as Huffman codes approach it by giving
frequent symbols short codewords.

## Channel capacity

The capacity of a channel is the most mutual information any input distribution can push through it:

$$
C = \max_{p(x)} I(X; Y) \text{ bits per channel use}.
$$

Shannon's channel coding theorem: for any rate $R < C$ there are codes with error probability as small as desired;
for $R > C$ reliable communication is impossible. Capacity is a hard limit on every combination of modulation and
coding.

- **Binary symmetric channel** with crossover probability $p$: $C = 1 - H_b(p)$, where $H_b$ is the binary entropy
  function above. At $p = 1/2$ the output is independent of the input and $C = 0$.
- **AWGN channel** with bandwidth $B$, signal power $S$ and noise power $N = N_0 B$ (Shannon–Hartley):

$$
C = B \log_2 \left( 1 + \frac{S}{N} \right) \text{ bits per second}.
$$

## Shannon limit

Write $S = E_b R_b$ and transmit at capacity, $R_b = C$, with spectral efficiency $\eta = C/B$. Then
$\eta = \log_2(1 + \eta\, E_b/N_0)$, so

$$
\frac{E_b}{N_0} = \frac{2^{\eta} - 1}{\eta}.
$$

As $\eta \to 0$ (unlimited bandwidth) this falls to $\ln 2 \approx 0.693$, i.e. $-1.59$ dB. Below this
$E_b/N_0$ no scheme can communicate reliably at any rate. Practical systems are compared by their distance from this
bound and from the $\eta$–$E_b/N_0$ curve: see [the modulation comparison](./modulation/comparison.md) for where
uncoded schemes sit and [channel coding](./coding/index.md) for how coding gain closes the gap.
