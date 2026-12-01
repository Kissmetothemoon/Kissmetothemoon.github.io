---
layout: page
title: ASD
description: AAAI 2027 · Bounded-regret verification for speculative decoding
importance: 1
category: work
---

<link rel="stylesheet" href="{{ '/assets/styles/research.css' | relative_url | bust_file_cache }}">

**ASD (Approximate Speculative Decoding)** was accepted at **AAAI 2027**. It is a bounded-regret acceptance policy for speculative decoding.

It relaxes strict greedy verification — which discards the entire draft suffix at the first mismatch — by admitting draft tokens whose regret (the gap between target logits and draft tokens) stays within a per-request bounded budget. At budget B = 0, ASD exactly recovers strict verification. The policy is implemented as a zero-intrusion adapter: downstream KV commit, finalization, and metrics paths observe an interface identical to the native greedy verifier.

- **Paper**: [arXiv:2608.03447](https://arxiv.org/abs/2608.03447)
- **Code**: [github.com/Kissmetothemoon/ASD](https://github.com/Kissmetothemoon/ASD) (Apache-2.0)
- **Transformers**: [HF custom generation method](https://huggingface.co/ynFeng/approximate-speculative-decoding) — use with `custom_generate="ynFeng/approximate-speculative-decoding", trust_remote_code=True` (transformers 5.19.x)
- **Benchmarks**: Qwen3-14B + DSpark on CUDA 12.8 — see the repository for detailed results
