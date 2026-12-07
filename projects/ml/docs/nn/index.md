# Neural Networks

## Perceptron

The perceptron is the simplest form of neural network. It is a binary classifier consisting of a weights, bias, and an activation function.

```mermaid
flowchart LR
    x1(["x<sub>1</sub>"]) -- "w<sub>1</sub>" --> sum
    x2(["x<sub>2</sub>"]) -- "w<sub>2</sub>" --> sum
    xg["⋮"]:::gap ~~~ sum
    xn(["x<sub>n</sub>"]) -- "w<sub>n</sub>" --> sum
    b(["bias b"]):::bias --> sum
    sum(("Σ w<sub>i</sub>x<sub>i</sub> + b")) --> act["step<br/>activation"] --> y(["ŷ ∈ {0, 1}"])
    classDef gap fill:none,stroke:none
    classDef bias fill:#fefcbf,stroke:#b7791f
```

First, the dot product of the input vector and a weight vector is taken. **The weights control how much each input influences the output.**

A bias is added to the dot product. **The bias controls when the perceptron activates, independent of any input.**

Mathematically, weights tilt the line and bias shifts the line up/down or left/right.

Finally, an activation function converts the continuous numerical output to a discrete binary output.

## Neural Networks

Neural networks extend the perceptron by connecting many neurons across multiple layers.

### Multi-class Classification

A single perceptron only gives one output. To classify between $C$ classes, we instead use a weight matrix $W$ with a column for every class, so that each class gets its own output:

$$
\vec{y} = W^{T}\vec{x} + \vec{b}
$$

where $W$ has shape (number of inputs) $\times$ (number of classes). The predicted class is whichever output is largest. In practice, these outputs are passed through a [softmax](./loss/index.md) to turn them into probabilities.

### Multi-layer Perceptron

A **multi-layer perceptron** (MLP) adds hidden layers between the input and output layers. However, if the hidden layers are just perceptrons with no activation function, the whole network collapses into a single linear layer. For example, two linear layers stacked together:

$$
W_{2}(W_{1}\vec{x} + \vec{b}_{1}) + \vec{b}_{2} = (W_{2}W_{1})\vec{x} + (W_{2}\vec{b}_{1} + \vec{b}_{2}) = W'\vec{x} + \vec{b}'
$$

is still just one linear transform, no matter how many layers you add. Accordingly, a non-linear activation function is applied to the output of every hidden neuron. This gives us a **fully-connected feedforward network**, where every neuron in one layer feeds every neuron in the next.

```mermaid
flowchart LR
    subgraph in[Input layer]
        x1(["x<sub>1</sub>"])
        x2(["x<sub>2</sub>"])
        x3(["x<sub>3</sub>"])
    end
    subgraph hid[Hidden layer]
        h1(("σ"))
        h2(("σ"))
        h3(("σ"))
        h4(("σ"))
    end
    subgraph out[Output layer]
        y1(["y<sub>1</sub>"])
        y2(["y<sub>2</sub>"])
    end
    x1 & x2 & x3 --> h1 & h2 & h3 & h4
    h1 & h2 & h3 & h4 --> y1 & y2
```

### Activation Functions

The three activation functions you'll see most often are:

| Function | Definition | Output range | Notes |
| --- | --- | --- | --- |
| Sigmoid | $\sigma(x) = \frac{1}{1+e^{-x}}$ | $(0, 1)$ | Smooth version of the perceptron's step function. Saturates at both ends, so gradients vanish for large $\lvert x \rvert$. |
| tanh | $\tanh(x) = \frac{e^{x}-e^{-x}}{e^{x}+e^{-x}}$ | $(-1, 1)$ | Zero-centred, but still saturates. |
| ReLU | $\max(0, x)$ | $[0, \infty)$ | Extremely cheap to compute and doesn't saturate for $x > 0$. The default choice for hidden layers. |

The step function used by the original perceptron isn't used in practice, because its gradient is zero everywhere (and undefined at zero). This makes it useless for [gradient descent](#gradient-descent).

## Deep Learning

Deep learning is a somewhat arbitrary definition referring to neural network with >X hidden layers.

The **universal approximation theorem** [1], [2] proved that a network with just **one** hidden layer — i.e., three layers counting the input and output layers — can approximate any continuous function to arbitrary accuracy, given enough hidden neurons and a non-linear activation function. Notably, the theorem says nothing about how many neurons that takes, or whether gradient descent will actually find the right weights. Because of this, nobody thought to scale up architectures. Also computationally difficult. Stagnation in neural networks - thought to be a dead end

AlexNet prompted a revolution, when Ilya figured out how to use graphical processing units (GPUs) to train models of significantly larger parameters counts.

More parameters, more chance for model to learn more complicated embeddings. Magic...

In practice, going deeper allows a far more compact representation of highly non-linear functions than one extremely wide hidden layer would need, and helps training converge to a good optimum.

## Gradient Descent

Training a network means finding the weights $\vec{w}$ that minimise a [loss function](./loss/index.md) $L$. **Gradient descent** does this by repeatedly nudging every weight a small step in the direction that decreases the loss the fastest — i.e., opposite to the gradient:

$$
\vec{w} \leftarrow \vec{w} - \eta \nabla_{\vec{w}} L(\vec{w})
$$

where $\eta$ is the **learning rate**. Too small and training takes forever; too large and the weights overshoot the minimum and the loss diverges.

The gradient for every weight in the network is computed using [backpropagation](./backprop.md).

### Worked Example

Consider a linear regression model $\hat{y} = \vec{w}^{T}\vec{x} + b$ with the quadratic loss $L = \frac{1}{2}(y - \hat{y})^{2}$. The initial weights are $\vec{w} = [6, -4]^{T}$ and $b = -8$, and we take one step with $\eta = 0.01$ on the training sample $\vec{x} = [8, 1]^{T}$, $y = 1$.

First, the forward pass gives $\hat{y} = 6(8) - 4(1) - 8 = 36$, which is a long way off $y = 1$ ($L = 612.5$).

Next, using the chain rule:

$$
\frac{\partial L}{\partial \hat{y}} = \hat{y} - y = 35, \qquad
\frac{\partial L}{\partial \vec{w}} = \frac{\partial L}{\partial \hat{y}}\vec{x} = \begin{bmatrix} 280 \\ 35 \end{bmatrix}, \qquad
\frac{\partial L}{\partial b} = \frac{\partial L}{\partial \hat{y}} = 35
$$

Finally, the update step:

$$
\vec{w} \leftarrow \begin{bmatrix} 6 \\ -4 \end{bmatrix} - 0.01\begin{bmatrix} 280 \\ 35 \end{bmatrix} = \begin{bmatrix} 3.2 \\ -4.35 \end{bmatrix}, \qquad
b \leftarrow -8 - 0.01(35) = -8.35
$$

Notice the weight attached to the larger input ($x_{1} = 8$) moves eight times further than the other one. The gradient scales with the input, which is one of the reasons inputs are normalised before training.

## Batch Normalisation

As the weights of early layers change during training, the distribution of the inputs to every later layer shifts too. This is called **internal covariate shift**, and it means later layers are constantly chasing a moving target.

**Batch normalisation** [3] addresses this by normalising each feature across the current mini-batch $B$, then letting the network learn its own scale $\gamma$ and shift $\beta$:

$$
\hat{x}_{i} = \frac{x_{i} - \mu_{B}}{\sqrt{\sigma_{B}^{2} + \epsilon}}, \qquad y_{i} = \gamma\hat{x}_{i} + \beta
$$

where $\mu_{B}$ and $\sigma_{B}^{2}$ are the batch mean and variance, and $\epsilon$ is a small constant for numerical stability. In practice, this allows much higher learning rates and reduces the need for dropout.

## References

[1] Cybenko, G. (1989) *Approximation by Superpositions of a Sigmoidal Function*. Mathematics of Control, Signals and Systems. [Online]. Available at: https://doi.org/10.1007/BF02551274

[2] Hornik, K. (1991) *Approximation Capabilities of Multilayer Feedforward Networks*. Neural Networks. [Online]. Available at: https://doi.org/10.1016/0893-6080(91)90009-T

[3] Ioffe, S. and Szegedy, C. (2015) *Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift*. ICML. [Online]. Available at: https://arxiv.org/abs/1502.03167
