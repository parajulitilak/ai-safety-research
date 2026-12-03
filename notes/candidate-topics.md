# Two proposed topics — NeurIPS 2027

Selected from four thread recons (agent security, AI control, interpretability,
evaluation science). Selection criteria: (1) rests on a load-bearing assumption
the field has not tested, (2) feasible on free-tier compute, (3) not already
staffed by a group that will publish it first, (4) the two must be genuinely
distinct in method, literature and failure mode.

---

## TOPIC 1 — The Kerckhoffs Gap: what does it cost an attacker to identify an agent's defense?

**Thread:** agent security. **Method:** adversarial measurement / side-channel reconnaissance.

### The gap
Every adaptive evaluation in this field — including *The Attacker Moves Second*
(2510.09023, USENIX Security 2026), AutoDojo (2606.15057), and AgentPI
(2602.10453) — grants the attacker full knowledge of which defense is deployed.
That is the Kerckhoffs assumption, imported from cryptography without comment.
It is the reason the field's headline numbers are catastrophic (12/12 defenses
broken at >90%).

Real attackers plant content in a web page, a document, or a tool result. They
do not see the victim's configuration, and in the indirect-injection setting
they often get **no feedback at all** about whether the payload fired.

**Nobody has measured whether the assumption is approximately true.** If
defenses are cheaply identifiable from observable behaviour, adaptive numbers
are the correct deployment numbers and the field's pessimism is calibrated. If
identification is expensive or impossible, static numbers are closer to the
truth and the field has been systematically over-stating risk.

### The claim to test
*Defense identity is recoverable from a small number of benign-looking probes,
and the number of probes required — the **information cost of defense
identification** — is the right security parameter for agent defenses.*

### Experiment
1. Deploy 8–10 published defenses with public code behind one uniform agent
   interface (open-weight backbone on T4; frontier free tier for 1–2 arms).
2. Measure mutual information between a single benign probe's observable
   response and defense identity. Candidate channels: latency, refusal
   phrasing, tool-call shape and ordering, truncation artifacts, sanitization
   residue, the characteristic rewrite signature of detect-and-remove filters.
3. Build a **one-shot defense-adaptive attacker**: fingerprint, then select from
   a payload library. No feedback loop, no optimization against the live target.
4. Compare its ASR against (a) the oracle-knowledge adaptive attacker and (b)
   the static attacker. Report the gap as a function of probe budget.

### What would falsify it
If MI between probe response and defense identity is near zero, or if the
one-shot attacker performs at static-attacker level, the claim fails — and that
is the publishable result, because it means adaptive evaluation is a worst-case
bound far from deployment reality.

### Compute
~1k probes for fingerprinting; ~8–10k calls for the attack evaluation. Under
15k total. Open-weight agents on T4 for most arms. **Contingent on free-tier
quota verification.**

### Scoop risk
Low-moderate. ML-security groups do not think in reconnaissance terms. The
realistic threat is ETH Zürich / Tramèr (Debenedetti is the AgentDojo author and
this group sets evaluation standards). Differentiate by making the headline the
**information-theoretic cost of identification**, not "we fingerprinted some
defenses."

### Venue note
Honestly: this is a *better fit for USENIX Security or IEEE S&P* than NeurIPS.
It is NeurIPS-viable if framed around the evaluation-methodology implication —
"does the adaptive threat model match deployment?" — rather than as a system
attack. Consider submitting to both tracks on different framings.

---

## TOPIC 2 — What does a failed red-team license? Coverage-corrected bounds for attack-absence claims

**Thread:** AI control + evaluation science. **Method:** sampling theory / survey statistics.

### The gap
Two threads independently arrive at the same missing piece.

*From AI control:* every control safety case (2501.17315, 2411.03336) rests on
Claim 1 — that red-team elicitation is adequate. Four papers show elicitation
fails by large margins; all four say "treat our number as an upper bound"; none
can say how loose the bound is. **There is no stopping rule and no coverage
estimate.** Human-crafted attacks beat all model-generated attacks in three
independent settings.

*From evaluation science:* frontier safety frameworks make "capability absent"
and "below threshold" claims. Only ~22–26% of defense papers report repeated
runs at all (2612.00254). No audit of achieved power exists.

These are the same problem wearing two hats: **what does N failed attack
attempts actually license?**

### The key distinction (and the differentiation from existing work)
A power analysis answers: *given the attack distribution I am sampling from,
how many samples do I need?* That question has a workshop paper on it already
(ICML 2026 TAIGR, "When Can We Conclude a Dangerous Capability is Absent?").

The **coverage** question is categorically different: *am I sampling from the
right distribution at all, and how much attack mass have I never seen?* Power
analysis presupposes the attack distribution is correct. Capture-recapture
addresses the case where it is not. This distinction is the paper's spine.

### The claim to test
*Monitor-evading attack discovery can be modelled as species sampling, and a
bias-corrected capture-recapture estimator yields a usable lower bound on
unseen attack mass — hence an upper bound on true safety.*

### Experiment
1. Run several **independent** attack-discovery pipelines over one control
   setting: different attacker models, different attack taxonomies, plus a
   hand-crafted set. Record the overlap structure.
2. Apply Chao / jackknife-style estimators — **and derive the correction.**
   Standard estimators assume exchangeable sampling with constant capture
   probability. Attacks are not exchangeable and discovery probability depends
   on the monitor. Deriving and validating that correction **is the technical
   contribution**, and is what makes this a main-track paper rather than an
   application.
3. Validate against a near-enumerable attack space (small APPS backdoor
   families) where ground-truth coverage is computable.
4. Apply to a harder setting and produce an actual coverage number for a
   published control evaluation.

### What would falsify it
If the corrected estimator does not recover known coverage in the enumerable
validation setting, the method fails. Mitigation: the validation step comes
*first*, so this is discovered in month 2, not month 5.

### Compute
Near zero GPU. Many cheap LLM calls at APPS scale plus CPU statistics. The
cheapest strong option in the entire survey.

### Scoop risk
Low. Nobody in the control community does survey statistics. The pattern to
emulate is Nguyen & Fithian (2610.12466), Berkeley statisticians who re-analysed
METR's time-horizon plot from outside the field — real statistics brought to a
specific published AI-safety claim, by people with no lab.

### Venue note
Strong NeurIPS main-track fit: a theorem, a validated estimator, and an applied
result that revises a published safety number. Also a natural fit for the
NeurIPS "science of AI evaluation" community now forming.

---

## Why these two and not the others

Rejected, with reasons:

| Candidate | Why not |
|---|---|
| Noisy-auditor control game (control OP1) | Excellent and compute-free, but Griffin/Abate own the POSG formalism and AISI has publicly flagged human auditing. Highest scoop risk of the top tier. **Best backup if Topic 2 stalls.** |
| Lineage-distance collusion frontier (control OP3) | Very attractive — resolves a live OpenAI vs Anthropic production disagreement. AISI lists anti-collusion mitigations as planned work. **Second backup.** |
| Linearity diagnostics on safety concepts (interp P2) | Cheap and important, but it is "run existing diagnostics on a new domain" — the shape of paper we agreed to avoid, unless the transfer-predictor result lands. |
| Probe robustness under scalar-score threat model (interp P3) | Strong and security-flavoured, but overlaps Topic 1's threat-model-correction logic. Keeping the two topics distinct matters more. |
| Replication study of safety claims (eval OP5) | Structurally unavailable to frontier labs and genuinely valuable, but labour-intensive in a way that scales badly with 15–25 h/week, and reads as a complaint without a mechanistic taxonomy. |
| Negative-control battery (eval OP2) | Three in-review workshop submissions already cover single-method versions. |

## Honest scheduling assessment

Two NeurIPS main-track papers in five months, solo, at 15–25 h/week, with no
prior main-track publication, is not a realistic plan. A realistic plan:

- **Topic 2 as the main-track submission.** Cheapest, lowest scoop risk, and the
  validation step gives an early kill signal.
- **Topic 1 as a workshop paper first**, then a security-venue submission, then
  main-track later if it grows.

Committing to both at full scope risks two incomplete papers instead of one
strong one.

## Immediate next step (blocking)

**Measure actual free-tier API quotas** on Gemini / Groq / Cerebras / OpenRouter
from the account that will run the experiments. Both topics' budgets assume
~1k calls/day. At 200/day, Topic 1 becomes infeasible and Topic 2 does not.
This is a 30-minute task and it decides the plan.
