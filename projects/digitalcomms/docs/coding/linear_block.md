# Linear Block Codes

An $(n, k)$ linear block code maps each $k$-bit message $\mathbf{m}$ to an $n$-bit codeword $\mathbf{c}$, with no
memory between blocks. There are $2^k$ codewords, and the modulo-2 sum of any two is another codeword (so the
all-zero word is always one). Linearity means the whole code is captured by a single matrix. See the
[channel coding overview](./index.md) for terminology.

## Generator matrix

Encoding is a vector–matrix product over the binary field:

$$
\mathbf{c} = \mathbf{m}\mathbf{G},
$$

where $\mathbf{m}$ is $1 \times k$, $\mathbf{G}$ is $k \times n$ and $\mathbf{c}$ is $1 \times n$. The $k$ rows of
$\mathbf{G}$ must be linearly independent (rank $k$), otherwise two messages would share a codeword.

Row $i$ of $\mathbf{G}$ is the codeword for the message with a single 1 in position $i$. So given an encoding table,
read off $\mathbf{G}$ from the codewords of the unit messages $[1\,0\,\dots\,0]$, $[0\,1\,\dots\,0]$, and so on.

For a **systematic** code the message appears at the start of the codeword, and

$$
\mathbf{G} = \left[\, \mathbf{I}_k \;\middle|\; \mathbf{P} \,\right],
$$

with $\mathbf{P}$ a $k \times (n-k)$ parity matrix.

## Parity-check matrix

Every valid codeword is orthogonal to every row of the $(n-k) \times n$ parity-check matrix $\mathbf{H}$:

$$
\mathbf{c}\mathbf{H}^T = \mathbf{0}, \qquad \mathbf{G}\mathbf{H}^T = \mathbf{0}_{k \times (n-k)}.
$$

For a systematic code,

$$
\mathbf{H} = \left[\, \mathbf{P}^T \;\middle|\; \mathbf{I}_{n-k} \,\right].
$$

(Over the binary field $-\mathbf{P}^T = \mathbf{P}^T$.) Either $\mathbf{G}$ or $\mathbf{H}$ fully describes the
code.

### Example: a (5, 2) code

$$
\mathbf{G} = \begin{bmatrix} 1 & 0 & 1 & 0 & 0 \\ 0 & 1 & 1 & 1 & 1 \end{bmatrix}
\;\Rightarrow\;
\mathbf{P} = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 1 \end{bmatrix},
\quad
\mathbf{H} = \begin{bmatrix} 1 & 1 & 1 & 0 & 0 \\ 0 & 1 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 & 1 \end{bmatrix}.
$$

Writing $\mathbf{c} = [m_1,\; m_2,\; m_1 + m_2,\; m_2,\; m_2]$ gives the encoding table and the hardware: one XOR
gate plus wires.

| Message | Codeword | Weight |
| --- | --- | --- |
| 00 | 00000 | 0 |
| 01 | 01111 | 4 |
| 10 | 10100 | 2 |
| 11 | 11011 | 4 |

So $d_{\min} = w_{\min} = 2$: this code detects any single error but cannot guarantee to correct one.

A trivial case: the $(5, 1)$ repetition code has $\mathbf{G} = [1\,1\,1\,1\,1]$, so $\mathbf{P} = [1\,1\,1\,1]$ and
$\mathbf{H} = [\mathbf{1}_{4 \times 1} \mid \mathbf{I}_4]$.

## Syndrome decoding

The received word is $\mathbf{r} = \mathbf{c} + \mathbf{e}$, where the **error pattern** $\mathbf{e}$ has a 1
wherever a bit was flipped. The **syndrome** is

$$
\mathbf{s} = \mathbf{r}\mathbf{H}^T = (\mathbf{c} + \mathbf{e})\mathbf{H}^T = \mathbf{e}\mathbf{H}^T.
$$

Key properties:

- The syndrome depends only on the error pattern, not on which codeword was sent.
- Error patterns that differ by a codeword give the same syndrome, so the decoder cannot tell them apart.
- $\mathbf{s}$ has $n-k$ bits, so there are only $2^{n-k}$ distinguishable syndromes, and the code can correct at
  most $2^{n-k}$ error patterns (including "no error").

The decoder picks the most likely error pattern for each syndrome, which on a binary symmetric channel with
$p < 1/2$ is the lowest-weight one.

Procedure:

1. **Prepare:** build the standard array, take its first column as the correctable error patterns, and tabulate
   each one's syndrome.
1. **Decode:** compute $\mathbf{s} = \mathbf{r}\mathbf{H}^T$, look up the matching error pattern $\hat{\mathbf{e}}$,
   form $\hat{\mathbf{c}} = \mathbf{r} + \hat{\mathbf{e}}$ and read off the message.

### Standard array

1. Row 1 lists all $2^k$ codewords, starting with $\mathbf{0}$.
1. Pick a minimum-weight length-$n$ word not yet in the table as the next **coset leader**. Fill its row by adding
   it to each codeword in row 1.
1. Repeat until all $2^n$ words appear.

Each row is a **coset**. The array has $2^k$ columns and $2^{n-k}$ rows, and the coset leaders are the
correctable error patterns. Standard array for the $(5, 2)$ code with each coset's syndrome:

```text
leader | coset members              | syndrome
-------+----------------------------+---------
00000  | 01111  10100  11011        | 000
10000  | 11111  00100  01011        | 100
01000  | 00111  11100  10011        | 111
00010  | 01101  10110  11001        | 010
00001  | 01110  10101  11010        | 001
11000  | 10111  01100  00011        | 011
10010  | 11101  00110  01001        | 110
10001  | 11110  00101  01010        | 101
```

Some leaders were a choice between equal-weight candidates; 00100 has the same syndrome as 10000, so only one of
those two single-bit errors can be corrected. This code corrects some single and double errors but not all of
either.

**Worked decode.** Send $\mathbf{c} = 01111$, receive $\mathbf{r} = 01110$. The syndrome is the sum of the columns
of $\mathbf{H}$ where $\mathbf{r}$ has a 1: $111 + 100 + 010 = 001$. The table gives $\hat{\mathbf{e}} = 00001$, so
$\hat{\mathbf{c}} = 01111$ and the message is 01. Correct.

## Error detection and correction capability

With $d_{\min}$ the minimum Hamming distance (equal to the minimum non-zero codeword weight for a linear code):

$$
e = d_{\min} - 1, \qquad t = \left\lfloor \frac{d_{\min} - 1}{2} \right\rfloor.
$$

The code detects every error pattern of weight $e$ or less, and corrects every error pattern of weight $t$ or less.
The derivation is on the [overview page](./index.md#hamming-distance-and-error-capability).

## Bit error rate after decoding

Let $p$ be the raw bit error probability at the demodulator output. If the code corrects all patterns of weight
$t$ or less and nothing else, a decoding failure needs $j \ge t+1$ channel errors, which leave roughly $j$ of the
$n$ bits wrong:

$$
P_b \approx \frac{1}{n} \sum_{j=t+1}^{n} j \binom{n}{j} p^j (1-p)^{n-j}.
$$

For $t = 1$, using $j\binom{n}{j} = n\binom{n-1}{j-1}$ and the binomial theorem, this collapses to

$$
P_b \approx p - p(1-p)^{n-1}.
$$

### Fair comparison with uncoded transmission

Coding spreads the energy of $k$ information bits over $n$ channel bits, so each coded bit has energy $RE_b$. For
BPSK over AWGN (see [detection](../detection/index.md)):

$$
p = Q\left( \sqrt{\frac{2RE_b}{N_0}} \right) \text{ (coded)}, \qquad
p_u = Q\left( \sqrt{\frac{2E_b}{N_0}} \right) \text{ (uncoded)}.
$$

The coded system has a worse raw error rate $p > p_u$ but can correct errors. At low $E_b/N_0$ the energy penalty
wins and coding is worse; above the crossover the correction wins and the coded BER drops much faster. The
horizontal gap between the curves at a target BER is the coding gain (for example, reaching $10^{-6}$ at 9 dB
instead of 14 dB is a 5 dB gain).
