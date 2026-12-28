# Direct Preference Optimization (DPO)

*Rafailov et al., Stanford, NeurIPS 2023. [arXiv 2305.18290](https://arxiv.org/abs/2305.18290), read in v3. Summary written December 2026.*

**In one line:** you can train a model on "people preferred A over B" with one simple loss, with no reward model and no reinforcement learning loop.

**What you will learn:** preference-based post-training

## The topic from scratch

For many tasks nobody can write the perfect answer, but people can easily say which of two answers is better. **Preference training** uses those choices.

The standard route, **RLHF**, has three stages:

1. SFT, so the model gives sensible answers.
2. Train a **reward model** to predict which answer people prefer.
3. Use RL (usually PPO) to raise that reward, with a penalty for drifting too far from the SFT model.

It works, but it means several models, constant sampling and delicate tuning.

## How DPO shortens it

For the goal in stage 3, the best possible model has a known mathematical form. Turn that formula around and the reward can be written **using the model itself**:

```
reward(answer) = β · log( new model's probability / reference model's probability ) + constant
```

The constant is very hard to compute, but it is the same for both answers to a prompt. **Compare two answers and it cancels.** What is left is an ordinary classification loss:

```
loss = −log sigmoid( reward(preferred) − reward(rejected) )
```

`β` controls how closely the model stays to the reference. Pairs the model already ranks correctly have little effect; pairs it gets wrong have more.

**Example (illustrative, β = 0.1).** Against the reference, the preferred answer's log-probability has risen by 1 and the rejected one's has fallen by 1. The reward gap is 0.1 × 2 = 0.2, sigmoid gives about 0.55, and the loss is about 0.60. Training keeps widening the gap.

## Key results

| Test | DPO | PPO |
|---|---|---|
| Reddit summaries, win rate judged by GPT-4 | ~61% | 57% |
| New domain (news articles), win rate | 0.36 | 0.26 |

When people judged the summaries, they preferred DPO (temperature 0.25) over PPO (temperature 0) 58% of the time.

DPO was also less sensitive to the sampling temperature. On the dialogue task it roughly matched picking the best of 128 samples, which is far more expensive when answering.

## Limits and cautions

- Tested on models up to 6B parameters.
- It learns from a **fixed** set of pairs. It does not try new answers during training.
- Much of the evidence uses GPT-4 as the judge. The authors checked it against people and found it agreed about as often as people agree with each other.
- The authors leave over-optimisation and wider generalisation as open questions.
- It needs a sensible reference model. If you have none, first fine-tune on the preferred answers.

## Why it matters in practice

- *My view:* DPO fits **tone, style and helpfulness**, where people can compare but not score. If a program can check the answer, the RL methods in papers 02, 04 and 05 use that signal more directly.
- Pairs can come from real use, for example a draft and the version staff corrected it to. Get consent and remove personal details first.
- **Not related to SDPO** (paper 05), despite the name.
