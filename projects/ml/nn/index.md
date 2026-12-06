## Neural Networks

## Perceptron

The perceptron is the simplest form of neural network. It is a binary classifier consisting of a weights, bias, and an activation function.

``mermaid
perceptron diagram
```

First, the dot product of the input vector and a weight vector is taken. **The weights control how much each input influences the output.**

A bias is added to the dot product. **The bias controls when the perceptron activates, independent of any input.**

Mathematically, weights tilt the line and bias shifts the line up/down or left/right.

Finally, an activation function converts the continuous numerical output to a discrete binary output. 

## Neural Networks

Neural networks extend the perceptron by connecting many neurons across multiple layers.

## Deep Learning

Deep learning is a somewhat arbitrary definition referring to neural network with >X hidden layers.

Universal approximation theorem proved that neural networks with >(2?) hidden layers were capable of approximating any non-linear function. Because of this, nobody thought to scale up architectures. Also computationally difficult. Stagnation in neural networks - thought to be a dead end

AlexNet prompted a revolution, when Ilya figured out how to use graphical processing units (GPUs) to train models of significantly larger parameters counts.

More parameters, more chance for model to learn more complicated embeddings. Magic...