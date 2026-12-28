# Research Papers, Summarised

Plain-English summaries of nine papers on how LLMs are built, trained after pre-training, made to reason, and given memory. Each one explains the topic from scratch, then covers the method, the key results and the limits.

| # | Paper | What you will learn | The idea in one line |
|---|---|---|---|
| 1 | [Attention Is All You Need](01-attention-is-all-you-need.md) | Transformer architecture | Let every word look at every other word at once |
| 2 | [DeepSeek-R1](02-deepseek-r1.md) | Reasoning through reinforcement learning | Reward right answers and reasoning emerges |
| 3 | [Direct Preference Optimization](03-direct-preference-optimization.md) | Preference-based post-training | Learn from "A is better than B" without a reward model |
| 4 | [Cooperative SFT and RL (BRIDGE)](04-cooperative-sft-and-rl.md) | Joint post-training strategies | Train imitation to help RL, at the same time |
| 5 | [RL via Self-Distillation (SDPO)](05-rl-via-self-distillation.md) | Learning from richer feedback | Learn from the error message, not just the score |
| 6 | [Reasoning Cache](06-reasoning-cache.md) | Test-time compute and reasoning | Think, summarise, discard, continue |
| 7 | [Panini](07-panini.md) | Continual learning and structured memory | Read once, store linked facts, look up cheaply |
| 8 | [MemGPT](08-memgpt.md) | Hierarchical memory management | Context is RAM, storage is disk |
| 9 | [LLM Post-Training survey](09-llm-post-training-survey.md) | Broader post-training research | The map of the whole field |

**Suggested reading order:** 1 → 9 (skim for the map) → 3 → 2 → 4 → 5 → 6 → 8 → 7.

## How they connect

```
Build the model        1 Transformer: powerful, but long text is expensive
                                │
Teach it               3 DPO     learn from preferences
(changes weights)      2 R1      learn from checkable answers
                       4 BRIDGE  combine examples with RL
                       5 SDPO    use written feedback, not just a score
                                │
Use it better          6 RC      think longer, in short rounds
(when answering)       8 MemGPT  remember across conversations
                       7 Panini  remember across documents
```

Paper 9 covers the middle section and part of the last one. RC appears once, but it also has a training stage.

## In one screen

- **The quality of the feedback decides what a model can learn.** Preferences, right/wrong checks and error messages each carry more or less information, and suit different tasks.
- **Any score can be gamed.** R1's team saw the reward go up while coding ability went down.
- **Long context is costly,** so papers 6, 7 and 8 all keep a small, useful piece of text in view and move the rest out.
- **Which to try first without training a model:** the RC loop (6), then a simple version of MemGPT's memory split (8).

## Terms that are easy to mix up

| Term | Meaning |
|---|---|
| **DPO and SDPO** | Unrelated methods. DPO uses pairs of answers. SDPO uses feedback on one answer. |
| **Distillation** | In R1, a small model copies a large one. In SDPO, a model learns from itself after seeing feedback. |
| **Continual learning** | In Panini, writing to outside memory. The model's weights never change. |
| **Cache** | In Reasoning Cache, a text summary. Not a KV cache or prompt cache. |

## Glossary

| Term | Meaning |
|---|---|
| **SFT** | Supervised fine-tuning: training on example answers |
| **RL** | Reinforcement learning: training by scoring attempts |
| **RLHF** | RL using a reward model learned from human preferences |
| **PPO** | A widely used RL method that needs an extra "critic" network |
| **GRPO** | RL that scores each attempt against others for the same question |
| **LoRA** | Training a small add-on instead of the whole model |
| **Reward hacking** | Raising the score without getting better at the task |
| **Test-time compute** | Extra work done while answering |
| **RAG** | Finding relevant text and adding it to the prompt |

## Notes on accuracy

- **Don't compare scores between papers.** They use different models, tests and budgets.
- Results are the authors' own. I did not reproduce any of them.
- Papers 4 to 7 are recent, so there has been little time for others to confirm them.
- Worked examples marked "illustrative", and comments marked "my note" or "my view", are not from the papers.

## Related notes in this repo

[Memory systems](../research/memory-systems.md) · [Context engineering](../research/context-engineering.md) · [Long-context systems](../research/long-context-systems.md) · [Graph RAG](../research/graph-rag.md) · [Loop engineering](../research/loop-engineering.md) · [Evals](../research/evals.md)
