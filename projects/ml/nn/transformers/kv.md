# KV Cache

Prefill is the lag experienced in time to first token. This lag is caused by the model needing to run your input through every transformer layer.

When you're seeking to serve many concurrent users with a single deployment, prefill is a significant issue. KV cache, in conjunction with paged attention, is a method out of the open-source inference engine, vLLM, that seeks to resolve this issue.

For every token, the [attention block](./attention.md) is computing the key, query and value matrices.

The KV cache simply stores $W_{K}$ and $W_{V}$ from previous steps so they don't recompute unnecessarily. Each token only needs to compute it's own key, query, and value. Thus, KV cache is a memory for compute trade-off.

So how do we allocate this memory?

A naive inference infrastructure will reserve a contiguous block of GPU vRAM based on the maximum number of output tokens a user might request.

Paged attention is analagous to operating system memory paging. Instead of requiring a contiguous block of memory, paging breaks KV cache into small fixed pages sizes. Just as the kernel does for an operating system, a lightweight block model maps logical page addresses to physical page addresses. 

## References

[1] Kerrison, L. (2026) *How KV Cache Speeds Up LLMs for Faster AI Models on GPUs*. YouTube. [Online]. Available at: https://www.youtube.com/watch?v=o0gkdZBtwEg

[2] Kwon, W., *et al.* (2023) *Efficient Memory Management for Large Language Model Serving with PagedAttention*. [Online]. Available at: https://arxiv.org/abs/2309.06180
