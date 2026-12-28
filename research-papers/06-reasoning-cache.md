# Reasoning Cache (RC)

*"Reasoning Cache: Continual Improvement Over Long Horizons via Short-Horizon RL". CMU, 2026. [arXiv 2602.03773](https://arxiv.org/abs/2602.03773), read in v2. Summary written December 2026.*

**In one line:** think for a while, write a short summary, throw the long working away, and continue from the summary. A small model can then use far more thinking time than it was trained for.

**What you will learn:** test-time compute and reasoning

## The topic from scratch

**Test-time compute** means spending more effort while answering, instead of training a bigger model. There are two main ways:

- **Breadth:** try many answers and choose one, for example by majority vote.
- **Depth:** think for longer on one answer.

Depth hits a wall. A model trained on reasoning of up to, say, 16,000 tokens usually just stops around there, even if you allow more. Training on much longer reasoning is slow and expensive.

## How the paper does it

```
repeat T times:
    reason        (up to 16k tokens), starting from the last summary
    summarise     (up to 2k tokens)
    discard the reasoning, keep only the summary
```

Each round looks like a normal-length problem to the model, but the total thinking can be very long. It works because models are better at **using a summary** to improve an answer than at producing a good answer from nothing. In later rounds the model mostly checks earlier work, tries another route or refines it.

**Training (RCT-4B).** The model is trained with RL to continue well from summaries. It sees only a few rounds in training, but keeps improving over many more when used.

**Example (illustrative).** Round 1 tries algebra and gets 42. The summary says "algebra gives 42, case n = 0 not checked". Round 2 starts from that line, checks n = 0, finds a mistake and corrects it.

**Why it is cheaper.** Attention cost grows with the square of the length. Twelve rounds of 16k cost about 12× less attention work than one 192k chain.

## Key results

All rows are 4B models. Scores are accuracy (%).

| Setup | AIME 2025 | HMMT 2025 | IMO-AnswerBench | FrontierScience |
|---|---|---|---|---|
| Base model, normal answering | 46.0 | 39.8 | 40.9 | 23.3 |
| Base model + RC, no extra training | 59.4 | 56.7 | 46.3 | 29.5 |
| **RC-trained (RCT-4B)** | 74.9 | **66.3** | **58.0** | **34.1** |
| Qwen3-4B-Thinking (specialist) | **81.3** | 62.5 | 53.8 | 25.7 |

*RC rows use a 192k-token budget for AIME and HMMT, and 256k for the other two.*

- **RC helps with no training at all,** just as a way of running the model.
- On the test they ran, **depth beat breadth:** one 256k RC run did better than a majority vote over 16 separate 16k runs.
- On problems the base model never solved in 256 tries, RCT-4B got a right answer within 16 attempts nearly 35% of the time, against 20% for the base model with RC.

## Limits and cautions

- It does not win everywhere: the specialist model is still ahead on AIME 2025.
- The summary matters. Too short loses the thread, and too full drags old mistakes along.
- It needs a model that follows instructions well.
- Training used maths problems with checkable answers.
- Only the reasoning step is trained. Training the summary step as well made results worse.

## Why it matters in practice

- *My view:* this is the easiest idea in the folder to try, because it needs only a loop and two prompts. Coding agents that compact their history do something similar: see [context engineering](../research/context-engineering.md).
- The "cache" is a **text summary**. It is not the KV cache or prompt caching.
