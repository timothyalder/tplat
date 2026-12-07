# Backpropagation

[Gradient descent](./index.md#gradient-descent) needs the gradient of the loss with respect to **every** weight in the network. For a network with millions of weights, deriving each of these by hand is obviously not an option. **Backpropagation** is the algorithm that computes all of them in a single backwards sweep, by repeatedly applying the chain rule.

## Computational Graphs

Any function can be broken down into a **computational graph** of simple operations (gates), where each node only needs to know how to compute its own output and its own derivative.

For every gate, the gradient flowing backwards is split into three parts:

- the **upstream gradient** $\frac{\partial L}{\partial z}$ — how much the loss changes with the gate's output $z$, received from the node after it;
- the **local gradient** $\frac{\partial z}{\partial x}$ — how much the gate's output changes with its input $x$, which only depends on the gate itself;
- and the **downstream gradient** $\frac{\partial L}{\partial x}$, which is passed back to the node before it.

These are linked by the chain rule:

$$
\underbrace{\frac{\partial L}{\partial x}}_{\text{downstream}} = \underbrace{\frac{\partial L}{\partial z}}_{\text{upstream}} \cdot \underbrace{\frac{\partial z}{\partial x}}_{\text{local}}
$$

This is what makes backpropagation work: every gate does the same small, local calculation, and the gradients for the whole graph fall out of it.

## Worked Example

Consider a single neuron with two inputs and a sigmoid activation:

$$
L = \sigma(w_{0}x_{0} + w_{1}x_{1} + w_{2}) = \frac{1}{1 + e^{-(w_{0}x_{0} + w_{1}x_{1} + w_{2})}}
$$

with $w_{0} = 0.2$, $w_{1} = 0.2$, $w_{2} = 0.3$, $x_{0} = 2$ and $x_{1} = 3$. Broken down into gates, the graph looks like this. Each edge is labelled with its forward value on top, and its backpropagated gradient $\frac{\partial L}{\partial (\cdot)}$ in italics underneath:

```mermaid
flowchart LR
    w0(["w<sub>0</sub>"]) -- "0.20<br/><i>0.337</i>" --> m0(("×"))
    x0(["x<sub>0</sub>"]) -- "2.00<br/><i>0.034</i>" --> m0
    w1(["w<sub>1</sub>"]) -- "0.20<br/><i>0.505</i>" --> m1(("×"))
    x1(["x<sub>1</sub>"]) -- "3.00<br/><i>0.034</i>" --> m1
    m0 -- "0.40<br/><i>0.168</i>" --> a0(("+"))
    m1 -- "0.60<br/><i>0.168</i>" --> a0
    a0 -- "1.00<br/><i>0.168</i>" --> a1(("+"))
    w2(["w<sub>2</sub>"]) -- "0.30<br/><i>0.168</i>" --> a1
    a1 -- "1.30<br/><i>0.168</i>" --> neg(("×−1"))
    neg -- "−1.30<br/><i>−0.168</i>" --> ex(("exp"))
    ex -- "0.27<br/><i>−0.618</i>" --> p1(("+1"))
    p1 -- "1.27<br/><i>−0.618</i>" --> inv(("1/x"))
    inv -- "0.79<br/><i>1.00</i>" --> L(["L"])
```

> Notice the gradient on each weight is the upstream gradient times the *other* input — e.g., $w_{0}$ gets $0.168 \times x_{0} = 0.337$. A multiply gate swaps its inputs on the way back, as explained [below](#gate-patterns).

### Forward Pass

Working left to right: $w_{0}x_{0} = 0.4$, $w_{1}x_{1} = 0.6$, so the weighted sum is $s = 0.4 + 0.6 + 0.3 = 1.3$. Then $e^{-1.3} = 0.2725$, $1 + 0.2725 = 1.2725$, and finally $L = 1/1.2725 = 0.7858$.

### Backward Pass

Working right to left, starting with $\frac{\partial L}{\partial L} = 1$:

| Gate | Local gradient | Upstream $\times$ local = downstream |
| --- | --- | --- |
| $\frac{1}{x}$ | $-\frac{1}{x^{2}} = -\frac{1}{1.2725^{2}}$ | $1 \times -0.6175 = -0.6175$ |
| $+1$ | $1$ | $-0.6175 \times 1 = -0.6175$ |
| $e^{x}$ | $e^{x} = e^{-1.3}$ | $-0.6175 \times 0.2725 = -0.1683$ |
| $\times -1$ | $-1$ | $-0.1683 \times -1 = 0.1683$ |
| $+$ (both) | $1$ | $0.1683$ to each input |
| $\times$ ($w_{0}x_{0}$) | $x_{0}$ for $w_{0}$, $w_{0}$ for $x_{0}$ | $\frac{\partial L}{\partial w_{0}} = 0.1683 \times 2 = 0.3366$, $\frac{\partial L}{\partial x_{0}} = 0.1683 \times 0.2 = 0.0337$ |
| $\times$ ($w_{1}x_{1}$) | $x_{1}$ for $w_{1}$, $w_{1}$ for $x_{1}$ | $\frac{\partial L}{\partial w_{1}} = 0.1683 \times 3 = 0.5049$, $\frac{\partial L}{\partial x_{1}} = 0.1683 \times 0.2 = 0.0337$ |

So $\frac{\partial L}{\partial w_{2}} = 0.1683$, and that's every gradient in the graph from a single backwards sweep.

### Collapsing Gates

You don't have to break a graph down into the smallest possible gates. Notably, the four gates on the right ($\times -1$, $\exp$, $+1$, $\frac{1}{x}$) are just the sigmoid function, which has a famously neat derivative:

$$
\frac{d\sigma}{dx} = \sigma(x)\big(1 - \sigma(x)\big)
$$

Plugging in the forward value, $0.7858 \times (1 - 0.7858) = 0.1683$, which is exactly the gradient we got at the input to the $\times -1$ gate after four steps. Frameworks like PyTorch do this for you: each built-in operation ships with its own hand-written backward function.

## Gate Patterns

A handful of gates come up so often that it's worth knowing how they route gradients without working through the maths each time:

| Gate | Forward | Backward |
| --- | --- | --- |
| **Add** | $z = x + y$ | **Distributes** — every input gets a copy of the upstream gradient. |
| **Multiply** | $z = xy$ | **Swaps** — each input gets the upstream gradient multiplied by the *other* input. |
| **Copy** (fan-out) | $x$ is used by several later nodes | **Sums** — the gradients coming back from each use are added together. |
| **Max** | $z = \max(x, y)$ | **Routes** — the whole upstream gradient goes to whichever input was largest; the rest get zero. |

The max gate is why a ReLU passes gradients through unchanged for positive inputs and blocks them entirely for negative ones.
