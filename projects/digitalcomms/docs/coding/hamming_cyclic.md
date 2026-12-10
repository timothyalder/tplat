# Hamming Codes, Cyclic Codes and Interleaving

Two important families of [linear block codes](./linear_block.md), and a simple trick for dealing with errors
that arrive in bursts.

## Hamming codes

Hamming codes are linear block codes with $d_{\min} = 3$, so they detect up to two errors or correct any single
error. For an integer $m \ge 2$ (the number of parity bits):

$$
n = 2^m - 1, \qquad k = 2^m - m - 1, \qquad n - k = m, \qquad R = \frac{2^m - m - 1}{2^m - 1}.
$$

- $m = 2$ gives the $(3, 1)$ code, which is just a three-fold repetition code.
- $m = 3$ gives the classic $(7, 4)$ code.
- The rate approaches 1 as $m$ grows, while $d_{\min}$ stays at 3.

Properties:

- The columns of $\mathbf{H}$ are all distinct and non-zero. With $m$ rows there are exactly $2^m - 1$ such
  columns, which is why $n = 2^m - 1$.
- Hamming codes are **perfect**: they correct every pattern of $t = 1$ error and no pattern of more. The
  $2^{n-k} - 1$ non-zero syndromes match the $n$ single-bit errors exactly, so nothing is wasted. Perfect codes
  give the highest rate for a given correction ability.

### Construction

1. Choose $m$, hence $n$ and $k$.
1. Write the binary representations of $1, 2, \dots, n$ as $m$-bit columns. That matrix is a valid $\mathbf{H}$.
1. Optionally reorder columns so the identity sits on the right, giving the systematic form
   $\mathbf{H} = [\mathbf{P}^T \mid \mathbf{I}_{n-k}]$. Any column order is still a Hamming code.

### Example: the (7, 4) code

$$
\mathbf{H} = \begin{bmatrix}
1 & 0 & 1 & 1 & 1 & 0 & 0 \\
1 & 1 & 1 & 0 & 0 & 1 & 0 \\
0 & 1 & 1 & 1 & 0 & 0 & 1
\end{bmatrix},
\qquad
\mathbf{G} = \begin{bmatrix}
1 & 0 & 0 & 0 & 1 & 1 & 0 \\
0 & 1 & 0 & 0 & 0 & 1 & 1 \\
0 & 0 & 1 & 0 & 1 & 1 & 1 \\
0 & 0 & 0 & 1 & 1 & 0 & 1
\end{bmatrix}.
$$

For a general message the codeword is

$$
\mathbf{c} = [\, m_1,\; m_2,\; m_3,\; m_4,\; m_1 + m_3 + m_4,\; m_1 + m_2 + m_3,\; m_2 + m_3 + m_4 \,],
$$

so the encoder is three XOR gates. Encoding $\mathbf{m} = 1001$ gives $\mathbf{c} = 1001011$.

The syndrome of a single error in position $i$ is column $i$ of $\mathbf{H}$, so every single error has a unique
syndrome:

| Error position | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Syndrome | 110 | 011 | 111 | 101 | 100 | 010 | 001 |

**Decode.** Send 1001011, receive $\mathbf{r} = 1101011$. Then $\mathbf{s} = \mathbf{r}\mathbf{H}^T = 011$, which
points to bit 2. Flipping it recovers 1001011 and the message 1001. The syndrome calculator is also just three XOR
gates fed by the received bits.

## Cyclic codes

A linear code is **cyclic** if every cyclic shift of a codeword is also a codeword:
$[c_1\, c_2\, \dots\, c_n] \to [c_n\, c_1\, \dots\, c_{n-1}]$. The structure allows cheap shift-register encoders and
decoders, and many practical codes are cyclic or close relatives.

### Binary polynomials

A bit string maps to a polynomial with 0/1 coefficients, highest power first, e.g. $1001 \leftrightarrow p^3 + 1$.
Addition XORs matching coefficients; multiplication and long division work as usual with that addition (so
subtraction is the same as addition).

### Generator polynomial

An $(n, k)$ cyclic code is defined by a degree-$(n-k)$ generator polynomial

$$
g(p) = p^{n-k} + g_2 p^{n-k-1} + \dots + g_{n-k} p + 1,
$$

which must divide $p^n + 1$ with no remainder, i.e. $p^n + 1 = g(p)h(p)$ for some degree-$k$ $h(p)$. With message
polynomial $M(p)$ of degree $k-1$, the (non-systematic) codeword polynomial is

$$
c(p) = M(p)\, g(p).
$$

**Example.** For $n = 7$, $g(p) = p^3 + p^2 + 1$ is valid because
$(p^3 + p^2 + 1)(p^4 + p^3 + p^2 + 1) = p^7 + 1$. Message 1001 gives
$c(p) = (p^3 + 1)(p^3 + p^2 + 1) = p^6 + p^5 + p^2 + 1$, i.e. 1100101.

### Systematic encoding

1. Multiply the message by $p^{n-k}$ (shift it left by $n-k$ places).
1. Divide $p^{n-k}M(p)$ by $g(p)$ and keep the remainder $b(p)$.
1. The codeword is $c(p) = p^{n-k}M(p) + b(p)$: message bits followed by the remainder as parity.

**Example.** $M(p) = p^3 + 1$ (1001), $g(p) = p^3 + p^2 + 1$. Then $p^3 M(p) = p^6 + p^3$, and dividing gives
quotient $p^3 + p^2 + p + 1$ with remainder $b(p) = p + 1$. So $c(p) = p^6 + p^3 + p + 1$, i.e. 1001011. This
matches the $(7, 4)$ Hamming codeword above.

### From generator polynomial to generator matrix

Non-systematic $\mathbf{G}$: row 1 is the coefficients of $g(p)$ followed by $k-1$ zeros; each following row is the
previous one shifted right by one place. For $g(p) = p^3 + p^2 + 1$:

$$
\mathbf{G} = \begin{bmatrix}
1 & 1 & 0 & 1 & 0 & 0 & 0 \\
0 & 1 & 1 & 0 & 1 & 0 & 0 \\
0 & 0 & 1 & 1 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 & 1 & 0 & 1
\end{bmatrix}.
$$

Systematic $\mathbf{G} = [\mathbf{I}_k \mid \mathbf{P}]$: row $i$ of $\mathbf{P}$ is the remainder of
$p^{n-i}$ divided by $g(p)$, written as $n-k$ bits. For the same $g(p)$ the remainders of $p^6, p^5, p^4, p^3$ are
$p^2 + p$, $p + 1$, $p^2 + p + 1$ and $p^2 + 1$, giving exactly the $(7, 4)$ Hamming $\mathbf{G}$ above.

Once $\mathbf{G}$ is in hand, everything from linear block codes applies: encoding tables, $d_{\min}$, hardware
encoders and, in systematic form, $\mathbf{H}$ and syndrome decoding.

### Important cyclic codes

- **CRC (cyclic redundancy check)** codes are used for error detection, typically with ARQ. An $(n, k)$ CRC detects
  all patterns of $d_{\min} - 1$ or fewer errors and all bursts of length $n - k$ or less. CRC polynomials are often
  written lowest power first.
- **BCH codes** are a powerful, flexible family. Primitive binary BCH codes have $n = 2^m - 1$,
  $k \ge n - mt$ and $d_{\min} \ge 2t + 1$, correcting up to $t$ errors. Hamming codes are the $t = 1$ case.
- **Reed–Solomon codes** are non-binary BCH codes that work on multi-bit symbols; used in CDs and memory.

## Burst errors and interleaving

Most block codes assume errors are independent. In practice errors often cluster into **bursts**: a deep fade
wipes out a run of consecutive bits, or a scratch on a disc damages a contiguous region. A burst can put several
errors into one codeword, beyond its correction ability.

An **interleaver** reorders coded bits before transmission so that a burst on the channel is spread across many
codewords after **de-interleaving** at the receiver. Each codeword then sees only a few errors, which an ordinary
code can fix. Common types are block, block-permutation, triangular and random interleavers.

### Example: block interleaver with the (7, 4) Hamming code

Write three codewords as the rows of a $3 \times 7$ array and transmit column by column. A burst then flips three
consecutive transmitted bits.

```text
                       without interleaver   with interleaver
codewords              1001011               1001011
                       0011010               0011010
                       1100101               1100101
transmitted            1001011               1010010
                       0011010               1011000
                       1100101               1110101
burst error            0000000               0000000
                       0011100               0011100
                       0000000               0000000
after de-interleaving  1001011               1000011
                       0000110               0010010
                       1100101               1101101
decoded                1001011  ok           1001011  ok
                       1000110  wrong        0011010  ok
                       1100101  ok           1100101  ok
```

Without interleaving, the middle codeword has three errors; its syndrome 110 points to bit 1, so the decoder adds a
fourth error. With interleaving, the three flipped bits land in bit 4 of each codeword, each has syndrome 101, and
all three are corrected.
