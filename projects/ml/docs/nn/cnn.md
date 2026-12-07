# Convolutional Neural Networks

A [fully-connected network](./index.md#multi-layer-perceptron) is a poor fit for images. A $224 \times 224$ colour image flattened into a vector has $224 \times 224 \times 3 = 150{,}528$ inputs, so a single hidden layer of 1024 neurons already needs over 154 million weights. Furthermore, flattening throws away the fact that neighbouring pixels are related, and a cat in the top-left corner has to be learned separately from a cat in the bottom-right.

A **convolutional neural network** (CNN) fixes both problems by sliding a small kernel of learned weights across the image. The same kernel is reused at every position (**weight sharing**), and each output only looks at a small local patch of the input.

## Correlation and Convolution

### Correlation

**Correlation** ($\otimes$) slides a kernel $H$ of size $(2k+1) \times (2k+1)$ over the image $F$, multiplying overlapping values and summing them:

$$
G[x, y] = \sum_{u=-k}^{k}\sum_{v=-k}^{k} H[u, v]\,F[x + u, y + v]
$$

### Convolution

**Convolution** ($*$) is the same operation, except the kernel is flipped (bottom to top and right to left) first:

$$
G[x, y] = \sum_{u=-k}^{k}\sum_{v=-k}^{k} H[u, v]\,F[x - u, y - v]
$$

For a symmetric kernel, like a Gaussian, the two are identical. The flip matters in classical image processing because convolution is associative — e.g., smoothing then differentiating, $S * (G * I)$, is the same as convolving once with the pre-computed kernel $(S * G) * I$, which is far cheaper.

> Despite the name, the "convolution" layers in deep learning frameworks actually compute **correlation** — PyTorch's `nn.Conv2d` documentation says so explicitly [1]. Since the kernel weights are learned rather than designed, the network simply learns the flipped kernel, so the distinction doesn't matter.

### Output Size

For an input of width $n$, a kernel of width $k$, padding $p$ on each side and stride $s$, the output width is:

$$
n_{\text{out}} = \left\lfloor \frac{n + 2p - k}{s} \right\rfloor + 1
$$

- **Padding** adds a border (usually zeros) around the input so the kernel can be centred on edge pixels. A $k \times k$ kernel with $p = \frac{k-1}{2}$ and $s = 1$ keeps the output the same size as the input ("same" padding).
- **Stride** is how many pixels the kernel moves between positions. A stride of 2 roughly halves the output width.

## Receptive Field

The **receptive field** of a neuron is the region of the original input image that can influence it. A single $3 \times 3$ convolution has a $3 \times 3$ receptive field, but stacking them grows it:

```mermaid
flowchart BT
    i["Input"] --> c1["3×3 conv → receptive field 3×3"] --> c2["3×3 conv → receptive field 5×5"] --> c3["3×3 conv → receptive field 7×7"]
```

With stride 1, $L$ stacked $k \times k$ layers give a receptive field of $1 + L(k - 1)$. This is what gives deeper layers contextual information about the image, and why they end up detecting larger and more abstract features (edges → textures → object parts → objects).

Notably, two stacked $3 \times 3$ layers see the same $5 \times 5$ region as a single $5 \times 5$ layer, but use $2 \times 9 = 18$ weights per channel pair instead of 25, and get an extra non-linearity in between. This is why modern architectures like VGG [2] and ResNet [3] use almost exclusively $3 \times 3$ kernels.

## Pooling

A **pooling** layer downsamples its input by summarising each patch with a single value — usually the maximum (**max pooling**). A $2 \times 2$ max pool with stride 2 halves the width and height, which also doubles the receptive field of every layer after it. Pooling has no learned weights.

## Example Architecture

A simple CNN for classifying the KMNIST dataset [4] (28 × 28 greyscale handwritten Japanese characters, 10 classes):

| Layer | Output shape | Parameters |
| --- | --- | --- |
| Input | $1 \times 28 \times 28$ | — |
| $5 \times 5$ conv, 32 filters, stride 1, padding 2 + ReLU | $32 \times 28 \times 28$ | 832 |
| $2 \times 2$ max pool, stride 2 | $32 \times 14 \times 14$ | 0 |
| $3 \times 3$ conv, 64 filters, stride 1, padding 1 + ReLU | $64 \times 14 \times 14$ | 18,496 |
| $2 \times 2$ max pool, stride 2 | $64 \times 7 \times 7$ | 0 |
| Flatten | $3136$ | 0 |
| Fully-connected + ReLU | $1024$ | 3,212,288 |
| Fully-connected | $10$ | 10,250 |

Each conv layer has (kernel width × kernel height × input channels + 1 bias) × filters parameters, e.g., $(3 \times 3 \times 32 + 1) \times 64 = 18{,}496$.

Of the 3,241,866 total parameters, over 99% sit in the first fully-connected layer. The two conv layers that do all the actual feature extraction account for less than 1%, which shows just how efficient weight sharing is.

## Dilated Convolution

For tasks like segmentation, where every pixel needs a label, we want large receptive fields without pooling away the spatial resolution. A **dilated** (or atrous) convolution [5] does this by spacing the kernel elements apart with a dilation rate $d$:

$$
k_{\text{eff}} = k + (k - 1)(d - 1)
$$

So a $3 \times 3$ kernel with $d = 2$ covers a $5 \times 5$ area using only 9 weights. Stacking layers with increasing dilation ($d = 1, 2, 4, 8, \ldots$) grows the receptive field exponentially with depth, rather than linearly.

## U-Net

**U-Net** [6] is an encoder–decoder architecture originally designed for biomedical image segmentation:

- The **encoder** repeatedly convolves and downsamples, decreasing the spatial resolution while increasing the number of feature channels.
- The **bottleneck** forces the model to capture the variance of the image in a low-dimensional feature space, which prevents overfitting. By this point, every feature knows about the global context of the image.
- The **decoder** upsamples back to the original resolution to produce a per-pixel output.
- **Skip connections** concatenate each encoder level's features onto the matching decoder level. Without these, fine local detail (e.g., exact boundary positions) would be lost through the bottleneck.

```mermaid
block-beta
    columns 7
    e1["64 ch · H×W"] space:5 d1["64 ch · H×W"]
    space e2["128 ch · H/2"] space:3 d2["128 ch · H/2"] space
    space:2 e3["256 ch · H/4"] space d3["256 ch · H/4"] space:2
    space:3 b["Bottleneck<br/>512 ch · H/8"] space:3
    e1 -- "pool" --> e2
    e2 -- "pool" --> e3
    e3 -- "pool" --> b
    b -- "up" --> d3
    d3 -- "up" --> d2
    d2 -- "up" --> d1
    e1 -- "skip" --> d1
    e2 -- "skip" --> d2
    e3 -- "skip" --> d3
    classDef enc fill:#bee3f8,stroke:#2b6cb0
    classDef dec fill:#c6f6d5,stroke:#276749
    class e1,e2,e3 enc
    class d1,d2,d3 dec
```

The channel counts above are illustrative — the original U-Net goes one level deeper, to 1024 channels at the bottleneck.

## References

[1] PyTorch Contributors (n.d.) *Conv2d*. PyTorch Documentation. [Online]. Available at: https://pytorch.org/docs/stable/generated/torch.nn.Conv2d.html

[2] Simonyan, K. and Zisserman, A. (2015) *Very Deep Convolutional Networks for Large-Scale Image Recognition*. ICLR. [Online]. Available at: https://arxiv.org/abs/1409.1556

[3] He, K., *et al.* (2016) *Deep Residual Learning for Image Recognition*. CVPR. [Online]. Available at: https://arxiv.org/abs/1512.03385

[4] Clanuwat, T., *et al.* (2018) *Deep Learning for Classical Japanese Literature*. NeurIPS Workshop on Machine Learning for Creativity and Design. [Online]. Available at: https://arxiv.org/abs/1812.01718

[5] Yu, F. and Koltun, V. (2016) *Multi-Scale Context Aggregation by Dilated Convolutions*. ICLR. [Online]. Available at: https://arxiv.org/abs/1511.07122

[6] Ronneberger, O., Fischer, P. and Brox, T. (2015) *U-Net: Convolutional Networks for Biomedical Image Segmentation*. MICCAI. [Online]. Available at: https://arxiv.org/abs/1505.04597
