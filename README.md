# ai-safety-research

Working repository for AI safety & security research. Raw findings, literature
recon, and exploratory experiments live here. Each publishable paper gets its
own clean repository; this one keeps the full trail, dead ends included.

**Target:** NeurIPS 2027 main track (abstract deadline ~May 2027).

## Layout

| Path | Contents |
|---|---|
| `literature/` | Literature recon per research thread. Raw, unedited agent reports plus synthesis. |
| `notes/` | Scope decisions, candidate topics, scooping watch, meeting notes. |
| `experiments/` | Exploratory code. Nothing here is a paper artifact. |

## Constraints driving topic selection

- **Compute:** free-tier Colab/Kaggle (T4, occasional A100, 12h caps) + free LLM API tiers.
  No cluster, no paid API budget. Topics must be bottlenecked on experimental
  design, not FLOPs.
- **Time:** 15–25 h/week, solo.
- **Novelty bar:** no "method X applied to setting Y". Target untested
  load-bearing assumptions in existing literature.

## Citation hygiene

Every arXiv ID in this repo must resolve to a real paper with a matching title.
Agent-generated reports are verified before anything is built on them; see
`notes/citation-verification.md` for what has been checked.
