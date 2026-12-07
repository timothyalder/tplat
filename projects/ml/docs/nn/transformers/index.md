# Transformers

Broadly speaking, a transformer *transforms* one mode of input to another mode of output (e.g., voice-to-text, text-to-voice, text-to-image, etc.).

The most widely known variant of the transformer architecture is the Generative Pretrained Transformer (GPT). The GPT takes a sequence of text as input and predicts the next word (or more accurately, a probability distribution of next tokens). This process can be looped to produce a cohesive response.

The transformer architecture was introduced by Google in 2017 in the seminal paper Attention Is All You Need. The original usecase for the transformer proposed by Google was text translation.

## Tokens and Embeddings

To pass an input through a transformer, is must first be converted to a numerical representation. This process is referred to **tokenisation**. A tokeniser splits the input sequence into a series of tokens.

An **embedding matrix**, labelled $W_{E}$, is then used to convert each token to a high-dimensional vector. $W_{E}$ has a column for every token within the vocabulary of the transformer; i.e., it can be thought of as the dictionary.

> Reflect on how you might choose the char-to-token mapping for a text prediction model...

You can imagine that embeddings of semantically similar tokens (e.g., *"mom"* and *"mum"*) might be similar - that is to say, their dot product would be large. Comparatively, we would expect embeddings of relatively more different tokens (e.g., *"mum"* and *"dad"*) to be further apart.

We can extend this understanding by considering the **difference** between two embedding vectors. For example, we might expect the different between the embedding vectors for *"mum"* and *"dad"* would be similar to the difference between the embedding vectors for *"grandmother"* and *"grandfather"*.

The last vector in the context of the transformer, which has been **attended to** by the preceding tokens via [attention blocks](./attention.md), is mapped to a list of values for each token within the embedding matrix. This mapping is performed by the **unembedding matrix**. This output list is then passed through a softmax, producing a probability distribution that represents the probability a particular token within the vocabulary should be chosen to succeed the input sequence.

> You should intuite that the dimensionality of the unembedding matrix will be vocabulary size rows by embedding space columns.

## Temperature

We can add a constant value $T$ into this softmax function. For large values of $T$, the result is that the probability distribution is flattened. This makes the model somewhat more likely to select from a wider set of possible tokens. Comparatively, when we set $T$ to a small value (or even 0), the larger values will dominate the distribution.
