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

## Verified 2026-12-03 (AI control recon)

| arXiv ID | Title (as returned by arxiv.org) | Status |
|---|---|---|
| 2611.21832 | Auditors Struggle to Catch Sabotage In End-to-End Transcripts of AI Safety Research | OK |
| 2409.07985 | Games for AI Control: Models of Safety Evaluations of AI Deployment Protocols | OK |
| 2602.20628 | When can we trust untrusted monitoring? A safety case sketch across collusion strategies | OK |
| 2607.06596 | Calibration-Family Overfit: Why Trusted Sabotage Monitors Don't Transfer Across Lineages | OK |
| 2610.29178 | Correlated Failures of AI Approval Monitors | OK |
| 2603.04582 | Self-Attribution Bias: When AI Monitors Go Easy on Themselves | OK |
| 2604.03968 | TraceGuard: Structured Multi-Dimensional Monitoring as a Collusion-Resistant Control Protocol | OK |
| 2606.11998 | Bootstrapped Monitoring: Leveraging Transparent Reasoning to Oversee Stronger AI Agents | OK |
| 2609.28900 | Codetta: High-Capacity, Keyless, and Undetectable Multi-Agent Collusion | OK |
| 2610.31593 | Simulated Control Evals | OK |

Sampling note: 18 of ~86 cited IDs across two reports have been checked, chosen
as the ones the candidate topics actually depend on. Remaining IDs must be
verified before they enter a submission's bibliography.
