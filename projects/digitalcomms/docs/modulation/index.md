# Modulation

Digital modulation maps a bit stream onto analogue waveforms that can be sent over a physical channel. It has two parts:

- **Baseband processing**: map bits (or groups of bits) to pulse amplitudes.
- **Passband modulation**: shift those baseband waveforms up to a carrier frequency $f_c$ (often GHz for wireless).

A sinusoidal carrier has three knobs that can carry information: amplitude, phase and frequency. Every scheme in this section turns one or more of those knobs.

This page covers signal space analysis, the geometric toolkit used to describe and compare every modulation scheme. The rest of the section applies it:

- [Binary Modulation](./binary.md): BASK (on–off keying), BPSK and BFSK.
- [QPSK and M-ary PSK](./mpsk.md): two orthogonal carriers, symbols vs bits, Gray mapping.
- [PAM and QAM](./pam_qam.md): multi-level amplitude schemes and general 2D constellations.
- [Comparing Modulation Schemes](./comparison.md): bandwidth efficiency against energy efficiency.

How the receiver recovers the symbols (correlator, ML and minimum-distance detection, error rates) is covered in [Detection](../detection/index.md).

## Why a geometric view

A transmitted signal is a function of time, but if all possible signals are built from a small number of fixed waveforms, each signal can be treated as a point in an $N$-dimensional space. Energy, similarity and distance between signals then become ordinary vector calculations. Distance in particular is what governs how easily noise causes one signal to be mistaken for another.

The dimension $N$ is the number of independent waveforms needed, not the number of signals:

- Two signals using the same pulse shape at different amplitudes need one dimension (two points on a line).
- Two signals using genuinely different shapes need two dimensions.

## Vector space refresher

For vectors $\mathbf{x}, \mathbf{y} \in \mathbb{R}^N$:

$$
\langle \mathbf{x}, \mathbf{y} \rangle = \sum_{i=1}^{N} x_i y_i, \qquad \lVert \mathbf{x} \rVert = \sqrt{\langle \mathbf{x}, \mathbf{x} \rangle}, \qquad d = \lVert \mathbf{x} - \mathbf{y} \rVert = \sqrt{\sum_{i=1}^{N} (x_i - y_i)^2}
$$

- The inner product is a projection: $\langle \mathbf{x}, \mathbf{e}_k \rangle = x_k$, so $\mathbf{x} = \sum_k x_k \mathbf{e}_k$.
- **Orthogonal**: $\langle \mathbf{x}, \mathbf{y} \rangle = 0$. Any $N$ mutually orthogonal vectors form a basis.
- **Orthonormal**: orthogonal and unit norm. For example $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ are orthonormal; $2\mathbf{e}_1, 4\mathbf{e}_2, \mathbf{e}_3$ are orthogonal but not orthonormal. Both are bases.

## Inner product for signals

For signals defined on $[0, T]$ the sum becomes an integral:

$$
\langle s_1, s_2 \rangle = \int_0^T s_1(t)\, s_2(t)\, dt
$$

This gives the signal versions of the vector quantities:

| Quantity | Vector | Signal |
| --- | --- | --- |
| Inner product | $\sum_i x_i y_i$ | $\int_0^T s_1(t) s_2(t)\, dt$ |
| Energy (norm squared) | $\lVert \mathbf{x} \rVert^2$ | $E = \int_0^T s^2(t)\, dt$ |
| Distance | $\sqrt{\sum_i (x_i - y_i)^2}$ | $d_{ij} = \sqrt{\int_0^T (s_i(t) - s_j(t))^2\, dt}$ |

Signals $\Psi_1(t), \dots, \Psi_N(t)$ on $[0, T]$ are **orthonormal** if

$$
\langle \Psi_i, \Psi_j \rangle = \int_0^T \Psi_i(t) \Psi_j(t)\, dt =
\begin{cases} 1 & i = j \\ 0 & i \neq j \end{cases}
$$

That is, each has unit energy and they are mutually orthogonal. Such a set is a basis for a signal space.

### Example: checking orthonormality

Let $\Psi_1(t) = \tfrac{1}{2}$ on $[0, 4]$, and $\Psi_2(t) = \tfrac{1}{2}$ on $[0, 2)$ and $-\tfrac{1}{2}$ on $[2, 4]$.

- $E_1 = \int_0^4 \tfrac{1}{4}\, dt = 1$ and $E_2 = \int_0^2 \tfrac{1}{4}\, dt + \int_2^4 \tfrac{1}{4}\, dt = 1$.
- $\langle \Psi_1, \Psi_2 \rangle = \int_0^2 \tfrac{1}{4}\, dt - \int_2^4 \tfrac{1}{4}\, dt = 0$.

Both unit energy and orthogonal, so they are orthonormal.

## Finding a basis: Gram–Schmidt

Given a set of $M$ signals, Gram–Schmidt orthogonalisation produces an orthonormal basis of dimension $N \le M$ ($N < M$ when some signals are linear combinations of others):

1. Normalise the first signal: $\Psi_1 = s_1 / \sqrt{E_1}$.
1. For each subsequent signal, subtract its projections onto the basis found so far: $g_k(t) = s_k(t) - \sum_{j<k} \langle s_k, \Psi_j \rangle \Psi_j(t)$.
1. If $g_k$ has non-zero energy, normalise it to get the next basis function; if it is zero, $s_k$ adds no new dimension.

In practice the modulation schemes in this section have obvious bases (normalised carriers), so Gram–Schmidt is rarely needed explicitly.

## Signal vectors

With an orthonormal basis $\lbrace \Psi_j \rbrace_{j=1}^{N}$, project each signal onto each basis function:

$$
s_{i,j} = \langle s_i, \Psi_j \rangle = \int_0^T s_i(t) \Psi_j(t)\, dt
$$

The signal is then represented by the vector $\mathbf{s}_i = [s_{i,1}, \dots, s_{i,N}]$, and it can be rebuilt (synthesised) as

$$
s_i(t) = \sum_{j=1}^{N} s_{i,j} \Psi_j(t)
$$

The coordinates depend on the chosen basis, so a vector representation is only meaningful alongside its basis. "Geometric representation" and "vector representation" mean the same thing here.

## Energy, inner product and distance from vectors

Substituting the expansion into the integrals, the cross terms vanish by orthonormality, leaving:

$$
E_i = \sum_{j=1}^{N} s_{i,j}^2, \qquad \langle s_i, s_k \rangle = \sum_{j=1}^{N} s_{i,j} s_{k,j}, \qquad d_{i,k} = \sqrt{\sum_{j=1}^{N} (s_{i,j} - s_{k,j})^2}
$$

So once the vectors are known, no more integration is required.

### Worked example

Take three unit-energy rectangular basis pulses: $\Psi_1 = 1$ on $[0,1)$, $\Psi_2 = -1$ on $[1,2)$, $\Psi_3 = 1$ on $[2,3)$. The signals

- $s_1(t) = 2$ on $[0,1)$,
- $s_2(t) = -4$ on $[0,2)$,
- $s_3(t) = 3$ on $[0,3)$

map to $\mathbf{s}_1 = [2, 0, 0]$, $\mathbf{s}_2 = [-4, 4, 0]$ and $\mathbf{s}_3 = [3, -3, 3]$, so for instance $s_2(t) = -4\Psi_1(t) + 4\Psi_2(t)$. Then:

- Energies: $E_1 = 4$, $E_2 = 16 + 16 = 32$, $E_3 = 9 + 9 + 9 = 27$.
- Inner product: $\langle s_2, s_3 \rangle = (-4)(3) + (4)(-3) + 0 = -24$.
- Distance: $d_{2,3} = \sqrt{(-7)^2 + 7^2 + (-3)^2} = \sqrt{107}$.

Integrating the original waveforms gives the same answers, which is a useful self-check.

## Constellations

The set of signal vectors for a modulation scheme, plotted in signal space, is its **constellation**; each point is a **symbol**. Two numbers summarise a constellation for performance purposes:

- **Average energy** $E_{\text{ave}} = \frac{1}{M} \sum_{m} E_m$ (assuming equally likely symbols): the cost.
- **Minimum distance** $d_{\min} = \min_{m \neq n} d_{m,n}$: the robustness, since noise most often pushes a received point towards its nearest neighbour.

Good constellation design maximises $d_{\min}$ for a given $E_{\text{ave}}$.
