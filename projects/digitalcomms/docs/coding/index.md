# Channel Coding

Demodulation over a noisy channel always makes some bit errors. Channel coding adds controlled redundancy to the
bit stream so the receiver can detect, and ideally correct, those errors. These notes cover the general ideas;
the sub-pages work through specific code families.

- [Linear block codes](./linear_block.md): generator and parity-check matrices, syndrome decoding, BER after decoding.
- [Hamming codes, cyclic codes and interleaving](./hamming_cyclic.md)
- [Convolutional codes](./convolutional.md): shift-register encoders, state and trellis diagrams.
- [Viterbi decoding](./viterbi.md): maximum-likelihood decoding of convolutional codes.

## Ways to reduce the error rate

There are four broad options once the channel is fixed:

1. **More transmit power** (or less noise). Simple, but costly for battery-powered devices.
1. **Diversity** in time or frequency. The data is effectively sent several times, which costs bandwidth or time.
1. **Automatic repeat request (ARQ).** The receiver only needs to *detect* errors (e.g. with parity bits) and
   replies with an ACK or NACK; on a NACK the packet is resent. Needs a feedback link and works poorly when the
   round-trip delay is long.
1. **Forward error correction (FEC).** Extra bits let the receiver *correct* errors itself with no feedback.
   Cheap to implement in hardware and now used almost everywhere.

Typical FEC deployments:

- Reed–Solomon codes (non-binary block codes): CDs, DVDs, memory.
- LDPC codes (block codes): DVB, Wi-Fi, Ethernet, 5G.
- Convolutional and turbo codes: 2G–4G cellular, satellite links.

## Encoder and decoder model

The channel encoder takes each group of $k$ information bits and maps it to $n > k$ coded bits. The decoder maps
each received group of $n$ bits to its best guess of the original $k$ bits. The $n-k$ extra bits are the
redundancy.

| Term | Definition |
| --- | --- |
| $(n, k)$ code | Maps $k$ information bits to an $n$-bit codeword |
| Code rate | $R = k/n$, usually $1/2 \le R \le 1$ |
| Redundant (parity, check) bits | $n - k$ |

Only binary codes are considered here.

### Modulo-2 arithmetic

All coding arithmetic is over the binary field. Addition is XOR (written $+$ or $\oplus$), so $1 + 1 = 0$ and
subtraction is the same as addition. An XOR of several bits is 1 when there is an odd number of 1s; XNOR is 1
when there is an even number.

## Single parity check code

The simplest code appends one parity bit to $k$ data bits, so $n = k + 1$.

- **Even parity:** choose the parity bit so the total number of 1s is even (the XOR of all bits is 0).
- **Odd parity:** choose it so the total number of 1s is odd.

| Data (7 bits) | Number of 1s | Even parity | Odd parity |
| --- | --- | --- | --- |
| 0000000 | 0 | 00000000 | 00000001 |
| 1010001 | 3 | 10100011 | 10100010 |
| 1101001 | 4 | 11010010 | 11010011 |
| 1111111 | 7 | 11111111 | 11111110 |

The receiver checks parity on each block; a wrong parity flags an error.

**Example (3 data bits, odd parity).** Input 001 110 101 encodes to 0010 1101 1011. Suppose 0011 1101 1101 is
received. Block 1 has even parity, so the error is detected. Block 2 is unchanged. Block 3 has two flipped bits,
so its parity is still odd and the error goes unnoticed.

Limitations:

- An odd number of errors is always detected; an even number never is.
- It cannot correct anything, since it gives no clue which bit flipped.

Block codes extend this idea with more parity bits so they can detect several errors and correct some.

## Block, linear and systematic codes

- **Block code:** an $(n, k)$ block code is a set of $2^k$ length-$n$ codewords. Each $k$-bit block maps to a
  codeword independently of earlier blocks (no memory). Convolutional codes, by contrast, have memory.
- **Linear code:** the modulo-2 sum of any two codewords is also a codeword. Every output bit is a linear (XOR)
  combination of input bits, and the all-zero word is always a codeword.
- **Systematic code:** the information bits appear unchanged inside the codeword, alongside the parity bits. By
  convention here the information bits come first.

A $(5, 2)$ example, showing that the same codeword set can be mapped systematically or not:

| Input | Systematic | Non-systematic |
| --- | --- | --- |
| 00 | 00000 | 10100 |
| 01 | 01111 | 01111 |
| 10 | 10100 | 00000 |
| 11 | 11011 | 11011 |

## Hamming distance and error capability

The **Hamming distance** $d(\mathbf{c}_1, \mathbf{c}_2)$ is the number of positions in which two equal-length
words differ. The **Hamming weight** $w(\mathbf{c})$ is the number of 1s in a word. The **minimum distance**
$d_{\min}$ of a code is the smallest distance between any two distinct codewords. For a linear code,
$d(\mathbf{c}_i, \mathbf{c}_j) = w(\mathbf{c}_i + \mathbf{c}_j)$ and the sum is another codeword, so

$$
d_{\min} = w_{\min} \quad \text{(minimum weight over non-zero codewords)}.
$$

A code with minimum distance $d_{\min}$ can:

$$
\text{detect up to } e = d_{\min} - 1 \text{ errors}, \qquad
\text{correct up to } t = \left\lfloor \frac{d_{\min} - 1}{2} \right\rfloor \text{ errors}.
$$

Intuition: fewer than $d_{\min}$ flips can never turn one codeword into another, so the error is visible. To
correct, the received word must be strictly closer to the true codeword than to any other, which needs spheres of
radius $t$ around each codeword that do not overlap: $2t + 1 \le d_{\min}$.

## Coding gain

Coding lowers the decoded BER at moderate to high SNR, but each coded bit carries only $R$ of an information bit's
energy. To compare fairly, plot BER against $E_b/N_0$ per *information* bit. The **coding gain** is the reduction
in $E_b/N_0$ needed to hit a target BER when coding is used. At low SNR the coded curve can be worse than the
uncoded one, because the energy penalty outweighs the correction ability; past a crossover the coded curve falls
much faster. See [linear block codes](./linear_block.md#bit-error-rate-after-decoding) for the BER expressions and
[the modulation comparison](../modulation/comparison.md) for the uncoded baselines.
