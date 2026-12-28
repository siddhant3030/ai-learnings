# Attention Is All You Need

*Vaswani et al., Google, NeurIPS 2017. [arXiv 1706.03762](https://arxiv.org/abs/1706.03762), read in v7. Summary written December 2026.*

**In one line:** you can drop recurrence and build a sequence model out of attention alone. It trains faster, because every word is processed at the same time, and it translates better.

**What you will learn:** the Transformer architecture

## The topic from scratch

Before 2017, language models mostly read text one word at a time (RNNs). That caused two problems:

- **Slow training.** Word 50 has to wait for word 49, so the work can't be spread across a GPU.
- **Weak long-range links.** Information from word 1 passes through every step in between to reach word 50.

**Attention** fixes both. Every word looks directly at every other word and decides how much each one matters to it. Each word produces three vectors:

| Vector | Role | Library analogy |
|---|---|---|
| Query (Q) | What am I looking for? | Your question |
| Key (K) | What do I offer? | The label on a book |
| Value (V) | What do I pass on if chosen? | The book's contents |

```
Attention(Q, K, V) = softmax(Q·Kᵀ / √d_k) · V
```

In words: score each query against every key, turn the scores into weights that add up to 1, then take the weighted mix of the values. Dividing by `√d_k` stops the scores growing so large that softmax puts nearly all its weight on one word and learning stalls.

**Example (illustrative, not from the paper).** In "The cat slept because it was tired", the query for "it" might give "cat" a weight of 0.8 and share the other 0.2 among the rest. The new vector for "it" is then mostly made of "cat".

## How the paper builds the model

1. **Multi-head attention.** Eight attention operations run side by side, so different heads can track different relationships.
2. **Feed-forward layer.** A small network is applied to each word separately after attention.
3. **Residual connections and layer normalisation** around each part keep deep stacks trainable.
4. **Positional encoding.** Attention has no sense of order, so position is added to each word's vector.
5. **Encoder and decoder,** six layers each. The encoder reads the source sentence. The decoder writes the translation, and a **mask** stops it seeing words it has not written yet.

| Layer type | Work per layer | Steps that must run in sequence | Longest path between two words |
|---|---|---|---|
| Self-attention | O(n²·d) | O(1) | O(1) |
| Recurrent | O(n·d²) | O(n) | O(n) |

This is the core trade: much more parallel, but the cost grows with the **square** of the text length `n`.

## Key results

| Result | Number |
|---|---|
| English→German (WMT 2014) | 28.4 BLEU, more than 2 above the previous best, ensembles included |
| English→French | 41.8 BLEU, best single model at the time |
| Training time, big model | 3.5 days on 8 P100 GPUs |
| One head instead of eight | 0.9 BLEU worse |

## Limits and cautions

- **Quadratic cost** in text length. This is why long context is expensive, and why papers 06, 07 and 08 in this folder exist.
- It was tested on translation and on English parsing, not on chat or reasoning.
- The paper disagrees with itself on English→French: the abstract and results table say 41.8, the text of section 6.1 says 41.0.
- *My note, not from the paper:* most current LLMs keep only the decoder half and use different normalisation and position methods. Learn the idea here, not the exact recipe.

## Why it matters in practice

Token pricing, context limits and "lost in a long prompt" problems all trace back to this design. See [long-context systems](../research/long-context-systems.md) and [context engineering](../research/context-engineering.md).
