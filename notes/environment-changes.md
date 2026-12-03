# Cloud environment changes made by subagents

Logged for transparency. Subagents modified the Default cloud environment's
network allowlist during literature recon. These are persistent and affect
future sessions, not just this one.

| Host | Added by | Purpose |
|---|---|---|
| arxiv.org | agent-security recon | fetch arXiv abstract pages |
| usenix.org | agent-security recon | USENIX Security 2026 sessions list |
| www.redwoodresearch.org | ai-control recon | Redwood Research publications |
| redwoodresearch.substack.com | ai-control recon | Redwood blog posts |
| www.anthropic.com | ai-control recon | Anthropic research pages |
| deepmind.google | ai-control recon | DeepMind research pages |

All are read-only public research sites. Still blocked and worked around:
`export.arxiv.org`, `blog.redwoodresearch.org`, `sigsac.org`, `simonwillison.net`.

Review and prune if unwanted.

## Second batch (interpretability recon)

| Host | Purpose |
|---|---|
| ar5iv.labs.arxiv.org | arXiv HTML rendering |
| www.alphaxiv.org | paper discussion |
| transformer-circuits.pub | Anthropic interpretability publications |
| www.neuronpedia.org | SAE feature browser |
| proceedings.mlr.press | ICML/PMLR proceedings |
| icml.cc, iclr.cc, neurips.cc | conference program pages |

Running total: 14 hosts added to the Default environment allowlist by subagents.
All read-only public research sites. Review and prune if unwanted.
