# Go/no-go: probe evasion under deployment-realistic affordance — NO-GO

Date: 2026-12-04. Gate closed early (was scheduled for December).

## What 2507.12691 actually does (read in full)

Parrack, Attubato, Heimersheim (Apollo Research), Jul 2025, rev Jan 2026.

- Its "black-to-white" axis is the **monitor's** access (token-level probe
  activations vs text only) — **not** the attacker's affordance. Orthogonal to
  our framing, as suspected.
- Its only evasion strategy is **deception dilution**: append 100
  true-but-irrelevant facts. Two variants. Researcher-pasted, not model-searched
  — the paper calls these datasets "quasi-on-policy."
- Effect is weak: Full Averaging (Pairs) 0.966 -> 0.931 AUROC.
- Keyword scan of full text: **zero** occurrences of "adaptive", "query budget",
  "best-of", "capability cost".
- Their own Limitations section says: *"this evasion strategy was quite weak...
  We hope that stronger evasion strategies could be designed."*

So 2507.12691 alone would have been a GO. It explicitly invites the follow-up.

## What kills it

The follow-up was already done, twice, by other groups.

| ID | Title | Why it kills |
|---|---|---|
| **2609.36490** | **LLMs Learn to Evade Latent Monitors from Prior Feedback Alone** | **This is the proposal.** Agent receives only the monitor's verdicts on its earlier responses, is never told what the monitor detects. Reported: scaling the in-context edit by 8x drops monitor **TPR from 100% to 27%**. Also handles the OOD-detector interaction (adding an OOD penalty lets the model evade both). Has a project site and a LessWrong write-up. |
| **2512.11949** | Neural Chameleons: Language Models Can Learn to Hide Their Thoughts from Unseen Activation Monitors | ICLR 2026. Fine-tuned evasion on a harmless concept (HTML) generalizes **zero-shot** to unseen deception and harmfulness monitors at 1% FPR. Refitting monitors on clean activations recovers held-out TPR only 0.040 -> 0.146. |
| 2605.27958 | Pressure-Testing Deception Probes in LLMs: Scaling, Robustness, and the Geometry of Deceptive Representations | Robustness and shortcut analysis. |
| 2609.03035 | You Can't Escape Your Activations: Evaluation Awareness and Multi-Agent Monitoring | Agents told their activations are watched. |
| 2603.23171 | Adaptively Robust LLM Monitoring via Activation Watermarking | The *defense* against adaptive probe evasion already exists. |
| 2610.20179 | Cross-Model In-Context Neurofeedback Reveals (Limited) Activation Control in LLMs | In-context activation control, the mechanism our attacker would use. |

The restricted-affordance question is answered, the fine-tuning variant is
answered, a defense has been proposed, and the mechanism has been studied.

**Verdict: withdraw. Do not start.**

## Running tally

| Candidate | Status |
|---|---|
| Coverage estimation for red-teaming | KILLED (2611.15835, 2607.21735, 2610.41244) |
| Noisy auditor in control game | KILLED (2409.07985 already does it; recon was wrong) |
| Probe evasion, restricted affordance | KILLED (2609.36490, 2512.11949) |
| Defense fingerprinting | DAMAGED (premise occupied; consequence open) |
| Lineage-diversity collusion | DAMAGED (crowded; reconciliation angle survives) |

Three killed, two damaged, in roughly 24 hours of checking. Cheap, and far
better than discovering it in April. But the pattern is now the finding.

## The pattern, and what it means

Every kill came from the same move: an idea of the form *"the field assumes X
and nobody has tested it"* turned out to have been tested, usually within the
last 6-12 months, often by a MATS scholar, a research sprint, or a lab's
safety team.

**That is because "find an untested load-bearing assumption and test it" is
currently the field's standard strategy, not a clever one.** Hundreds of people
run it continuously. Any gap visible in a literature snapshot is already being
closed by someone. A 5-month solo timeline is slower than the gap-closure rate
in these areas.

The verification loop is working. The **selection criterion** is what is wrong.

See `notes/strategy-reassessment.md`.
