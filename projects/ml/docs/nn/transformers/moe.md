# Mixture of Experts

Mixture of Experts (MoE) is a form of ensemble learning where the same input is passed through multiple "expert" networks, and through a weighting function.

$$
w(x) = \operatorname{softmax}(W_{g}x)
$$

where $W_{g}$ is a learned gating matrix, so $w(x)_{i}$ is the weight given to expert $i$ for input $x$, and the weights sum to one.

The output is the dot product of the vector of expert outputs and the weighting function

$$
f(x) = w(x) \cdot \begin{bmatrix} f_{1}(x) \\ \vdots \\ f_{n}(x) \end{bmatrix} = \sum_{i=1}^{n} w(x)_{i} f_{i}(x)
$$
