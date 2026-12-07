# Loss Functions

## Softmax 

Softmax turns an arbitrary list of numbers into a valid probability distribution, such that they sum to one.

$$
\operatorname{softmax}(\vec{x})_i = \frac{e^{x_i}}{\sum_{j=1}^{n} e^{x_j}}
$$

You first raise $e$ to the power of each value, which makes each value positive and scales them non-linearly. You then divide by the sum of each of these values, which normalises the result.