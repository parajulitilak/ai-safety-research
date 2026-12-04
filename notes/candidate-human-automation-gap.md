# Candidate: Is the human red-teaming advantage real? A controlled measurement

**Status:** survived the cross-literature scoop check that killed five previous
candidates. Not yet committed — see risks.

**Why this one is structurally different:** the five dead candidates were
gap-hunts — "the field assumes X, nobody tested X." Those gaps close in 3-9
months because gap-hunting is the field's standard strategy. This is not a gap.
It is **an open contradiction with a measurement failure the field has
repeatedly acknowledged in print and never fixed**, and the thing blocking a fix
is access to expert human red-teamers, not compute or cleverness. Access
bottlenecks do not close in six months.

---

## 1. The contradiction

Four papers, incompatible conclusions, same question.

| Paper | Finding |
|---|---|
| 2510.09023 *The Attacker Moves Second* (USENIX Sec '26) | Human red teams succeeded on **every** scenario where static attacks succeeded on none. "The best way to run a strong adaptive attack against most defenses was for a human to write some code and then run that code." |
| 2408.15221 *LLM Defenses Are Not Robust to Multi-Turn Human Jailbreaks Yet* | Human multi-turn jailbreaks exceed the ASR of **all six** automated attacks across **all four** defenses on HarmBench. |
| 2504.19855 *The Automation Advantage in AI Red Teaming* | Across **214,271 attack attempts**: automated **69.5%** vs manual **47.6%** success. Opposite conclusion. |
| 2512.20677 | Automated framework reports **3.9x higher discovery rate than manual expert red-teaming under matched query budgets**. |
| 2607.26115 *GPT-Red* | Claims to find more successful attacks than human red-teamers in its setting. |

## 2. The measurement failure, in the field's own words

Every one of these papers concedes the comparison is broken, and none fixes it.

- **Effort is uncontrolled.** 2510.09023: "humans spend varying efforts between
  different scenarios, unlike an automated attack, so the comparison is
  imperfect." Also: attempts-to-first-break is hard to compare because
  automation has "orders of magnitude more attempts."
- **Threat models differ.** 2408.15221: "we employ different threat models for
  human and automated attacks - while some automated attacks require access to
  model internals and all employ a single turn, human red teamers cannot access
  model internals but enjoy multiple turns." **They are not comparing the same
  thing.** Humans get multi-turn; the automated baselines get single-turn.
- **Skill is uncontrolled.** 2510.09023 notes human attackers in open
  competitions "range from highly skilled to largely inexperienced, so an
  average human attacker can understate human effectiveness."
- **Selection is uncontrolled.** 2504.19855's 69.5% vs 47.6% is observational —
  users **self-selected** into automation.
- **The field has named the problem.** A 2026 AAAI/AIES paper states
  red-teaming approaches "often lack the controlled structure for reliable
  causal estimates, which makes claims about human-versus-machine gaps hard to
  verify."

So the headline claim of the field's most-cited adaptive-attack paper — that
humans are needed — rests on a comparison its own authors call imperfect, and
the two papers reaching the opposite conclusion are confounded differently.

## 3. Why it matters beyond bookkeeping

Safety cases increasingly rest on automated red-teaming as the elicitation
procedure (2501.17315 Claim 1). If automation is genuinely weaker than expert
humans at equal budget, every automated-elicitation safety case is
systematically overconfident, and by an unknown margin. If automation is
actually *stronger* and the human advantage is an effort artifact, the field is
wasting expensive human red-team hours and should say so.

## 4. The study

A factorial, pre-registered, compute-and-affordance-matched comparison.

Controlled factors the existing literature confounds:
1. **Budget** — equalize on queries AND on wall-clock, reported separately.
   These give different answers and that difference is itself a result.
2. **Turn structure** — automated attackers get multi-turn, matching humans.
   This alone may close the gap, which would be a clean finding.
3. **Threat model** — both get black-box access only. No model internals.
4. **Skill** — recruit stratified by demonstrated skill, report skill as a
   covariate rather than averaging it away.
5. **Target** — open-weight models and published defenses with public code, so
   no NDA-covered material is involved anywhere.

Primary estimand: attack success as a function of budget, by attacker type,
with skill as a covariate. Secondary: **strategy-level** diversity, not
surface-form. QDRT's critique is that existing diversity metrics are "word
frequency or sentence embedding similarity," which "does not capture meaningful
variation in attack strategies." Use the 12-strategy / 35-technique taxonomy
from 2311.06237 (PLOS One grounded theory) as the coding frame.

The headline question: **conditional on matched budget and turn structure, does
the human advantage survive — and if so, which strategies carry it?**

## 5. Why this fits the researcher specifically

- Requires expert red-teaming craft to design the protocol and code human
  strategies credibly. That is tacit knowledge, not literature knowledge.
- Requires recruiting expert red-teamers — the hard-to-assemble resource. A
  Berkeley lab can do this but must pay for it; it is not a weekend project.
- Compute-light: the expensive component is human time, not GPU.
- Uses the stats skillset (factorial design, covariates, mixed models).
- **NDA-safe by construction** if targets are open models and public defenses.

## 6. Risks, honestly

1. **Human-subject recruitment is the project.** n=1 (the researcher) is not a
   study. Needs ~8-15 expert red-teamers. This is the main failure mode.
   Mitigations: recruit from CTF/bug-bounty and AI-security communities; run it
   as a public challenge; partner with an existing red-teaming community.
2. **Ethics/IRB.** Human subjects plus harmful-content generation. TU
   affiliation helps; needs to start early, not in month four.
3. **2512.20677 claims matched query budgets already.** Must be read in full
   before committing. It is the single highest-priority read.
4. **GPT-Red (2607.26115) must be read** — if it already controls properly,
   scope shrinks.
5. **It could be a null result.** "Gap disappears under matching" is publishable
   and arguably the more useful finding, but needs adequate power — which means
   the sample size must be planned up front, not discovered later.

## 7. Immediate next actions

1. Read 2512.20677 and 2607.26115 in full. **GO/NO-GO.**
2. Read 2408.15221 and 2504.19855 methods sections; tabulate exactly what each
   controlled and what it did not.
3. Check TU's human-subjects research requirements.
4. Apply to NVIDIA Academic Grant (AI Safety / Trustworthy AI track names
   red-teaming explicitly) and Nebius Research Grants. Verify eligibility on
   official pages, not aggregators.
