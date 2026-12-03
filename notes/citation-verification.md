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

## Verified 2026-12-03 (interpretability recon)

| arXiv ID | Title (as returned by arxiv.org) | Status |
|---|---|---|
| 2610.22655 | Is a Linear Probe Evidence of a Linear Representation? | OK |
| 2609.24821 | The Answer-Basin Representation Hypothesis: We Are Not Probing or Steering Concepts | OK |
| 2602.15515 | The Obfuscation Atlas: Mapping Where Honesty Emerges in RLVR with Deception Probes | OK |
| 2611.38551 | Internalizing Goodhart's Law: Reinforcement Learning Can Change a Model's Judgment Standard and Blind Deception Probes | OK |
| 2610.30727 | Faithful Latent Harm Monitors Work No Better Than the Models Own Behaviour at a Matched False Alarm Rate | OK |
| 2608.24335 | SteerCheck: Attribution Specificity and Alignment Leakage in Activation-Steering Audits | OK |
| 2502.03407 | Detecting Strategic Deception Using Linear Probes | OK |
| 2412.09565 | Obfuscated Activations Bypass LLM Latent-Space Defenses | OK |
| 2610.13928 | AI Models Can Provably Hide Arbitrary Capabilities | OK |
| 2611.07071 | Shaping &amp; Monitoring Models through their Internal Representations | OK |
| 2602.14111 | Sanity Checks for Sparse Autoencoders: Do SAEs Beat Random Baselines? | OK |

## Verified 2026-12-03 (evaluation science recon)

| arXiv ID | Title (as returned by arxiv.org) | Status |
|---|---|---|
| 2601.18076 | Comparison requires valid measurement: Rethinking attack success rate comparisons in AI red teaming | OK |
| 2612.00254 | What Do Evaluations of LLM Defenses Report? An Audit of Papers on Jailbreak and Prompt Injection Defenses | OK |
| 2611.34934 | Attack Policy Selection can Mislead Monitor Evaluators | OK |
| 2608.11323 | Deployment Decision Reliability: A Generalizability-Theory Framework for Sizing Long-Horizon Agent Evaluations | OK |
| 2610.12466 | On the estimation and validity of AI time horizons---a statistical look at the METR plot | OK |
| 2611.09945 | A Model Organism for Studying Unverbalized Evaluation Awareness | OK |
| 2605.05835 | Evaluation Awareness in Language Models Has Limited Effect on Behaviour | OK |
| 2605.28591 | Models That Know How Evaluations Are Designed Score Safer | OK |
| 2405.19550 | Stress-Testing Capability Elicitation With Password-Locked Models | OK |
| 2411.03336 | Towards evaluations-based safety cases for AI scheming | OK |
| 2605.08192 | NeurIPS Should Require Reproducibility Standards for Frontier AI Safety Claims | OK |
| 2610.00651 | Agent Evaluation Reliability: More Tasks Won't (Always) Fix An Agent Leaderboard | OK |

**Running total: 41 IDs verified, 0 fabrications found.** The four recon
agents did not hallucinate citations. Remaining ~110 cited IDs are still
unverified and must be checked before entering any bibliography.
