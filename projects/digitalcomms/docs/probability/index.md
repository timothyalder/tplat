# Probability and Random Variables

Communication channels are imperfect. A wireless signal reflects and diffracts off buildings and trees, and a wired signal picks up noise from electrons vibrating in the conductor. These effects can't be predicted deterministically, so the channel is modelled with random variables and random processes instead.

The rest of this section builds that toolkit:

- [Random Variable Distributions](./distributions.md): PMF, PDF, CDF, moments, and the distributions that show up in comms.
- [Joint Distributions and Functions of Random Variables](./joint.md): working with more than one RV at once.
- [Random Processes](./random_processes.md): random signals over time, and the AWGN noise model.

## Random Experiments

**Random experiment:** an experiment whose outcome can't be predicted with certainty, e.g. flipping a coin, rolling a dice, or a football match.

**Sample space:** the set of all possible outcomes of a random experiment, usually written $\Omega$. For example:

- rolling a six-sided dice: $\Omega = \lbrace 1, 2, 3, 4, 5, 6 \rbrace$
- tossing a coin: $\Omega = \lbrace \text{H}, \text{T} \rbrace$
- a match between teams A and B: $\Omega = \lbrace \text{A wins}, \text{B wins}, \text{draw} \rbrace$

**Event:** any subset of the sample space. "The dice lands on an even number" is the event $\lbrace 2, 4, 6 \rbrace$; "the match is not a draw" is $\lbrace \text{A wins}, \text{B wins} \rbrace$.

Two events that can't happen at the same time are **mutually exclusive**, e.g. "dice shows 1" and "dice shows an even number".

## Probability

Probability describes how likely an event is when the random experiment is run. It is written $\Pr$ or just $P$.

Some probabilities are easy to work out from symmetry (a fair dice lands on an even number with probability $3/6 = 1/2$). Others, like the chance of a particular match ending in a draw, are hard to model at all.

The probabilities of every outcome in the sample space make up the probability distribution, and they must sum (or integrate) to one: something in the sample space always happens.

## Random Variables

A random variable (RV) is a mapping from the sample space to the real numbers. Equivalently, it is a function that assigns a real number to each outcome. The set of numbers it can produce are its possible values.

Usually the mapping is the natural one, but the same sample space can support many different RVs:

- dice, natural mapping: outcome $k \mapsto k$, giving values $\lbrace 1, \dots, 6 \rbrace$
- dice, parity mapping: odd outcomes $\lbrace 1, 3, 5 \rbrace \mapsto 1$ and even outcomes $\lbrace 2, 4, 6 \rbrace \mapsto 0$
- football, from team A's point of view: win $\mapsto 3$, loss $\mapsto 0$, draw $\mapsto 1$ (competition points)

The values don't have to be numbers; generic symbols are sometimes used, which is handy for things like modulation symbols.

For the mapping to be a valid RV:

1. It must cover the entire sample space: every outcome is assigned a value.
1. Each outcome is assigned exactly one value. Mapping $\lbrace 1, 3, 5 \rbrace$ to $1$ is fine; mapping outcome $1$ to both $0$ and $1$ is not.

Many outcomes may share a value, but one outcome can't have several.

### Discrete Random Variables

A discrete RV takes values from a finite or countably infinite set, e.g. the number of goals a player scores in a match, or the bit value from a binary source.

### Continuous Random Variables

A continuous RV takes values from an interval of the real line, e.g. the volume of water you drink in a day, or the noise voltage at a receiver.

### Notation

- RVs are written in capitals: $X$, $Y$.
- A particular value is written in lower case: $x$, $y$.
- $\Pr(X = x)$ is read "the probability that the RV $X$ takes the value $x$".

## Why This Matters for Comms

At the receiver, both the transmitted bits and the noise are unknown in advance. Modelling the source as a discrete RV (bits) and the noise as a continuous RV (voltage) is what lets us later compute the probability that the receiver guesses a bit wrongly, and then design modulation, detection and coding schemes to drive that probability down.
