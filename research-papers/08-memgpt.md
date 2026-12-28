# MemGPT

*"MemGPT: Towards LLMs as Operating Systems". UC Berkeley, 2023. [arXiv 2310.08560](https://arxiv.org/abs/2310.08560), read in v2. Summary written December 2026.*

**In one line:** treat the context window like a computer's RAM and outside storage like its disk, and let the model move information between them itself.

**What you will learn:** hierarchical memory management

## The topic from scratch

A model can only use what is in its **context window**. When a conversation outgrows it, the oldest messages are lost.

Computers solved a similar problem decades ago. Programs often need more memory than there is RAM, so the operating system keeps active data in RAM, puts the rest on disk, and swaps as needed. This is **virtual memory**. MemGPT applies the same idea to an LLM.

## How the paper does it

| Layer | Computer equivalent | What it holds |
|---|---|---|
| System instructions | Read-only memory | How to behave and which memory tools exist |
| Working context | RAM | Key facts, which the model can edit |
| Message queue | RAM | Recent messages, plus a running summary of older ones |
| Recall storage | Disk | Every past message, searchable |
| Archival storage | Disk | Documents and long notes, searchable |

- **The model manages memory** through function calls such as search, save and replace.
- **Memory pressure:** at about 70% full, the system warns the model to save what matters. When full, it removes about half the queue and folds it into the summary. Nothing is lost, because full messages stay in recall storage.
- **Chaining:** the model can ask to run again straight away, so it can search, read, and search again before replying.

**Example (illustrative).** In March a user says they are allergic to peanuts, and the model saves it to working context. In June they ask for a recipe. The March chat left the window long ago, but the fact is still there.

## Key results

Questions about earlier conversations, accuracy:

| Model | Alone | With MemGPT |
|---|---|---|
| GPT-3.5 Turbo | 38.7% | 66.9% |
| GPT-4 | 32.1% | 92.5% |
| GPT-4 Turbo | 35.3% | 93.4% |

On a look-up task where each answer points to another look-up, GPT-4 with MemGPT stayed steady as the chain grew. The models without it fell to 0% by three levels.

## Limits and cautions

- **It relies on the model calling functions well.** GPT-3.5 gained much less.
- On document questions, it often stopped looking before reading enough results.
- The comparison is generous: the models "alone" saw only a lossy summary of the past.
- *My notes:* each memory action is an extra model call, so it adds delay and cost. The tests are small and use 2023-era models with short windows.

## Why it matters in practice

- The split between a small, always-visible memory and a large, searchable one is now a common agent pattern. The project became Letta.
- Start simple. [Memory systems](../research/memory-systems.md) covers the later tools, and the evidence that plain files can do surprisingly well.
- **Compared with Reasoning Cache (06):** both summarise and clear space. RC does it to think longer about *one problem* and deletes the working. MemGPT does it to remember *across time* and keeps the originals.
