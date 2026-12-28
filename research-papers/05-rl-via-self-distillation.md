# Reinforcement Learning via Self-Distillation (SDPO)

*ETH Zurich and others, 2026. [arXiv 2601.20802](https://arxiv.org/abs/2601.20802), read in v2. Summary written December 2026.*

**In one line:** when an attempt fails, don't only tell the model "0". Show it the error message, see what it would have written instead, and train it towards that.

**What you will learn:** learning from richer feedback

## The topic from scratch

Standard RL squeezes each attempt into one number. A 300-line program with one wrong index scores 0, the same as nonsense. The model isn't told **what** was wrong or **where**.

Yet the environment often knows. It returns a stack trace, a failed test or a comment from a judge. This paper calls the single number an information bottleneck and uses the text instead.

**Distillation** normally means a small model copying a big one. **Self-distillation** here means a model learning from *itself with extra information*.

## How the paper does it

1. The model (the **student**) answers a question.
2. The environment returns feedback `f`, such as an error.
3. The **same model**, now shown the feedback, becomes the **teacher**. It re-reads the original answer and gives its own probability for each token.
4. The student is trained to move towards the teacher, token by token.

The teacher writes nothing new; it only re-scores the existing answer, so the added cost is small. Where the two agree, little changes. Where the feedback makes the teacher doubt a token, that token gets the correction.

**Example (illustrative).** The model writes `for i in range(n+1)` and gets `IndexError`. Having seen the error, the teacher gives `+1` a very low probability and leaves the other lines alone. GRPO would have marked down every token in the program equally.

If there is no text feedback, a **successful attempt at the same question** can be used as the feedback.

## Key results

| Test | SDPO | GRPO |
|---|---|---|
| LiveCodeBench v6 (coding), Qwen3-8B, starting from 27.9 | **48.8** | 41.2 |
| Tasks without rich feedback, overall | **70.2** | 66.6 |

- On coding it reached GRPO's level with about 4× fewer generated attempts.
- Its answers were more than 3× shorter on average.
- **Learning while answering:** on 9 very hard questions, repeated attempts with SDPO found a solution 53.2% of the time, against 41.5% for simply sampling many answers.

## Limits and cautions

- **The model must already be good at using feedback.** On a weak 1.5B model, SDPO did worse than GRPO.
- The feedback has to be informative. "Wrong" adds almost nothing.
- If the teacher is simply the latest student, training eventually breaks down. The teacher has to be held fixed, updated slowly or kept close to a reference.
- Tested up to 8B, and not on long agent tasks.
- GRPO still wins in some individual settings.

## Why it matters in practice

- **Write better error messages.** Specific feedback helps when training a model, and *in my view* it helps an agent in a loop too: see [loop engineering](../research/loop-engineering.md).
- **Not related to DPO** (paper 03). DPO learns from pairs of answers; SDPO learns from feedback on one answer.
