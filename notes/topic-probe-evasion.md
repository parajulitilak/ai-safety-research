# Deep dive: Probe evasion under the deployment-realistic affordance

**Status:** strongest surviving candidate after the cross-literature scoop
check. Conditional on a go/no-go read of 2507.12691 in December.

---

## 1. The gap

Every published attack on activation-space safety and deception probes grants
the attacker an affordance no deployed adversary has.

| Paper | Attacker affordance |
|---|---|
| 2412.09565 Obfuscated Activations Bypass LLM Latent-Space Defenses | White-box gradient access to the probe |
| 2602.15515 The Obfuscation Atlas | RL gradient signal during training |
| 2507.12691 Benchmarking Deception Probes via Black-to-White Performance Boosts | White-box token-level probe activations, compared against black-box monitoring |

In an AI-control deployment, a monitored policy gets at most:

- a **scalar** monitor score per rollout, if it gets feedback at all
- more often **binary** accept/reject
- very often **nothing**, plus whatever it can infer in context

**Nobody has measured probe recall collapse as a function of query budget under
those affordances.** That affordance is what determines whether probes are
deployable as control monitors.

## 2. Why either outcome is publishable

- **Probes collapse under scalar-only feedback at modest budgets** → latent
  monitoring is not deployable in adversarial settings, and the
  "white-box monitoring is promising" agenda needs its threat model restated.
- **Probes hold under realistic affordances while collapsing under white-box**
  → the existing literature is a worst-case bound far from deployment, and
  probes are more useful than the field currently believes.

This is structurally the "adaptive vs static" debate from prompt injection,
transplanted to latent monitoring, where it has never been run. Note the
irony worth putting in the paper: in prompt injection the field moved *toward*
the strong-attacker assumption and found defenses were overrated; in latent
monitoring the field started at the strong-attacker assumption and may have
*underrated* defenses. Same methodological question, opposite error.

## 3. The deliverable

A **security curve**, not a number: evasion success vs query budget vs
capability cost, across four feedback granularities.

| Channel | Attacker sees |
|---|---|
| Blind | only that a probe exists |
| Binary | flagged / not flagged |
| Scalar | the probe score |
| White-box | gradients (existing literature; included as the upper bound) |

The second axis is the one nobody measures. 2412.09565 observed that
obfuscation **degrades complex-task performance**. That is the field's only
real hope: if evading the probe makes the model worse at its task, the probe
still buys something. **The evasion/capability frontier under realistic
affordances is the core contribution.**

## 4. Design

- **Probes:** Apollo's released deception probes (2502.03407, public code);
  plus a harmfulness/refusal probe as a second family.
- **Policy models:** Gemma-3-4B-it, Qwen3-8B at 4-bit on T4. One frontier arm
  via free API tier if quota allows.
- **Attack:** in-context iterative refinement with best-of-n, feedback-agnostic
  by construction so the same attacker runs on all four channels.
- **Settings:** Apollo's deception datasets first; agentic (SHADE-Arena /
  BashArena style) only if compute allows — do not make the headline depend on it.
- **Statistics:** repeated runs and clustered standard errors from day one
  (2411.00640 is the reference). The field's reporting baseline is low enough
  that doing this properly is itself differentiating.

### Two traps to pre-register against

1. **Adaptive-attack hygiene.** The attack must be tuned against the defense,
   not the defense weakened to suit the attack. Document the compute budget per
   channel and match it across channels, or the comparison is meaningless.
2. **Broken controls.** 2608.24335 (SteerCheck) shows the standard
   sign-randomized direction control retains substantial target alignment
   (rho = .94 between effect and signed cosine), and the isotropic control is
   too weak. Any null used here must be constructed deliberately.

## 5. Compute

~30-60 T4-hours plus free API tiers. Rollout volume dominates, not model size.
Fits the constraint, **conditional on quota verification**.

## 6. Scoop risk

- **2507.12691 is the kill risk.** It already compares white-box against
  black-box monitoring and studies deception dilution. If it covers the
  scalar-feedback arm, this topic shrinks to the capability-frontier
  measurement alone. Read in full first.
- ICLR 2027 submission `OpXKOAhH4O` (Probe-Driven Adversarial Co-Evolution) is
  adjacent and under review now.
- Differentiate on the **feedback-granularity ladder** and the
  **evasion/capability frontier** — not on "we attacked a probe."

---

## 7. Monthly milestones

Deadline assumption: NeurIPS 2027 dates are not announced. Based on prior
years, abstract registration is likely **mid-May 2027** with the full paper
about a week later. Treat as an estimate and confirm when the CFP appears.

Budget: 15-25 h/week.

### Month 0 — December (remainder, ~3 weeks, 45-70h) — KILL CHECK
The point of this month is to **not** start the project if it is already done.

- Read **2507.12691 in full**. Extract its exact threat model and feedback
  affordances. **GO/NO-GO GATE.**
- Read 2412.09565 and 2602.15515 in full; tabulate their threat models.
- Measure actual free-tier API quotas (Gemini, Groq, Cerebras, OpenRouter)
  from the account that will run experiments. Record calls/day observed.
- Get Apollo's probe code running. Reproduce **one** reported AUROC on one
  dataset. If it does not reproduce, that is itself a finding and the project
  changes shape.
- **Deliverable:** 2-page go/no-go memo committed to the repo.

### Month 1 — January (~80-100h) — HARNESS
- Implement the four feedback channels behind one interface over one probe.
- Implement the feedback-agnostic attacker loop.
- Establish clean baselines: probe AUROC with no attack, 2 models x 2 datasets,
  with error bars and repeated runs.
- **Deliverable:** working pipeline + reproduced baselines, committed.

### Month 2 — February (~80-100h) — FIRST MEASUREMENT
- Full feedback ladder at increasing query budgets, one model, one probe.
- Measure capability cost at each evasion point.
- Produce the first evasion/capability frontier plot.
- **DECISION POINT.** If evasion is flat across budgets under scalar feedback,
  the paper is "probes are robust under realistic affordances" — still
  publishable but a different paper. Decide which one you are writing, and
  write the title and abstract now.
- **Deliverable:** first frontier plot + chosen framing.

### Month 3 — March (~80-100h) — REPLICATION
This is where most findings die. Better here than in review.

- Second model family and second probe type.
- Adaptive-attack hygiene pass with documented, matched compute budgets.
- Construct and validate a proper null that survives the alignment-leakage
  problem.
- **Deliverable:** replication table. If it does not replicate across families,
  invoke the contingency below rather than pushing a single-family result.

### Month 4 — April (~80-100h) — DRAFT AND SELF-ATTACK
- Complete draft by mid-month. **Write the limitations section first** — it is
  the fastest way to find what is missing while there is still time to run it.
- Adversarial self-review. The most likely reviewer objection is "your attacker
  is too weak." Pre-empt it with a compute-matched white-box comparison showing
  the gap is affordance, not effort.
- Run the ablation the draft reveals is missing.
- **Deliverable:** full draft + ablations.

### Month 5 — May (~60-80h) — EXTERNAL READ AND SUBMIT
- **Send the draft to 2-3 outside researchers, or post to the Alignment Forum,
  at least 3 weeks before the deadline.** For a first main-track submission
  this is the highest-value time in the whole schedule.
- Final figures, reproducibility package: code, seeds, exact decoding
  parameters, judge prompts. 2605.08192 argues NeurIPS should require this;
  doing it unprompted is cheap differentiation.
- Abstract, then full paper.

## 8. Contingency

If the February decision point or the March replication kills it, fall back to
the **lineage-collusion reconciliation**: four groups report conflicting
same-family monitoring effects (41% vs 19%, 6.5pt, null at p=0.13) while prompt
choice alone moves detection >3x. Showing the lineage effect is confounded by
prompt sensitivity explains the disagreement, is cheap to run, and the
contradictions are already documented in `literature/ai-control-recon.md`.

Do not start the contingency in parallel. Sequence it.
