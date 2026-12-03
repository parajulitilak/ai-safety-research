# Citation verification log

Subagent literature reports are model output and may contain fabricated arXiv
IDs. Nothing gets built on an unverified citation. Verification = fetching
`https://arxiv.org/abs/<id>` and confirming `citation_title` matches the claim.

## Verified 2026-12-03 (agent-security recon)

| arXiv ID | Title (as returned by arxiv.org) | Status |
|---|---|---|
| 2510.09023 | The Attacker Moves Second: Stronger Adaptive Attacks Bypass Defenses Against LLM Jailbreaks and Prompt Injections | OK |
| 2602.10453 | The Landscape of Prompt Injection Threats in LLM Agents: From Taxonomy to Analysis | OK |
| 2606.15057 | AutoDojo: A Generative Benchmark for Evaluating Prompt Injection Defenses in LLM Agents | OK |
| 2611.32194 | LLM Agent Authorization Across Context Compaction | OK |
| 2611.17115 | CapLite: Prompt-Injection Defense for Small Language Model Agents without Model-Written Security Artifacts | OK |
| 2611.37071 | DefenseComposer: Knowledge-Guided Defense Stacking Against Indirect Prompt Injection | OK |
| 2610.03089 | Securing Computer-Use Agents Against Branch Steering Attacks | OK |
| 2611.11506 | On the Relative Security of Prompt Injection: Mechanised Definitions, Defences and Verdicts for LLM Agents | OK |

## Known UNVERIFIED (flagged by the recon agent itself)

- CCS 2026 titles (DRIP, LocalAlign, zkAgent, in-page injection measurement) —
  `sigsac.org` unreachable from the session; from search snippets only.
- Simon Willison 2026 posts — `simonwillison.net` unreachable. The widely-repeated
  "720 attempts, zero successes" vendor claim is UNVERIFIED.
- 2606.27567 (claimed impossibility proof) — unknown authors, no venue. Do not build on.
- IEEE S&P 2027 acceptances are self-reported in arXiv comments only.
- Free-tier API quotas cited in the recon predate mid-2026. **Must be re-measured
  before any call budget is committed.**
