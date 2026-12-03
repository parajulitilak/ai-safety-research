# Cross-literature scoop check — 2026-12-03

The four thread recons each searched **within their own literature**. That
systematically overestimates novelty: the strongest competing work for a
control-theory idea sits in statistics, and for a security idea sits in ML
testing. This pass searched across literatures. It killed or damaged four of
the six candidates.

All IDs below verified against live arXiv abstract pages.

## KILLED: Topic 2 — coverage estimation for red-teaming

| ID | Title | Why it kills |
|---|---|---|
| 2611.15835 | Controlling the Probability of Unknown Unknowns in Pre-Deployment Testing of AI Systems | Anytime-valid upper confidence sequence on P(unseen failure mode). Explicitly a sequential Good-Turing variant. Handles distribution shift AND imperfect automated labeling. Validated on real coding-agent traces. **This is the stopping rule.** |
| 2607.21735 | What AI Red-Team Evaluations Can and Cannot Prove | Closed-form evidential ceiling; explicitly states it "covers adaptive and automated red teaming"; audits eight evaluation suites. **This is the title question.** |
| 2610.41244 | A Unified Framework for Probability Estimation of Data-Dependent Events | Adaptive missing-mass estimation where the region is selected by the same sample; error bounded via VC dimension and mutual information. **This was the planned differentiation.** |
| 2604.05057 | Blind-Spot Mass: A Good-Turing Framework for Quantifying Deployment Coverage Risk in ML Systems | Good-Turing for deployment coverage risk. |

Residual gap: severity-weighted missing mass (unseen *risk*, not unseen
probability) is genuinely unaddressed. But Mossel & Ohannessian's impossibility
result means no assumption-free guarantee exists, so the contribution would be
an estimator under stated assumptions — thin for main track.

**Verdict: withdraw.**

## KILLED: backup — noisy auditor in the control game

The AI-control recon claimed "no paper has propagated a noisy auditor back
through the control game." **This is false.** Games for AI Control (2409.07985)
already relaxes the perfect-auditor assumption and reports that auditor
false-negative rate lowers safety roughly linearly in the worst case, while
false positives raise safety up to the audit threshold and cut usefulness
faster the more the blue team audits.

**Verdict: withdraw.** Recon error.

## DAMAGED: backup — lineage diversity and collusion

Far more crowded than reported, and the findings already conflict:

- 2607.06596: in-lineage monitors 41% vs off-lineage 19% at matched audit cost
- a four-family panel: 6.5pt gap (~1.5x), widening to 18.4pt with frontier vendors
- another: cross-lineage panels detect **no better**, permutation p = 0.13
- 2608.16190 "Decorrelation Is Not Complementarity"
- 2611.10620 "What Do Collusion Probes Read? Three Pitfalls"
- 2610.30582 Model Organisms of Collusion
- a dedicated collusion research sprint ran in October 2026

Critically: **prompt choice alone moves detection by >3x on fixed weights**,
which is larger than the lineage effect anyone reports.

**Verdict: the original framing is dead, but a reconciliation paper is live** —
showing the lineage effect is confounded by prompt sensitivity would explain
why four groups disagree. Cheap. Kept as the contingency option.

## DAMAGED: Topic 1 — defense fingerprinting

The premise ("nobody has checked whether defenses are fingerprintable") is
false:

| ID | Title |
|---|---|
| 2502.01241 | Peering Behind the Shield: Guardrail Identification in Large Language Models |
| 2607.02121 | Behind the Refusal: Determining Guardrail Activation via Behavioral Monitoring |
| 2608.22213 | AdaptPrint: Response-Adaptive Fingerprinting of Black-Box LLM Services |
| 2610.32092 | AgentTrace: Execution-Level Fingerprinting of Black-Box LLM Agents |
| 2609.28559 | Who Is Behind the Harness? Fingerprinting LLMs through Agentic Behavior |

Guardrail identification exists and reportedly reaches F1 ~98% from HTTP,
lexical and timing signals.

**What survives:** nobody has closed the loop from fingerprintability to the
*adaptive-evaluation threat model* — i.e. measured a one-shot
fingerprint-then-strike attacker's ASR against both the oracle-knowledge
adaptive attacker and the static attacker. A secondary source also claims no
public reconnaissance technique is reliably correct on *agentic* deployments,
which if true points to an interesting answer.

**Verdict: demoted from "unoccupied" to "premise occupied, consequence open."**
Weaker, but not dead.

## SURVIVING STRONGEST: probe evasion under the deployment-realistic affordance

Search found no paper combining: deception probe as target, restricted feedback
(scalar/binary/none), query budget, and evasion-vs-capability frontier.

Nearest competitor is **2507.12691, "Benchmarking Deception Probes via
Black-to-White Performance Boosts"**, which compares white-box token-level probe
activations against black-box monitoring and studies "deception dilution."
**This must be read in full before any commitment** — it is the one paper that
could kill this topic too.

See `notes/topic-probe-evasion.md`.

## Lesson for process

Per-thread recon over-reports novelty. Every candidate gets a cross-literature
check against statistics, ML testing, and classical security before it gets a
single hour of implementation.
