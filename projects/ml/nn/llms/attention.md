# Attention

Attention is a mechanism used in neural networks to determine how each component within a sequence informs, or *"attends to"*, to the other components in that sequence.

Consider the following sequence of text:

> *"The quick brown fox jumps over the lazy dog"*

In a large language model (LLM), a tokeniser is used to embed this sequence into a series of high dimensional vectors. Using attention, we can enrich each token with semantic meaning that is only present when considering each token in context to the broader sequence. 

```mermaid
show how embedding for fox is enrich by attention to contain the context quick and brown
```

A good example of this homonyms, words that share the same spelling but have different meanings. e.g., the word *"x"* can have very different meanings depending on the context it is used within.

```mermaid
show three uses of the homonym "x", how their tokenised embedding is all the same, and how it differs post attention
```

Attention is a powerful mechanism; it can be used to transfer information across **large** sequences (i.e., the full context window) and can be extended beyond single words.

Attention was introduced in the seminal research paper "Attention Is All You Need" [1].

## Attention Pattern

Consider a **single-head** of attention that seeks to enrich the embedding for "fox" with the context "quick" and "brown".

First, each embedding within the input sequence is multipled by a matrix $W_{Q}$ to produce a **query vector**. The query vector has a much smaller dimensionality than the embedding vector (e.g., 128). For our particular example, we may consider that this matrix, $W_{Q}$, is seeking to capture that the noun *"fox"* is preceded by the adjectives *"quick"* and *"brown"*. Importantly, for another embedding sequence this matrix may be simultaneously encoding something completely different.

```mermaid
$W_{Q} . embedding sequence representation
```

Next, consider a second matrix $W_{K}$ that each embedding is also multipled by to produce a **key vector**. The key matrix maps input embeddings to the same smaller dimensionality space, and can be imagined as producing answers to the question asked by the query matrix. So in this particular example, **key vector** would state, *"I [am]/[am not] an adjective preceding a noun"*.

```mermaid
$W_{K} . embedding sequence representation
```

Combining **query vectors** and **key vectors** using a dot product produces a set of scalar values. We can imagine that the key vector for *"quick"* and *"brown"* would be closely aligned to the query vector" for *"fox"*. meaning their dot product would be a large value.

```mermaid
matrix showing the grid of key query dot products with large dots for a
```

Next, we apply a softmax to each column of this matrix in order to collapse the distribution of values to a normalised range. We call the resulting grid the attention pattern.

We have now achieved a numerical representation where the weights within the matrix indicate how relevant the word on the left (the key) is to the query on top. 

In a more compact notation, this can be written as:

$Attention(Q,K,V)=softmax(\div{K^{T}Q}{\sqrt(d_{k})}V$

where $Q$ and $K$ represent the full arrays of query and key vectors, $K^{T}Q$ is a compact way of representing the grid of dot products, and $\sqrt{d_{k}}$ is the square root of the dimension of the key-query space, applied for numerical stability.

## Normalised Attention Pattern 

You might have noticed that this mechanism is bidirectional: it encodes both how prior tokens attend to future tokens, and how future tokens attend to prior tokens. During training, the model is simultaneously predicting the next token for every possible sequence of tokens in the passage.

> Don't get this: This means we don't want words occuring later to influence words appearing earlier.

To avoid this, these values (which form the lower diagonal of the attention pattern) are forced to zero by setting them to $-\inf$ prior to applying the $softmax$. This process is called **masking**.

```mermaid
masking array
```

### Impact on Context

Notice that the size of the attention pattern is equal to the square of the context size. This is one of the factors that makes scaling context size non-trivial.

## The Value Matrix

We now have a pattern that numerically encodes the relevance of *"quick"* and *"brown"* to *"fox"*; but we still need a way to enrich the embedding of *"fox"* with this prior context. This is the role of the **value matrix**.

The product of the value matrix and a token embedding is the **value vector**. This vector exists in the same high-dimensional space as the token embedding. The value vector is scaled by the corresponding attention pattern component to produce the **adjustment** which should be added to the token embedding to enrich it with the contextual information of the relevant tokens from the sequence.

So in our earlier example, the *"quick"* and *"brown"* value vectors for *"fox"* would be scaled up in the column for the token embedding of *"fox"*, while the other value vectors would be effectively zeroed.

We then take the sum of all the scaled value vectors within this column to produce a final vector, $\delta\vec{E}$, which is what is added to the token embedding to produce the attended to, enriched embedding.

This process would be done for every column, producing an enrichment for every token within the original sequence. Altogether, this forms a single head of attention.

> You may have noticed that, in this example, the size of the value matrix would be equal to the square of the embedding dimensionality. In reality, the value map is constrained to be a *low-rank transformation*. 

## Multi-head Attention

Above, a single head of attention is described. A full attention block, called **multi-head attention**, consists of many of these blocks running in parallel, each with it's own distinct key, query, and value map.

For each block, a $\delta\vec{E}$ update to the original token embedding is proposed. The final update applied to the token is the sume of these individual proposed updates.

## General Purpose Transformer

In a general purpose transformer (GPT) architecture, there are many of these multi-head attention blocks, interposed by multilayer perceptrons.

As we progress deeper into the network, the updates produced by the attention blocks produce more nuanced and higher-level abstractions.

## Beyond LLMs

The attention mechanism is not just restricted to LLMs - attention may be used in any application where seeking to enrich a x(set, split, standalone) of vectors with contextual meaning derived from the x(original ordered sequence).

# References

[1] Vaswani, A., *et al.* (2017) *Attention Is All You Need*. Google. [Online]. Available at: https://arxiv.org/abs/1706.03762