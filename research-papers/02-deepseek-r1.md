# DeepSeek-R1

*DeepSeek-AI, 2025. [arXiv 2501.12948](https://arxiv.org/abs/2501.12948), read in v2 (January 2026), which differs from the first version. Summary written December 2026.*

**In one line:** reward a strong base model only for correct final answers, and it learns long, self-checking reasoning without being shown how.

**What you will learn:** reasoning through reinforcement learning

## The topic from scratch

There are two broad ways to teach a model after pre-training:

- **Supervised fine-tuning (SFT):** show it good answers to copy.
- **Reinforcement learning (RL):** let it try, score the attempt, and make high-scoring behaviour more likely.

SFT is limited by the examples you can write. RL lets the model find its own methods, but it needs a **score you can trust**. Maths and code suit it well because a program can check the answer.

**GRPO**, the RL method used here, compares attempts with each other:

1. Sample 16 answers to the same question.
2. Score each one with a rule: is the answer right, and is the format right?
3. Push up the answers that beat the group average and push down the rest.

Older methods such as PPO train a second "critic" network to estimate that baseline. GRPO uses the group average instead, which is simpler and cheaper.

**Example (illustrative).** Four attempts score 1, 0, 0, 0. The average is 0.25 and the standard deviation is about 0.43. The correct attempt gets an advantage of about +1.73, and each wrong one about −0.58.

## How the paper does it

**R1-Zero** is the pure experiment: DeepSeek-V3-Base plus GRPO, with no SFT. Its answers grew longer, and it began to stop and re-check itself. It was also hard to read and mixed languages.

**R1** is the usable version, built in stages:

```
short SFT on readable reasoning examples
  → RL with rule rewards + a language-consistency reward
  → SFT on ~800K filtered samples (reasoning and general), restarting from the base model
  → RL with rule rewards + helpfulness and safety reward models
```

## Key results

| Benchmark | R1-Zero | R1 |
|---|---|---|
| AIME 2024 (maths) | 77.9 | 79.8 |
| GPQA (science) | 75.8 | 71.5 |
| IF-Eval (following instructions) | 46.6 | 83.3 |
| Codeforces rating | 1444 | 2029 |

- R1-Zero **started at 15.6%** on AIME 2024, so RL alone did most of the work.
- The later stages mainly bought usability. Zero still beats R1 on GPQA.
- **Cost:** $294K, assuming $2 per GPU hour. That covers three items only: R1-Zero, creating the SFT data, and R1. It is not the cost of the whole project.

## What did not work, and what depends on scale

- **The base model matters.** Early RL runs on a 7B and a 16B model gave no meaningful gain on AIME. But RL did lift Qwen2-Math-7B to 22.3% on AIME 2024, against 7.9% for the instruct version. So "RL fails on small models" is too strong.
- **Distillation beat direct RL at 32B.** Training a 32B model on R1's outputs scored 72.6 on AIME 2024. Large-scale RL on a 32B base scored 47.0.
- **Scoring each reasoning step** (process reward models) and **tree search** (MCTS) were tried in training and dropped. The authors still see both as useful when *answering*, for ranking or guiding candidates.

## Limits and cautions

- **Reward hacking.** With the learned helpfulness reward, the score kept rising while Codeforces performance fell. The team used that reward only for a short final stretch.
- Weak at structured output, no tool use, and it overthinks easy questions.
- Few-shot examples in the prompt hurt it. The authors suggest zero-shot prompts.
- The method needs a reliable checker. Open-ended writing does not have one.

## Why it matters in practice

- For a reasoning model, describe the problem and the output you want. Don't pad the prompt with worked examples.
- If you want a small model that reasons, distilling from a strong one is the first thing to try.
- The reward-hacking lesson applies to any automated score, including evals: see [evals](../research/evals.md).
