# Viterbi Decoding

The Viterbi algorithm is the maximum-likelihood decoder for [convolutional codes](./convolutional.md). Given a
received sequence $\mathbf{Z}$, it finds the path through the trellis whose output sequence $\mathbf{U}$ is closest
to $\mathbf{Z}$, without enumerating every possible path.

## Why it works

Every input sequence corresponds to one path through the trellis. On a channel where fewer errors are more likely
than more errors, the most likely transmitted sequence is the one at minimum distance from $\mathbf{Z}$. The key
observation is that if two paths enter the same state at the same time, their futures are identical from that point
on. Only the one with the smaller distance so far can be part of the best overall path, so the other can be dropped.
This keeps exactly one **survivor** per state per time step, so the work grows linearly with sequence length
instead of exponentially.

## Hard and soft decisions

- **Hard decision:** the demodulator outputs bits, and the branch metric is the Hamming distance between the
  received $n$ bits and the branch label. This is what the worked examples below use.
- **Soft decision:** the decoder is given the unquantised (or finely quantised) demodulator outputs, and the
  branch metric is a squared Euclidean distance or log-likelihood. Keeping the reliability information typically
  buys around 2 dB over hard decisions on AWGN, at the cost of more complex arithmetic. The algorithm is otherwise
  identical. See [detection](../detection/index.md) for where these demodulator outputs come from.

## Algorithm

For an $(n, k)$ code with constraint length $L$:

1. Split $\mathbf{Z}$ into $q$ branches $Z_1, \dots, Z_q$ of $n$ bits each.
1. Draw a trellis with $q$ time steps, $t = 0, 1, \dots, q$.
1. Start at the all-zero state at $t = 0$ with path metric 0.
1. Advance $t$ by one. For every branch from $t-1$ to $t$, compute the **branch metric** (distance between $Z_t$
   and the branch's output label) and add it to the path metric of the state it leaves.
1. At each state, keep only the incoming path with the smallest cumulative metric: the **survivor**. Its metric
   becomes the state's metric. Break ties arbitrarily.
1. Repeat until $t = q$. The survivor with the smallest final metric (with flush bits, the one ending in the
   all-zero state) gives the decoded codeword; reading solid branches as 0 and dashed as 1 gives the message.

## Worked example

Encoder: $L = 3$, $k = 1$, $n = 2$, $\mathbf{g}_1 = [1\,1\,1]$, $\mathbf{g}_2 = [1\,0\,1]$, with states
a = 00, b = 01, c = 10, d = 11 and transitions:

| From | Input 0: output, to | Input 1: output, to |
| --- | --- | --- |
| a | 00, a | 11, c |
| b | 11, a | 00, c |
| c | 10, b | 01, d |
| d | 01, b | 10, d |

Received $\mathbf{Z}$ = 01 10 01 10 11. The table shows the surviving path metric at each state and the input
sequence of its survivor. Where two paths meet, the losing metric is in brackets.

| $t$ | $Z_t$ | a (00) | b (01) | c (10) | d (11) |
| --- | --- | --- | --- | --- | --- |
| 0 | | 0 | | | |
| 1 | 01 | 1: 0 | | 1: 1 | |
| 2 | 10 | 2: 00 | 1: 10 | 2: 01 | 3: 11 |
| 3 | 01 | 2: 100 (3) | 3: 110 (4) | 2: 101 (3) | 2: 011 (5) |
| 4 | 10 | 3: 1000 (4) | 2: 1010 (4) | 3: 1001 (4) | 2: 0111 (4) |
| 5 | 11 | **2: 10100** (5) | 3: 01110 (4) | 3: 10001 (4) | 3: 01111 (4) |

Sample step, state a at $t = 3$: from a (metric 2) via branch 00, distance to 01 is 1, total 3; from b (metric 1)
via branch 11, distance to 01 is 1, total 2. The path from b survives with metric 2.

The best final metric is 2, at state a, with input **10100**. Re-encoding gives 11 10 00 10 11, which differs from
$\mathbf{Z}$ in two positions: the decoder has corrected two channel errors. Receiving the error-free sequence
11 10 00 10 11 decodes to the same message with final metric 0.

## Error-correction capability

A convolutional code processes one long stream rather than independent blocks, so its strength is measured by the
**minimum free distance** $d_f$: the smallest Hamming weight of any path that leaves the all-zero state and later
returns to it (the all-zero path itself excluded). It plays the role of $d_{\min}$ for block codes.

$$
t = \left\lfloor \frac{d_f - 1}{2} \right\rfloor
$$

The code corrects any group of up to $t$ errors, provided the groups are far enough apart in the sequence.

To find $d_f$, relabel every trellis branch with the Hamming weight of its output, then find the lowest-weight
detour from a back to a. For the example code the shortest detour is a → c → b → a with weights $2 + 1 + 2 = 5$, so
$d_f = 5$ and $t = 2$, consistent with the two corrected errors above.

## Practical points

- **State count.** A rate-$1/n$ code has $2^{L-1}$ states, so the decoder stores $2^{L-1}$ survivors. Memory and
  computation grow exponentially in $L$, which limits practical constraint lengths.
- **Traceback length.** Ideally the decoder keeps the whole trellis, but that means unbounded delay and memory.
  In practice it keeps a fixed window of past steps (the traceback length, commonly about $5L$) and commits to the
  oldest bit in the window. Survivors almost always agree that far back.
- **Systematic codes** have lower $d_f$ than the best non-systematic codes of the same rate and $L$.

## MATLAB

```matlab
trellis = poly2trellis(3, [7 5]);          % L = 3, generators 111 and 101 in octal
coded   = convenc([1 0 1 0 0], trellis);    % encode
decoded = vitdec(coded, trellis, tblen, 'trunc', 'hard');  % tblen = traceback length
```
