# Loss Functions

## Softmax

Softmax turns an arbitrary list of numbers into a valid probability distribution, such that they sum to one.

$$
\operatorname{softmax}(\vec{x})_i = \frac{e^{x_i}}{\sum_{j=1}^{n} e^{x_j}}
$$

You first raise $e$ to the power of each value, which makes each value positive and scales them non-linearly. You then divide by the sum of each of these values, which normalises the result.

## Quadratic Loss

The **quadratic loss** (or squared error) is the simplest loss function: half the squared difference between the prediction $y$ and the ground truth $y^{*}$.

$$
J = \frac{1}{2}(y - y^{*})^{2}, \qquad \frac{\partial J}{\partial y} = y - y^{*}
$$

The $\frac{1}{2}$ is only there so it cancels when you differentiate. Averaged over a dataset, this is the **mean squared error** (MSE), the default loss for regression. See the [gradient descent worked example](../index.md#worked-example) for it in action.

## Cross-Entropy Loss

For classification, the output is a probability, so we want a loss that measures how far the predicted distribution is from the true one. For a binary classifier predicting $y = P(\text{class } 1)$ with ground truth $y^{*} \in \{0, 1\}$, this is the **binary cross-entropy**:

$$
J = -\big[y^{*}\log(y) + (1 - y^{*})\log(1 - y)\big], \qquad \frac{\partial J}{\partial y} = -\frac{y^{*}}{y} + \frac{1 - y^{*}}{1 - y}
$$

Only one of the two terms is ever non-zero. If the true class is 1, the loss is $-\log(y)$, which goes to zero as $y \to 1$ and to infinity as $y \to 0$. This means confidently wrong predictions are punished extremely heavily, far more so than with the quadratic loss.

For $C$ classes, with a one-hot ground truth vector $\vec{y}^{*}$ and predicted probabilities $\vec{p}$, this generalises to:

$$
L = -\sum_{c=1}^{C} y^{*}_{c}\log(p_{c})
$$

which, since $\vec{y}^{*}$ is one-hot, is just $-\log$ of the probability assigned to the correct class.

## Softmax with Cross-Entropy

In a classifier, the softmax and cross-entropy are almost always used together: the network outputs raw scores (logits) $\vec{z}$, softmax turns them into probabilities $\vec{p}$, and cross-entropy scores them. Notably, when you chain the two, the gradient with respect to the logits simplifies to:

$$
\frac{\partial L}{\partial \vec{z}} = \vec{p} - \vec{y}^{*}
$$

i.e., the predicted probabilities minus the one-hot ground truth. This is why PyTorch's `nn.CrossEntropyLoss` takes logits rather than probabilities [1] — it applies the softmax itself, using this combined gradient, which is both cheaper and more numerically stable than computing the two separately.

### Worked Example

Consider a logistic regression model $\vec{p} = \operatorname{softmax}(W\vec{x} + \vec{b})$ with:

$$
W = \begin{bmatrix} 2 & 0 & 4 \\ 2 & 2 & 6 \\ -1 & 1 & 4 \end{bmatrix}, \quad
\vec{b} = \begin{bmatrix} -2 \\ -1 \\ -2 \end{bmatrix}, \quad
\vec{x} = \begin{bmatrix} -2 \\ -5 \\ 4 \end{bmatrix}, \quad
\vec{y}^{*} = \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix}
$$

First, the logits are $\vec{z} = W\vec{x} + \vec{b} = [10, 9, 11]^{T}$, and the softmax gives $\vec{p} = [0.2447, 0.0900, 0.6652]^{T}$. The model favours the correct class, but not by much ($L = -\log(0.6652) = 0.4076$).

Since $\frac{\partial \vec{z}}{\partial \vec{b}}$ is the identity, the gradient with respect to the bias is just the softmax-cross-entropy gradient:

$$
\frac{\partial L}{\partial \vec{b}} = \vec{p} - \vec{y}^{*} = \begin{bmatrix} 0.2447 \\ 0.0900 \\ -0.3348 \end{bmatrix}
$$

A gradient descent step then pushes the bias of the correct class up, and the other two down, in proportion to how much probability they were wrongly given.

## References

[1] PyTorch Contributors (n.d.) *CrossEntropyLoss*. PyTorch Documentation. [Online]. Available at: https://pytorch.org/docs/stable/generated/torch.nn.CrossEntropyLoss.html
