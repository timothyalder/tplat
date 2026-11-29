# Convolutional Codes

Block codes are memoryless: each $n$-bit codeword depends only on the current $k$ input bits. A convolutional code
has **memory**: each $n$-bit output also depends on the previous $L - 1$ input groups. Decoding is covered in
[Viterbi decoding](./viterbi.md).

## Parameters

| Symbol | Meaning |
| --- | --- |
| $k$ | Input bits shifted in per time step |
| $n$ | Output bits produced per time step |
| $L$ | Constraint length: how many time steps a single input bit influences the output |
| $R = k/n$ | Code rate |

The encoder is a shift register of $Lk$ stages feeding $n$ modulo-2 adders. Each step, $k$ new bits shift in,
everything else shifts along by $k$, and the $n$ adders are sampled to give the output. The register starts in the
all-zero state.

Each adder is described by a **generator** vector of length $Lk$ with a 1 for every register stage it taps. For
example, a $k = 2$, $n = 3$, $L = 2$ encoder might have $\mathbf{g}_1 = [1\,0\,1\,1]$, $\mathbf{g}_2 = [1\,1\,0\,1]$
and $\mathbf{g}_3 = [1\,0\,1\,0]$; these are the columns of a generator matrix.

From here on $k = 1$: bits enter one at a time and the code has rate $1/n$.

## Running example: L = 3, k = 1, n = 2

Generators $\mathbf{g}_1 = [1\,1\,1]$ and $\mathbf{g}_2 = [1\,0\,1]$. If $u$ is the new input bit and $s_1, s_2$
are the previous two inputs (most recent first),

$$
y_1 = u + s_1 + s_2, \qquad y_2 = u + s_2.
$$

The same encoder written as generator polynomials (in the delay $D$) is $g_1(D) = 1 + D + D^2$ and
$g_2(D) = 1 + D^2$, often quoted in octal as $(7, 5)$.

### Tabular encoding

Encoding input 10100 (the last two zeros flush the register back to all-zero):

| Step | Input $u$ | Register $[u\, s_1\, s_2]$ | Output $y_1 y_2$ |
| --- | --- | --- | --- |
| 1 | 1 | 100 | 11 |
| 2 | 0 | 010 | 10 |
| 3 | 1 | 101 | 00 |
| 4 | 0 | 010 | 10 |
| 5 | 0 | 001 | 11 |

Output: 11 10 00 10 11.

## Ways to describe the encoder

### Impulse response

The impulse response is the output when a single 1 passes through all the stages. Here it is 11 10 11. The output
for any input is the modulo-2 sum of time-shifted copies of the impulse response, one per input 1, which is a
convolution (hence the name). For input 101:

```text
input bit 1 at t=1:  11 10 11
input bit 1 at t=3:        11 10 11
sum:                 11 10 00 10 11
```

The output runs past the last input bit. The tail is needed for decoding, which is why $L - 1$ zeros are appended
to flush the register.

### State diagram

The encoder is a finite-state machine. For $k = 1$ the **state** is the previous $L - 1$ input bits, giving
$2^{L-1}$ states. Each state has one outgoing branch per input value, labelled input / output.

| State $s_1 s_2$ | Input 0: output, next state | Input 1: output, next state |
| --- | --- | --- |
| a = 00 | 00, a | 11, c |
| b = 01 | 11, a | 00, c |
| c = 10 | 10, b | 01, d |
| d = 11 | 01, b | 10, d |

```mermaid
flowchart LR
    a((a = 00)) -- 0/00 --> a
    a -- 1/11 --> c((c = 10))
    c -- 0/10 --> b((b = 01))
    c -- 1/01 --> d((d = 11))
    b -- 0/11 --> a
    b -- 1/00 --> c
    d -- 0/01 --> b
    d -- 1/10 --> d
```

The state diagram is compact but shows no time history, so it cannot be used to track a sequence.

### Tree diagram

A tree adds time: from the starting state, branch up for input 0 and down for input 1 at every step, labelling
each branch with its output. It shows the full history, but the number of branches doubles every step, so it is
impractical for long inputs.

### Trellis diagram

The trellis exploits the fact that the tree repeats once it has reached all $2^{L-1}$ states. States are drawn as a
column of nodes at each time step, with branches between consecutive columns:

- nodes are encoder states;
- a solid branch means input 0, a dashed branch means input 1;
- each branch is labelled with the $n$ output bits.

After the first $L - 1$ steps the trellis is a repeating section. For a sequence of $q$ input bits (including the
flush bits) draw $q$ time steps; tracing the path for 10100 from state a gives

```text
t:      0      1      2      3      4      5
state:  a  ->  c  ->  b  ->  c  ->  b  ->  a
input:     1      0      1      0      0
output:    11     10     00     10     11
```

The trellis shape depends only on $L$ and $k$. A different encoder with the same $L$ and $k$, such as $n = 3$ with
$\mathbf{g}_1 = [1\,0\,0]$, $\mathbf{g}_2 = [1\,0\,1]$, $\mathbf{g}_3 = [1\,1\,1]$, has the same states and
branches, only different output labels. That encoder maps 11000 to 111 110 010 011 000.

## Systematic convolutional codes

A convolutional code is systematic if the current input bit appears directly as one of the outputs. The $n = 3$
encoder above is systematic because $\mathbf{g}_1 = [1\,0\,0]$ just copies $u$. For a fixed rate and constraint
length, forcing a code to be systematic generally reduces its free distance and so its error-correction ability.

## Comparison with block codes

| | Block codes | Convolutional codes |
| --- | --- | --- |
| Linear | Yes | Yes |
| Rate | $R = k/n$ | $R = k/n$ |
| Parameters | $n$, $k$ | $n$, $k$, $L$ |
| Memory | None | Previous $L - 1$ inputs |
| Typical decoder | Syndrome lookup | Viterbi algorithm on the trellis |
