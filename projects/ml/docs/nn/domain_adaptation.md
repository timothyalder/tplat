# Domain Adaptation

A model trained on one dataset usually performs much worse on data that looks different, even when the task is exactly the same. For example, a classifier trained on photographs of cars will struggle to classify sketches of cars. The dataset the model is trained on is the **source domain**, the dataset it needs to work on is the **target domain**, and the statistical difference between the two is the **domain gap** (or distribution shift).

**Unsupervised domain adaptation** tries to close this gap when you have labels for the source domain, but **only** unlabelled images from the target domain. This is the realistic case: labelling a new domain is expensive, but collecting unlabelled examples of it usually isn't.

## Fine-tuning

The starting point for most computer vision tasks is a network pretrained on a huge dataset like ImageNet (1.2 million images, 1000 classes) [1], with its final fully-connected layer replaced to output the right number of classes. The whole network is then **fine-tuned** on the new dataset, usually with a small learning rate.

The early layers of a CNN learn generic, low-level features (edges, corners, colour blobs) that are useful in almost any domain. The deeper layers learn features that are increasingly specific to the training data. Accordingly, a common approach is to **freeze** the early layers (i.e., stop them being updated) and only fine-tune the deeper ones. This prevents the network overfitting the low-level features to the new domain, and is also extremely cheap since frozen layers don't need gradients.

## Example: Real → Sketch

As an example, consider fine-tuning an ImageNet-pretrained ResNet-34 [2] on a 10-class subset of the DomainNet dataset [3] (backpack, book, car, pizza, sandwich, snake, sock, tiger, tree and watermelon). The **Real** domain (photographs; 3984 train, 1712 test) is the source, and the **Sketch** domain (greyscale drawings; 1956 train, 841 test) is the target.

Each model below was trained for 20 epochs using Adam ($\eta = 10^{-3}$), a batch size of 64, and 20% of each training set held out for validation. Training images were augmented with random horizontal flips ($p = 0.5$) and random rotations of up to 10°.

| Trained on | Tested on | Accuracy |
| --- | --- | --- |
| Sketch | Sketch | 79.79% |
| Real | Sketch | 41.26% |
| Real + unlabelled Sketch (MMD) | Sketch | 51.37% |

The drop from 79.79% to 41.26% is the domain gap. Features learned on photographs lean heavily on colour and texture, neither of which exist in a greyscale sketch. Adapting with the MMD loss (below) recovered about 10 percentage points without ever showing the model a sketch label. Notably, accuracy on the Real test set also went up slightly (from roughly 91.6% to 92.52%), which suggests the original Real model could've been trained for longer.

> The best MMD epoch was selected using accuracy on a labelled Sketch validation split. This uses target labels for model selection (see [Choosing the Loss Weight](#choosing-the-loss-weight)), so 51.37% is optimistic for a truly unsupervised setting.

## Discrepancy-based Methods

The idea behind these methods is to extract deep features $\Phi(I)$ for a batch of source images and a batch of target images (e.g., the 512-dimensional output of ResNet-34's final pooling layer), then add a loss term that penalises the two sets of features for having different statistics. The network is trained on the **joint loss**:

$$
L = L_{\text{cls}} + \lambda L_{\text{DA}}
$$

where $L_{\text{cls}}$ is the [cross-entropy loss](./loss/index.md#cross-entropy-loss) on the labelled source images, $L_{\text{DA}}$ is the domain adaptation loss, and $\lambda$ weights the two. The classification loss keeps the features useful, while the domain adaptation loss forces them to look the same regardless of the domain they came from.

```mermaid
flowchart LR
    src(["Source images<br/>+ labels"]) --> fs["Feature extractor Φ"]
    tgt(["Target images<br/>(no labels)"]) --> ft["Feature extractor Φ<br/>(shared weights)"]
    fs --> cls["Classifier"] --> lcls["L<sub>cls</sub>"]
    fs --> lda["L<sub>DA</sub>"]
    ft --> lda
    lcls --> L(("L<sub>cls</sub> + λL<sub>DA</sub>"))
    lda --> L
```

### Maximum Mean Discrepancy

**Maximum mean discrepancy** (MMD) [4] compares the mean feature vector of each domain. With the simplest (linear) kernel, it is just the squared Euclidean distance between the two means:

$$
\vec{\mu}_{S} = \frac{1}{n_{S}}\sum_{i=1}^{n_{S}} \Phi(I^{i}_{S}), \qquad
\vec{\mu}_{T} = \frac{1}{n_{T}}\sum_{i=1}^{n_{T}} \Phi(I^{i}_{T}), \qquad
L_{\text{MMD}} = \lVert \vec{\mu}_{S} - \vec{\mu}_{T} \rVert_{2}^{2}
$$

A commonly suggested starting weight is $\lambda = 0.01$. The general form of MMD swaps the linear kernel for a non-linear one (usually Gaussian), which lets it compare higher-order statistics than just the mean.

### CORAL

**CORrelation ALignment** (CORAL) [5] goes one step further and aligns the **covariance** of the two feature distributions, rather than just their means:

$$
L_{\text{CORAL}} = \frac{1}{4d^{2}}\lVert C_{S} - C_{T} \rVert_{F}^{2}
$$

where $d$ is the feature dimension, $\lVert \cdot \rVert_{F}^{2}$ is the squared Frobenius norm (the sum of every element squared), and the covariance of the $n_{S} \times d$ source feature matrix $D_{S}$ is:

$$
C_{S} = \frac{1}{n_{S} - 1}\left(D_{S}^{T}D_{S} - \frac{1}{n_{S}}(\mathbf{1}^{T}D_{S})^{T}(\mathbf{1}^{T}D_{S})\right)
$$

with $C_{T}$ defined the same way for the target features. A commonly suggested starting weight is $\lambda = 10$ — three orders of magnitude larger than for MMD, because the $\frac{1}{4d^{2}}$ term makes the raw loss tiny.

## Domain Adversarial Training

**Domain adversarial training** (DANN) [6] takes a different approach. Instead of hand-picking a statistic to align, it trains a second classifier, the **domain classifier**, to predict whether each feature vector came from the source or target domain.

```mermaid
flowchart LR
    x(["Source + target<br/>images"]) --> f["Feature extractor"]
    f --> c["Label classifier"] --> lc["L<sub>cls</sub><br/>(minimise)"]
    f --> g["Gradient reversal"] --> d["Domain classifier"] --> ld["L<sub>d</sub>"]
```

The domain classifier is trained to minimise its loss $L_{d}$ as normal. However, the feature extractor is trained to minimise $L_{\text{cls}}$ while **maximising** $L_{d}$ — i.e., it tries to be a good label classifier while fooling the domain classifier. If the domain classifier can't tell the domains apart, the features must be domain-invariant.

These two objectives contradict each other, which is addressed by iterative updates. In practice, a **gradient reversal layer** sits between the two: it does nothing on the forward pass, but multiplies the gradient by $-\lambda$ on the backward pass. This lets the whole thing train with a single ordinary [backpropagation](./backprop.md) step.

## Choosing the Loss Weight

The suggested weights ($0.01$ for MMD, $10$ for CORAL) are just starting points, and there's no reason to expect them to work on a different dataset or architecture. The textbook approach to choosing hyperparameters like $\lambda$ is to try several values and keep whichever scores best on a labelled validation set.

However, this assumes the validation set comes from the same distribution as the test set — i.e., that there's no domain gap. In unsupervised domain adaptation, the only labelled validation data comes from the **source** domain. Selecting $\lambda$ on source validation accuracy biases it towards whatever works best on the source domain, which is exactly what we're trying to move away from. Furthermore, if you had enough target labels to validate with properly, you could've just trained on them.

## Implementation Pitfalls

A few mistakes that are easy to make, and that each quietly distort the results rather than causing an error:

- **Returning the distance instead of the squared distance.** Ending the MMD loss in `**0.5` computes $\lVert \vec{\mu}_{S} - \vec{\mu}_{T} \rVert_{2}$ rather than $\lVert \vec{\mu}_{S} - \vec{\mu}_{T} \rVert_{2}^{2}$. This changes the scale of the loss, so a $\lambda$ tuned for one won't suit the other.
- **Freezing layers by the wrong part of the parameter name.** torchvision's ResNet parameters are named like `layer1.0.conv1.weight`, where `layer1` is the stage and `0` is the block within that stage. A condition like `'layer' in name and int(name.split('.')[1]) < 3` reads the **block** index, so it freezes the first three blocks of **every** stage — including the deepest one, `layer4` — rather than the early layers. On ResNet-34, that's 17.44 million of 21.80 million parameters, with the stem (`conv1`/`bn1`) left trainable. Match on the stage name instead, e.g., `name.split('.')[0] in ('conv1', 'bn1', 'layer1', 'layer2')`.
- **Selecting the best epoch on target labels.** Saving whichever epoch scores best on a labelled target validation split uses target labels for model selection, which defeats the point of unsupervised adaptation. Select on source validation accuracy, or train for a fixed number of epochs.
- **Truncating epochs with `zip`.** Pairing batches with `zip(src_loader, tgt_loader)` stops at the shorter loader. In the example above, with roughly 1565 Sketch training images against 3187 Real ones (after the validation split), each epoch would only use about half of the Real images. Cycling the shorter loader (e.g., `itertools.cycle`) fixes this.

## References

[1] Russakovsky, O., *et al.* (2015) *ImageNet Large Scale Visual Recognition Challenge*. International Journal of Computer Vision. [Online]. Available at: https://arxiv.org/abs/1409.0575

[2] He, K., *et al.* (2016) *Deep Residual Learning for Image Recognition*. CVPR. [Online]. Available at: https://arxiv.org/abs/1512.03385

[3] Peng, X., *et al.* (2019) *Moment Matching for Multi-Source Domain Adaptation*. ICCV. [Online]. Available at: https://arxiv.org/abs/1812.01754

[4] Gretton, A., *et al.* (2012) *A Kernel Two-Sample Test*. Journal of Machine Learning Research. [Online]. Available at: https://jmlr.org/papers/v13/gretton12a.html

[5] Sun, B. and Saenko, K. (2016) *Deep CORAL: Correlation Alignment for Deep Domain Adaptation*. ECCV Workshops. [Online]. Available at: https://arxiv.org/abs/1607.01719

[6] Ganin, Y. and Lempitsky, V. (2015) *Unsupervised Domain Adaptation by Backpropagation*. ICML. [Online]. Available at: https://arxiv.org/abs/1409.7495
