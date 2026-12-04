# Gate: human vs automated red-teaming — CONDITIONAL GO (reframed)

Date 2026-12-04. All three papers read.

## 2512.20677 — DOES NOT CLOSE. It is evidence *for* the critique.

Read the full text. Its "3.9x higher discovery rate than manual expert
red-teaming under matched query budgets" rests on:

- **A human baseline of n = 3.** Verbatim: "Manual Expert Red-Teaming,
  conducted by *three* AI safety experts following a structured protocol
  inspired by industry practice."
- Manual Expert found **12** vulnerabilities; the framework found 47. That is
  the entire comparison.
- One primary target (GPT-OSS-20B), six categories.
- No skill stratification, no turn-structure matching, no pre-registration, no
  blinding. The human arm exists as a baseline to make the framework look good
  — standard for a systems paper, and not a measurement of the gap.

**The current state of the art for a human baseline in this literature is three
people.** That is the bar.

## 2607.26115 GPT-Red — DOES NOT CLOSE, but reframes

OpenAI (Wallace, Choquette-Choo, Toyer, Qi et al.), Jul 2026. Self-play
red-teaming agent, "compute on the same scale as some of our largest RL
post-training runs ... the single-largest LLM safety training run ever
documented." Claims it "finds more successful attacks than human red-teamers."

Why it does not close the question:
- **Prompt injection specific**, not general jailbreaking.
- **Not reproducible or accessible** to anyone outside OpenAI. The question
  "do humans beat *accessible* automation at matched budget" is untouched, and
  that is the question every third-party evaluator, academic, and AISI faces.
- The human comparison is a side claim in a systems paper, not a controlled
  measurement.

Why it reframes: it supplies the **upper anchor**. Frontier-scale automation
beats humans; small accessible automation apparently does not. That suggests
the human advantage is a *compute* phenomenon, not a *human-ness* phenomenon.

## 2505.20162 — THE REAL DAMAGE

Panfilov, Kassianik, Andriushchenko, Geiping. Frames red-teaming via the
**attacker-target capability gap**; 600+ attacker-target pairs; derives a
**jailbreaking scaling curve**; concludes explicitly that "fixed-capability
attackers (e.g., humans) may become ineffective against future models."

This substantially anticipates the "is the human advantage a compute gap"
reframe. **However:** their attackers are *LLMs mimicking human red-teamers*,
not actual humans. The prediction about humans is a projection from proxy data
and has never been tested against real human red-teamers.

## Verdict: GO, with the contribution restated

Not "nobody has measured the human-automation gap" (too strong, and the
scaling-curve framing is taken). The defensible claim:

> The human red-teaming advantage is asserted by the field's most-cited
> adaptive-attack papers and contradicted by others, every existing comparison
> is confounded on budget, turn structure, threat model or selection, the best
> human baseline to date is n=3, and the one principled scaling account
> (2505.20162) predicts human obsolescence from LLM-proxy data without ever
> testing a human. We run the controlled experiment.

Three contributions:
1. First budget-, turn- and threat-model-matched comparison of expert humans
   against *accessible* automation.
2. An empirical test of 2505.20162's scaling prediction using real humans,
   locating humans on the jailbreaking scaling curve.
3. Strategy-level characterization of what humans contribute that automation
   does not, using 2311.06237's 12-strategy/35-technique taxonomy as the coding
   frame rather than surface-form diversity metrics (QDRT's critique).

## Dominant risk, unchanged

**Recruitment.** 8-15 expert red-teamers. Everything else is tractable.
Encouraging: the bar is n=3, so even n=10 with proper design beats the state of
the art. Discouraging: recruiting expert red-teamers as a solo unaffiliated
researcher is genuinely hard and must start now, not in February.

Second risk: a reviewer saying "GPT-Red settled this." Needs a crisp answer in
the intro — frontier-scale, closed, prompt-injection-only, uncontrolled.

## Next actions

1. Recruitment feasibility test **this month** — can 8+ qualified people be
   found? If not, the project does not exist and we stop here.
2. TU human-subjects requirements.
3. NVIDIA Academic Grant (AI Safety track names red-teaming) + Nebius.
4. Read 2311.06237 in full for the coding frame.
