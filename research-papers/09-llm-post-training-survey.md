# LLM Post-Training: A Deep Dive into Reasoning Large Language Models

*Survey, MBZUAI and others, 2025. [arXiv 2502.21321](https://arxiv.org/abs/2502.21321), read in v2. Summary written December 2026.*

**In one line:** a map of everything done to a model after pre-training, sorted into fine-tuning, reinforcement learning and test-time scaling.

**What you will learn:** the broader post-training research landscape

## The topic from scratch

**Pre-training** teaches a model to predict text from a huge collection. The result knows a lot but is not yet a good assistant. **Post-training** is everything that comes after:

| Branch | Question it answers | Main methods | In this folder |
|---|---|---|---|
| **Fine-tuning** | How do I teach it by example? | Instruction tuning, distillation, LoRA (training a small add-on instead of the whole model) | 02, 04 |
| **Reinforcement learning** | How do I teach it by scoring? | Reward models, PPO, DPO, GRPO | 02, 03, 04, 05 |
| **Test-time scaling** | How do I get more from it without training? | Chain of thought, voting, tree search, checkers, self-refinement | 06 |

The survey came out before papers 04 to 07, so it does not cover them.

## The ideas worth keeping

**1. Score the result or the steps?** An *outcome* reward checks only the final answer. A *process* reward checks each step, which shows where things went wrong but is costly to label.

**2. Ways to spend effort when answering,** roughly from simple to complex:

- **Chain of thought:** ask for step-by-step working.
- **Self-consistency:** sample several answers and take the most common.
- **Best-of-N:** sample several and let a checker choose.
- **Tree of Thoughts and MCTS:** explore branches, back up, try others.
- **Self-refinement:** draft, criticise, revise.

**Example (illustrative).** Five samples answer 12, 12, 15, 12, 9. Self-consistency returns 12, with no checker needed.

**3. Extra thinking can stand in for size, up to a point.** The survey reports that a small model with well-used test-time compute can match one 14× larger on easy and medium questions. Bigger pre-trained models still win on the hardest.

**4. Open problems:** forgetting old skills while learning new ones, reward hacking, the cost of human feedback, overthinking, privacy, and deciding how much thinking each question deserves.

## Limits and cautions

Use this as a map, then check details in the original papers. I found these problems:

- **It contradicts itself on a practical rule.** Section 5.4 says revising step by step suits easier questions and parallel sampling suits harder ones. Section 7 says the opposite. Test it on your own task.
- **Its DeepSeek-R1 entry does not match the R1 paper I read** (v2, January 2026). The survey's table lists 240B-A22B and "DPO + GRPO". The R1 paper gives 671B (660B in one place) and describes GRPO with no DPO stage.
- **Its DPO formula** leaves out the log and the minus sign found in the DPO paper.
- **Process rewards and tree search look better here than in R1,** which tried both in training and dropped them. The two views can fit together: R1 still finds them useful when *answering*.
- Many of its numbers come from other papers, so treat them as **reported**.

## Why it matters in practice

*My suggested order when a model isn't good enough,* cheapest first:

1. Better prompt and context.
2. Retrieval, if it lacks facts.
3. Test-time methods, if it is careless but capable.
4. Fine-tuning with LoRA, if it needs a consistent style or format.
5. DPO if you have preference pairs, or RL if you have a reliable checker.

Measure at every step: see [evals](../research/evals.md).
