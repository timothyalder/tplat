# Attention

Attention is a mechanism used in neural networks to determine how each component within a sequence informs, or *"attends to"*, to the other components in that sequence.

Consider the following sequence of text:

> *"The quick brown fox jumps over the lazy dog"*

In a large language model (LLM), a tokeniser is used to embed this sequence into a series of high dimensional vectors. Using attention, we can enrich each token with semantic meaning that is only present when considering each token in context to the broader sequence. 

```mermaid
---
config:
  flowchart:
    nodeSpacing: 15
---
flowchart TB
    lt["Tokens"]:::label --> le["Embeddings"]:::label --> lr["After attention"]:::label
    t1["The"] --> e1["E<sub>1</sub>"]
    t2["quick"] --> e2["E<sub>2</sub>"]
    t3["brown"] --> e3["E<sub>3</sub>"]
    t4["fox"] --> e4["E<sub>4</sub>"]
    tg["…"]:::gap ~~~ eg["…"]:::gap
    t8["lazy"] --> e8["E<sub>8</sub>"]
    t9["dog"] --> e9["E<sub>9</sub>"]
    e2 -. "quick" .-> r4
    e3 -. "brown" .-> r4
    e4 --> r4["E′<sub>4</sub> = E<sub>4</sub> + ΔE<sub>4</sub><br/><i>a quick, brown fox</i>"]:::enriched
    classDef label fill:none,stroke:none,font-weight:bold
    classDef gap fill:none,stroke:none
    classDef enriched fill:#2b6cb0,color:#fff,stroke:#2b6cb0
```

A good example of this homonyms, words that share the same spelling but have different meanings. e.g., the word *"forge"* can have very different meanings depending on the context it is used within.

```mermaid
flowchart LR
    s1["<b>forge</b> a sword"] --> e1["E<sub>forge</sub>"]:::same
    s2["<b>forge</b> a document"] --> e2["E<sub>forge</sub>"]:::same
    s3["<b>forge</b> an alliance"] --> e3["E<sub>forge</sub>"]:::same
    e1 -- "attends to<br/>sword" --> o1["E′<sub>forge</sub><br/><i>shape heated metal</i>"]:::metal
    e2 -- "attends to<br/>document" --> o2["E′<sub>forge</sub><br/><i>counterfeit</i>"]:::fake
    e3 -- "attends to<br/>alliance" --> o3["E′<sub>forge</sub><br/><i>establish</i>"]:::form
    classDef same fill:#e2e8f0,stroke:#718096
    classDef metal fill:#fed7d7,stroke:#c53030
    classDef fake fill:#fefcbf,stroke:#b7791f
    classDef form fill:#c6f6d5,stroke:#276749
```

Attention is a powerful mechanism; it can be used to transfer information across **large** sequences (i.e., the full context window) and can be extended beyond single words.

Attention was introduced in the seminal research paper "Attention Is All You Need" [1].

## Attention Pattern

Consider a **single-head** of attention that seeks to enrich the embedding for "fox" with the context "quick" and "brown".

First, each embedding within the input sequence is multipled by a matrix $W_{Q}$ to produce a **query vector**. The query vector has a much smaller dimensionality than the embedding vector (e.g., 128). For our particular example, we may consider that this matrix, $W_{Q}$, is seeking to capture that the noun *"fox"* is preceded by the adjectives *"quick"* and *"brown"*. Importantly, for another embedding sequence this matrix may be simultaneously encoding something completely different.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 15
---
flowchart TB
    le["Embeddings<br/>(12,288-d)"]:::label -- "W<sub>Q</sub>" --> lq["Queries<br/>(128-d)"]:::label
    e1["E<sub>1</sub><br/>The"] -- "W<sub>Q</sub>" --> v1(["Q<sub>1</sub>"])
    e2["E<sub>2</sub><br/>quick"] -- "W<sub>Q</sub>" --> v2(["Q<sub>2</sub>"])
    e3["E<sub>3</sub><br/>brown"] -- "W<sub>Q</sub>" --> v3(["Q<sub>3</sub>"])
    e4["E<sub>4</sub><br/>fox"] -- "W<sub>Q</sub>" --> v4(["Q<sub>4</sub>"])
    eg["…"]:::gap ~~~ vg["…"]:::gap
    e8["E<sub>8</sub><br/>lazy"] -- "W<sub>Q</sub>" --> v8(["Q<sub>8</sub>"])
    e9["E<sub>9</sub><br/>dog"] -- "W<sub>Q</sub>" --> v9(["Q<sub>9</sub>"])
    classDef label fill:none,stroke:none,font-weight:bold
    classDef gap fill:none,stroke:none
```

Next, consider a second matrix $W_{K}$ that each embedding is also multipled by to produce a **key vector**. The key matrix maps input embeddings to the same smaller dimensionality space, and can be imagined as producing answers to the question asked by the query matrix. So in this particular example, **key vector** would state, *"I [am]/[am not] an adjective preceding a noun"*.

```mermaid
---
config:
  flowchart:
    nodeSpacing: 15
---
flowchart TB
    le["Embeddings<br/>(12,288-d)"]:::label -- "W<sub>K</sub>" --> lq["Keys<br/>(128-d)"]:::label
    e1["E<sub>1</sub><br/>The"] -- "W<sub>K</sub>" --> v1(["K<sub>1</sub>"])
    e2["E<sub>2</sub><br/>quick"] -- "W<sub>K</sub>" --> v2(["K<sub>2</sub>"])
    e3["E<sub>3</sub><br/>brown"] -- "W<sub>K</sub>" --> v3(["K<sub>3</sub>"])
    e4["E<sub>4</sub><br/>fox"] -- "W<sub>K</sub>" --> v4(["K<sub>4</sub>"])
    eg["…"]:::gap ~~~ vg["…"]:::gap
    e8["E<sub>8</sub><br/>lazy"] -- "W<sub>K</sub>" --> v8(["K<sub>8</sub>"])
    e9["E<sub>9</sub><br/>dog"] -- "W<sub>K</sub>" --> v9(["K<sub>9</sub>"])
    classDef label fill:none,stroke:none,font-weight:bold
    classDef gap fill:none,stroke:none
```

Combining **query vectors** and **key vectors** using a dot product produces a set of scalar values. We can imagine that the key vector for *"quick"* and *"brown"* would be closely aligned to the query vector" for *"fox"*. meaning their dot product would be a large value.

```mermaid
block-beta
    columns 8
    corner["K ↓ Q →"]
    q0["The"]
    q1["quick"]
    q2["brown"]
    q3["fox"]
    q4["…"]
    q5["lazy"]
    q6["dog"]
    k0["The"] c0_0["•"] c0_1["•"] c0_2["•"] c0_3["●"] c0_4["…"] c0_5["•"] c0_6["•"]
    k1["quick"] c1_0["•"] c1_1["•"] c1_2["•"] c1_3["⬤"] c1_4["…"] c1_5["•"] c1_6["•"]
    k2["brown"] c2_0["•"] c2_1["•"] c2_2["•"] c2_3["⬤"] c2_4["…"] c2_5["•"] c2_6["•"]
    k3["fox"] c3_0["•"] c3_1["•"] c3_2["•"] c3_3["•"] c3_4["…"] c3_5["•"] c3_6["•"]
    k4["…"] c4_0["…"] c4_1["…"] c4_2["…"] c4_3["…"] c4_4["…"] c4_5["…"] c4_6["…"]
    k5["lazy"] c5_0["•"] c5_1["•"] c5_2["•"] c5_3["•"] c5_4["…"] c5_5["•"] c5_6["⬤"]
    k6["dog"] c6_0["•"] c6_1["•"] c6_2["•"] c6_3["•"] c6_4["…"] c6_5["•"] c6_6["•"]
    classDef hi fill:#2b6cb0,color:#fff,stroke:#2b6cb0
    classDef mid fill:#90cdf4,color:#1a365d,stroke:#90cdf4
    classDef lo fill:#ebf8ff,color:#4a5568,stroke:#ebf8ff
    classDef gap fill:none,stroke:none,color:#718096
    classDef head fill:none,stroke:none,font-weight:bold
    class c0_0,c0_1,c0_2,c0_5,c0_6,c1_0,c1_1,c1_2,c1_5,c1_6,c2_0,c2_1,c2_2,c2_5,c2_6,c3_0,c3_1,c3_2,c3_3,c3_5,c3_6,c5_0,c5_1,c5_2,c5_3,c5_5,c6_0,c6_1,c6_2,c6_3,c6_5,c6_6 lo
    class c0_3 mid
    class c0_4,c1_4,c2_4,c3_4,c4_0,c4_1,c4_2,c4_3,c4_4,c4_5,c4_6,c5_4,c6_4 gap
    class c1_3,c2_3,c5_6 hi
    class corner,q0,k0,q1,k1,q2,k2,q3,k3,q4,k4,q5,k5,q6,k6 head
```

Next, we apply a softmax to each column of this matrix in order to collapse the distribution of values to a normalised range. We call the resulting grid the attention pattern.

We have now achieved a numerical representation where the weights within the matrix indicate how relevant the word on the left (the key) is to the query on top. 

In a more compact notation, this can be written as:

$$
\operatorname{Attention}(Q,K,V) = \operatorname{softmax}\left(\frac{K^{T}Q}{\sqrt{d_{k}}}\right)V
$$

where $Q$ and $K$ represent the full arrays of query and key vectors, $K^{T}Q$ is a compact way of representing the grid of dot products, and $\sqrt{d_{k}}$ is the square root of the dimension of the key-query space, applied for numerical stability.

## Normalised Attention Pattern 

You might have noticed that this mechanism is bidirectional: it encodes both how prior tokens attend to future tokens, and how future tokens attend to prior tokens. During training, the model is simultaneously predicting the next token for every possible sequence of tokens in the passage.

> Don't get this: This means we don't want words occuring later to influence words appearing earlier.

To avoid this, these values (which form the lower diagonal of the attention pattern) are forced to zero by setting them to $-\infty$ prior to applying the $\operatorname{softmax}$. This process is called **masking**.

```mermaid
block-beta
    columns 8
    corner["K ↓ Q →"]
    q0["The"]
    q1["quick"]
    q2["brown"]
    q3["fox"]
    q4["…"]
    q5["lazy"]
    q6["dog"]
    k0["The"] c0_0["•"] c0_1["•"] c0_2["•"] c0_3["●"] c0_4["…"] c0_5["•"] c0_6["•"]
    k1["quick"] c1_0["−∞"] c1_1["•"] c1_2["•"] c1_3["⬤"] c1_4["…"] c1_5["•"] c1_6["•"]
    k2["brown"] c2_0["−∞"] c2_1["−∞"] c2_2["•"] c2_3["⬤"] c2_4["…"] c2_5["•"] c2_6["•"]
    k3["fox"] c3_0["−∞"] c3_1["−∞"] c3_2["−∞"] c3_3["•"] c3_4["…"] c3_5["•"] c3_6["•"]
    k4["…"] c4_0["…"] c4_1["…"] c4_2["…"] c4_3["…"] c4_4["…"] c4_5["…"] c4_6["…"]
    k5["lazy"] c5_0["−∞"] c5_1["−∞"] c5_2["−∞"] c5_3["−∞"] c5_4["…"] c5_5["•"] c5_6["⬤"]
    k6["dog"] c6_0["−∞"] c6_1["−∞"] c6_2["−∞"] c6_3["−∞"] c6_4["…"] c6_5["−∞"] c6_6["•"]
    classDef hi fill:#2b6cb0,color:#fff,stroke:#2b6cb0
    classDef mid fill:#90cdf4,color:#1a365d,stroke:#90cdf4
    classDef lo fill:#ebf8ff,color:#4a5568,stroke:#ebf8ff
    classDef gap fill:none,stroke:none,color:#718096
    classDef masked fill:#e2e8f0,color:#718096,stroke:#e2e8f0
    classDef head fill:none,stroke:none,font-weight:bold
    class c0_0,c0_1,c0_2,c0_5,c0_6,c1_1,c1_2,c1_5,c1_6,c2_2,c2_5,c2_6,c3_3,c3_5,c3_6,c5_5,c6_6 lo
    class c0_3 mid
    class c0_4,c1_4,c2_4,c3_4,c4_0,c4_1,c4_2,c4_3,c4_4,c4_5,c4_6,c5_4,c6_4 gap
    class c1_0,c2_0,c2_1,c3_0,c3_1,c3_2,c5_0,c5_1,c5_2,c5_3,c6_0,c6_1,c6_2,c6_3,c6_5 masked
    class c1_3,c2_3,c5_6 hi
    class corner,q0,k0,q1,k1,q2,k2,q3,k3,q4,k4,q5,k5,q6,k6 head
```

### Impact on Context

Notice that the size of the attention pattern is equal to the square of the context size. This is one of the factors that makes scaling context size non-trivial.

## The Value Matrix

We now have a pattern that numerically encodes the relevance of *"quick"* and *"brown"* to *"fox"*; but we still need a way to enrich the embedding of *"fox"* with this prior context. This is the role of the **value matrix**.

The product of the value matrix and a token embedding is the **value vector**. This vector exists in the same high-dimensional space as the token embedding. The value vector is scaled by the corresponding attention pattern component to produce the **adjustment** which should be added to the token embedding to enrich it with the contextual information of the relevant tokens from the sequence.

So in our earlier example, the *"quick"* and *"brown"* value vectors for *"fox"* would be scaled up in the column for the token embedding of *"fox"*, while the other value vectors would be effectively zeroed.

We then take the sum of all the scaled value vectors within this column to produce a final vector, $\Delta\vec{E}$, which is what is added to the token embedding to produce the attended to, enriched embedding.

This process would be done for every column, producing an enrichment for every token within the original sequence. Altogether, this forms a single head of attention.

> You may have noticed that, in this example, the size of the value matrix would be equal to the square of the embedding dimensionality. In reality, the value map is constrained to be a *low-rank transformation*. 

## Multi-head Attention

Above, a single head of attention is described. A full attention block, called **multi-head attention**, consists of many of these blocks running in parallel, each with it's own distinct key, query, and value map.

For each block, a $\Delta\vec{E}$ update to the original token embedding is proposed. The final update applied to the token is the sume of these individual proposed updates.

## Beyond LLMs

The attention mechanism is not just restricted to LLMs - attention may be used in any application where seeking to enrich a x(set, split, standalone) of vectors with contextual meaning derived from the x(original ordered sequence).

# References

[1] Sanderson, G. (2024) *Attention in transformers, step-by-step*. 3Blue1Brown. [Online]. Available at: https://www.3blue1brown.com/lessons/attention/

[2] Vaswani, A., *et al.* (2017) *Attention Is All You Need*. Google. [Online]. Available at: https://arxiv.org/abs/1706.03762