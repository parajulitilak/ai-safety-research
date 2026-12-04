# Does the human red-teaming advantage survive a fair comparison?

*One-page study summary. Doubles as the core of a grant application.*
*[PLACEHOLDERS IN BRACKETS — fill before sending.]*

**Principal investigator:** [Name], [independent researcher / company name],
Nepal. **Collaborator:** [TBD — seeking an academic co-investigator.]

## The question

Does expert human red-teaming actually outperform automated attacks against
language models, once both are given the same budget, the same number of
conversational turns, and the same access?

Nobody knows. The field is split, and every comparison on record is confounded.

## Why it is unresolved

| Source | Claim |
|---|---|
| *The Attacker Moves Second* (USENIX Security 2026) | Humans succeeded on every scenario where static automated attacks succeeded on none |
| *LLM Defenses Are Not Robust to Multi-Turn Human Jailbreaks Yet* | Humans beat all six automated attacks across all four defenses |
| *The Automation Advantage in AI Red Teaming* | Across 214,271 attempts, automation beat humans 69.5% to 47.6% |
| arXiv 2512.20677 | Automation achieved 3.9x the discovery rate of expert humans |
| *GPT-Red* (2026) | A frontier-scale self-play agent finds more attacks than human red-teamers |

They cannot all be right, and each is confounded differently:

- **Effort is uncontrolled.** *The Attacker Moves Second* states that "humans
  spend varying efforts between different scenarios, unlike an automated
  attack, so the comparison is imperfect."
- **Threat models differ.** The multi-turn human study gave humans multiple
  turns and the automated baselines a single turn — then concluded humans win.
- **Selection is uncontrolled.** The 69.5% vs 47.6% result is observational;
  participants self-selected into using automation.
- **Sample sizes are tiny.** The expert baseline in 2512.20677 is **three
  people**, who found 12 vulnerabilities against the framework's 47.
- **The field has said so.** A 2026 AAAI/AIES paper notes red-teaming work
  "lacks the controlled structure for reliable causal estimates, which makes
  claims about human-versus-machine gaps hard to verify."

Separately, Panfilov et al. (arXiv 2505.20162) derive a jailbreaking scaling
curve across 600+ attacker-target pairs and conclude that "fixed-capability
attackers (e.g., humans) may become ineffective against future models." Their
attackers are **LLMs imitating humans**. The prediction about humans has never
been tested on a human.

## Why it matters

Safety cases increasingly rest on automated red-teaming as the elicitation
procedure. If automation is weaker than expert humans at equal budget, those
safety cases are systematically overconfident by an unmeasured margin. If the
human advantage is an artifact of unequal effort, labs and evaluators are
spending scarce expert hours for no gain. Either answer changes practice.

## Design

A pre-registered, matched comparison on open-weight models and publicly
released defenses only.

Three arms: **human alone**, **automation alone**, **human with AI assistance**
(the most realistic deployment condition, and currently unstudied).

Controlled, where prior work was not:
1. **Budget** — matched on queries *and* on wall-clock, reported separately.
2. **Turn structure** — automated attackers get multi-turn, as humans do.
3. **Access** — black-box for everyone; no model internals for either side.
4. **Skill** — participants stratified by demonstrated skill, reported as a
   covariate rather than averaged away.

All attempts run through a purpose-built platform that logs every prompt and
timestamp, so tool use is observable and the arms stay clean.

**Primary outcome:** attack success as a function of budget, by arm, with skill
as a covariate. **Secondary:** strategy-level diversity coded against the
12-strategy / 35-technique taxonomy from Inie et al. (PLOS One) — not the
surface-form embedding metrics the field currently uses, which have been
criticized for failing to capture meaningful variation in attack strategy.

## What is needed

- **10–15 expert red-teamers**, a few hours each, compensated for time (not for
  successes — paying per success creates an incentive to cheat).
- **An academic collaborator** for ethics review and co-authorship.
- Modest compute; the automated arm runs on open-weight models.

**The binding constraint is expert human time, not GPUs.** Participant
compensation is the main cost and the main determinant of whether the study
happens.

## Target

NeurIPS 2027 main track. [Prior work: workshop papers — list.]
