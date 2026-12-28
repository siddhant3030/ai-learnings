# Cooperative SFT and RL (BRIDGE)

*"Beyond Two-Stage Training: Cooperative SFT and RL for LLM Reasoning". CUHK and Microsoft Research Asia, ICML 2026. [arXiv 2509.06948](https://arxiv.org/abs/2509.06948), read in v3. Summary written December 2026.*

**In one line:** don't run imitation first and RL second. Run them together, and let the imitation part learn to teach only what helps RL.

**What you will learn:** joint post-training strategies

## The topic from scratch

SFT and RL have opposite strengths:

| | SFT (copy examples) | RL (try and get scored) |
|---|---|---|
| Good at | Learning quickly from expert answers | Finding methods that generalise |
| Bad at | Overfits to the examples | Wastes effort when it rarely finds a right answer |

The obvious ways to combine them both have problems:

- **SFT, then RL:** the SFT stage does not know what RL will need, and RL can wear away what SFT taught.
- **Add the two losses together:** the goals pull against each other. In this paper it often does worse than RL alone.

## How the paper does it

BRIDGE treats it as a **teacher and a student** (formally, bilevel optimisation):

- The **student** is the base model. It learns mainly by RL, with some SFT guidance.
- The **teacher** is a small add-on (LoRA) that learns from the expert examples.
- A **second copy of the student trains with RL only**, for comparison.
- The teacher is rewarded for the **cooperative gain**: how much better the guided student does than the RL-only copy.

So the teacher is not judged only on copying the examples. It is also judged on whether its teaching helped.

**Example (illustrative).** The RL-only copy scores 0.40 and the guided student scores 0.46. The gain is +0.06, so that guidance is reinforced. If the guided student had scored 0.38, the teacher would be pushed to change.

The add-on is merged into the model at the end, so answering costs nothing extra.

## Key results

Average accuracy over five maths benchmarks:

| Model | BRIDGE | Best other method | RL only | SFT then RL | Losses added |
|---|---|---|---|---|---|
| Qwen2.5-3B | **36.0** | 32.5 | 32.2 | 32.2 | 29.4 |
| Llama-3.2-3B | **24.7** | 21.9 | 21.8 | 18.9 | 20.0 |
| Qwen3-8B | **49.9** | 45.9 | 42.9 | 45.5 | 40.1 |

- **The gain signal is what matters.** Without it, the 8B result falls to 40.3.
- **Training time falls** by 44% (3B) and 14% (8B) against two-stage training, but it uses more memory.

## Limits and cautions

- It wins on **average**, not on every benchmark. SFT-then-RL beats it on MATH500 for Qwen3-8B, for example.
- Tested only on tasks with checkable answers, at 3B to 8B.
- The extra copy of the student costs memory. The authors say it dominates at 70B and above.
- *My note:* some of the test sets, such as AIME, are very small, so differences of a few points there are noisy.

## Why it matters in practice

*My view:* few teams will implement this. The useful lesson is general: **judge training data by whether it improves the final result, not by how good it looks.** If you do SFT then RL, always compare it with RL alone.
