# Panini

*"Panini: Continual Learning via Structured Memory". UCLA, 2026 preprint. [arXiv 2602.15156](https://arxiv.org/abs/2602.15156), read in v1. Summary written December 2026.*

**In one line:** do the hard reading once, when a document arrives, and store it as linked question-and-answer pairs. Later questions then need only a few short facts.

**What you will learn:** continual learning and structured memory

## The topic from scratch

A trained model's knowledge is frozen. **Continual learning** means taking in new information after that. There are two families:

- **Change the weights** (keep training). It is costly, and the model can forget old skills.
- **Keep the weights fixed and write to an outside memory.** Panini does this.

The common version of the second is **RAG**: cut documents into chunks, find similar chunks, and paste them into the prompt. Its weaknesses are that the model re-reads raw text for every question, much of that text is irrelevant, and questions that need several facts joined together often fail.

## How the paper does it

**When writing.** An LLM turns each document into a small network called a Generative Semantic Workspace (GSW):

- **entities**, with their roles and states
- **events or relations** that link them
- **question-and-answer pairs** in both directions for each link

**When reading:**

1. One LLM call splits the question into a chain of simple ones.
2. Each step searches the stored pairs, and its answer fills in the next step.
3. The five best chains are kept throughout, so one early mistake need not ruin the result.
4. Only the matching pairs go to the model that writes the answer.

**Example, based on the paper's own sample document.** The text says Lothair II was king of Lotharingia and married Teutberga, daughter of Boso the Elder. To answer "Who was the father-in-law of the king of Lotharingia?":

```
Who was king of Lotharingia?     → Lothair II
Who was Lothair II married to?   → Teutberga
Who is Teutberga the daughter of?→ Boso the Elder
```

(The question is mine. The stored pairs are the paper's.)

## Key results

| Method | Average F1, six question sets | Tokens given to the answering model |
|---|---|---|
| **Panini** | **56.1** | **~320** |
| HippoRAG 2 | 53.3 | no separate row in the token table |
| Dense search + reranking | 50.5 | ~705 |
| Search-R1 | 47.2 | ~2,458 |

- **Knowing when not to answer:** in a test where some questions had no answer in the documents, Panini scored 79.9 on answerable questions and refused correctly on 72.8% of the others. HippoRAG 2 scored 72.5 and 58.5. Plain keyword search (BM25) refused correctly more often, 79.1%, but scored only 36.4 on the answerable questions.
- **Cost to build the memory:** $48.02, once, for 11,656 passages, using a discounted batch API.

## Limits and cautions

- **The accuracy lead is modest** (under 3 points over HippoRAG 2), and it loses on one of the six sets, PopQA. The big win is in tokens.
- The token count covers only the final answer. It leaves out building the memory and splitting the question.
- **"Continual" is tested narrowly.** The collection grew from 4K to about 12K passages, but every passage needed was there from the start. This shows it copes with clutter, not that it handles new or conflicting facts.
- Each document has its own network. Nothing yet reconciles facts across documents.
- If the writing step misses a fact, later questions can't find it.
- It is weaker when small open models do the work.
- The paper gives slightly different refusal-test numbers in the text (79.8 / 74.0) and in Table 4 (79.9 / 72.8). I used the table.

## Why it matters in practice

- Worth considering when documents change rarely, are asked about often, and the questions join several facts. *My view:* for simple look-ups, plain search with reranking is easier to run.
- A useful idea on its own: storing **questions and answers** makes a document easier to search, because users arrive with questions.
- Related: [graph RAG](../research/graph-rag.md) and [memory systems](../research/memory-systems.md).
