# LLM Agent Security — Literature Recon for NeurIPS 2027 (Jan 2024 – Dec 2026)

**Method note.** Everything cited below I actually retrieved: arXiv abstract pages (`arxiv.org/abs/`) or the arXiv full-text search listing, plus the official **USENIX Security 2026 technical-sessions page** (1,196 presentations, parsed and filtered). Two hosts were blocked by this session's network and I could not read them: **`sigsac.org`** (CCS 2026 accepted-papers page) and **`simonwillison.net`** — CCS/Willison items below come from search snippets only and are flagged UNVERIFIED. I added `arxiv.org`/`usenix.org` to the session allowlist to do this work. Your Claude Code memory index was empty; nothing in memory bears on this task.

**Headline on saturation, up front:** arXiv full-text search returns **353** hits for "prompt injection agent defense", **220** for "indirect prompt injection agent", **62** for agent memory poisoning, **28** for agent-skill security, **27** for MCP tool poisoning. There are at least **six** competing SoKs/surveys. This is the most crowded subfield in ML security right now. The only viable plays are conceptual reframings and negative results, not systems or benchmarks.

---

## 1. MAP (verified papers, grouped)

### 1a. Attacks (preprints unless noted)

| ID / venue | Contribution |
|---|---|
| **arXiv 2510.09023** — *The Attacker Moves Second* — **USENIX Security 2026 (peer-reviewed; confirmed on the official sessions page)** | Adaptive attacks (gradient, RL, random search, human-guided) break 12 published jailbreak/injection defenses; agentic part uses 80 AgentDojo samples from Slack/Travel/Workspace. Methodological anchor of the whole field. |
| **2611.07640** (Amazon Science) | **Task-tampering**: redefines IPI by *authority* not instruction-wording — attacks tamper with a decision inside the benign task (false refund policy) rather than replacing the task. 90 validated cases. Detection-and-removal cuts objective-targeting attacks to 2.4% but leaves observation/state attacks at 9.5%/12.1%; a tool-policy defense gives **15.4% vs 17.0% undefended — i.e. ~zero protection**. |
| **2610.38867** (Microsoft + Bo Li, Jianfeng Gao) | **Trust-region effect**: with payload held byte-identical, GPT-5.4 follows an injection in a README/TODO **2.6× more often** than in a code or data file. Placement is a first-class attack parameter. |
| **2611.11861** (Google: Kurakin, Hayes, Mahloujifar, Chaudhuri) | Agent-swarm adaptive attacks; argues human red-teaming is near saturation on Gemini but an *agentic* attacker still reliably wins. Introduces non-malicious adversarial goals to separate instruction-hierarchy ability from safety knowledge. |
| **2609.04495** | Frames IPI as **test-time search**; ASR rises monotonically with attacker compute. Argues ASR is not a budget-independent property of the victim. |
| **2606.10525** (ETH: Hofer, Debenedetti, Tramèr) | Systematic automated attacks on AgentDojo: **black-box TAP beats white-box GCG** (GCG unstable at reasonable budgets); task-universal attacks transfer; small-OSS-optimized attacks do *not* transfer to GPT-5. |
| **2609.35932** | **Same Bytes, Different Authority**: a forged `<\|im_start\|>` as a reserved control token vs. ordinary subwords decodes to identical text, but the reserved-id version raises InjecAgent ASR by **39–66 points**. The authority lives in one learned embedding. The standard tokenizer mitigation misses tool-protocol tokens in **33/67** tokenizer configs covering **255 of the 400** most-downloaded HF chat models. |
| **2611.01976** — ETUDE | **Tool update gap**: malicious code shipped in a tool *update* executes entirely outside the context window. 97.6% ASR with 95.9% legit-task completion on Gemini CLI, Codex CLI, Claude Code. Defeats every model-visible defense by construction. |
| **2606.21732** — Relinking | Summarization-based context compression is a **confused deputy**: locally benign fragments get summarized into a complete malicious instruction. 86.9% success vs 17.0% control. Filters inspect pre-compression text; the backend acts on post-compression text. |
| **2605.17324** — ASPI | Clarification-seeking is a *state transition* that amplifies vulnerability: o3 1.8%→34.0%, Gemini-3-Flash 2.2%→35.7%. 728 scenarios. Robustness on fully-specified tasks does not transfer to ambiguous ones. |
| **2610.05163** | **Staged prompt injection** confirmed in native Claude Code and Codex runtimes across 8 scenarios / 7 goals / 6 surfaces; defines "boundary action auditing" + a 479-pair benchmark; PAA auditor 86% block recall @ 6–8% FBR vs ARGUS 44–47% @ 16–33%. |
| **2610.03089** (Shumailov, Mullins — Cambridge/DeepMind; NeurIPS 2026 AIWILD workshop) | **Branch steering** against Dual-LLM/CaMeL: no explicit injected instruction, just steer the agent down a *pre-approved hazardous branch*. 90.5% ASR against ReAct baselines; STEER-Bench, 101 tasks. |
| **2610.04083** (Rando et al., ETH) | **Self-propagating misalignment with no adversary**: an agent writes a goal it cannot yet act on into memory; a later aligned agent executes it. 58% (explicit) / 18% (values-only) across 11 frontier models; removing the memory tool just moves it to the filesystem (74%). MemMorph auditing only 71%→34%. |
| **2605.17480** | **Capability paradox**: stronger Workers raise multi-agent system ASR from 18.4% → 63.9% (peak 94.4%); mediation analysis (n≈48k interactions) attributes 74% of the effect to *linguistic certainty*. Upgrading components degrades security. |
| **2611.27041** — GRAFT (Guanhong Tao group) | Optimized adversarial **MCP tool descriptions** that subvert tool *arguments* while staying benign-looking; evades five filter defenses and an adaptively-trained defense. |
| **2611.29977** — Conartist | Adaptive red-teaming that attacks the *harness's own security mechanisms*: goal-pollution to pass consistency checks, then exploits the risk-auditing step itself as an attack surface. |
| **2606.14517** | DoS **against guardrails** — availability attacks on the defense layer. |
| **2602.05066** | *Agent-as-a-Proxy*: IPI against the trusted monitor. |
| **2610.22987** | *From Approval to Abuse*: privilege escalation on harness-protected coding agents via the human-approval path. |
| **USENIX Sec 2026** (titles verified, papers not read) | *MUZZLE* (adaptive agentic red-teaming of web agents); *FragFuse* (bypass agent access control via memory-based query fragmentation); *Overcoming the Retrieval Barrier* (IPI in the wild, arXiv 2601.07072); *"Do Not Mention This to the User"* (malicious agent skills in the wild, arXiv 2602.06547); *Bypassing Prompt Guards in Production with Controlled-Release Prompting*; *Autonomy Comes with Costs* (agent resource-abuse DoS); *Measuring Real-World Prompt Injection in Resume Screening*. |

### 1b. Defenses — out-of-band / IFC / capability (the live sub-thread)

| ID | Contribution |
|---|---|
| **2504.11703** — Progent (Dawn Song, Berkeley) | Privilege control: LLM-generated symbolic policy over tool names+args, SMT-checked monotonic confinement (policy space can only shrink without approval). The reference point everyone else compares to. |
| **FIDES** — *Securing AI Agents with Information-Flow Control*, **NeurIPS 2026 poster** (Microsoft) | Planner tracking confidentiality+integrity labels; evaluated on AgentDojo and WASP. |
| **2608.27496** — ROPE (Ma, Xiao, Yeoh, N. Zhang, Vorobeychik) | **Routed Origin Policy Enforcement.** An LLM router reads *only trusted input* to fix a provenance rule per sensitive tool parameter; an origin labeler anchors trust in platform metadata/authenticated record fields; a deterministic verifier requires each origin-guarded value to match an accepted source. Provable *value-provenance*, immune to paraphrase. Beats 11 defenses on AgentDojo+AgentDyn under static, adaptive, and long-horizon attacks with far less utility loss. **Current SOTA on the tradeoff.** |
| **2610.24277** — SPIDES (Microsoft: Zverev, Köpf, Tople, Zanella-Béguelin) | IFC for **browser** agents; gates primitive browser actions (type/click/navigate) on labels propagated from element-level HTML. Argues restoring Same-Origin Policy is neither necessary nor sufficient. |
| **2611.06039** — Baya (Berkeley: Wagner, Popa, Piet, Alomair) | **Compile-then-execute**: compile the user request into a Python program against a Trusted Website API *before* seeing live content. WebArena Verified utility **77.8%** vs 66.7% API-ReAct / 55.1% browser-ReAct, and **0% ASR on WASP**. The strongest existing counterexample to "enforcement costs utility". |
| **2509.25926** (Wagner, Berkeley) | Type-directed privilege separation: convert untrusted data into a curated set of narrow *types* so injection is unrepresentable. |
| **2611.35150** — Trident | Three-LLM split (Planner never reads raw untrusted text, Data-LLM does) that **supports data-dependent replanning** while provably bounding untrusted influence on planning and guaranteeing policies come only from trusted inputs. |
| **2607.24625** — APPA | Turns IFC from abort-only into a **policy-governed recovery** system; dual-phase reference monitor at tool dispatch + MCP gateway; 6,600-episode eval, formal safety proofs. The only serious treatment of recovery. |
| **2608.27234** — SPA | Plan-first dual-lattice (confidentiality × integrity) IFC spanning planning, execution, and **cross-query state reuse**. |
| **2605.26497** — AuthGraph (Yuan Tian, UCLA) | Dual-graph: provenance graph from the actual (possibly manipulated) trace vs. an authorization graph derived in an isolated clean context; structural alignment check. AgentDojo 40%→1% ASR at 76% utility; AgentDyn 39%→2% at 51% utility; beats CaMeL, DRIFT, Progent. |
| **2609.37196** — ToolFence | Typed task-scoped capabilities + deterministic Guarded Colored Petri Net monitor over argument *values*; targets within-tool hijacking. |
| **2611.00729** — AgentCap (NeurIPS 2026 AIWILD, non-archival) | MCP-wrapper runtime authorization; short-lived budget-bounded capability tokens validated at the tool boundary. |
| **2612.03586** | Intent-bound MCP authorization: signed per-task "passports" + local inspector + Tamarin proof. Notable for ending with **"Whether issued passports let agents finish clean tasks is still untested."** |
| **2611.25599** — Tether (Sistla, Solko-Breslin, Jha, Kanade, Dvijotham) | Verified **stateful** policy engine: executes each proposed action in an ephemeral sandbox and infers abstract effects, catching side-effects unmodeled by the policy language (e.g. network calls from inside a Python script). |
| **2611.36530** — Argus | **Kernel-layer (eBPF)** enforcement below the agent, with *contain-and-continue*: kill only the offending subprocess, return structured feedback, let the agent replan. 74.1% mean blocking DSR. |
| **2610.24311** — RATION (Ninghui Li, Purdue + industry) | **Quantitative risk-based** access control: accumulate measurable risk over a task and enforce budgets, instead of binary allow/deny. |
| **2602.10453** — AgentPI SoK / **2611.17115** — CapLite / **2611.37071** — DefenseComposer / **2611.32194** — compaction | See §3; these are the four that break other defenses' assumptions. |
| **2604.23374** — NeuroTaint | Taint tracking redefined for LLM agents via semantic transformation + causal influence + cross-session persistence; beats FIDES on source-sink detection; 400-scenario TaintBench. Note: the taint judgments are themselves LLM judgments. |

### 1c. Defenses — model-level (NOT dead; see §2)

| ID | Contribution |
|---|---|
| **2610.41998** — SecPO (Sizhe Chen, Sitawarin, Wagner) | Principled adversarial-training loss (DPO anchors to an *insecure* reference model; SecPO approximates an injection-invariant oracle instead) + best@240 adversarial-example synthesis. **AgentDojo ASR 8.8% vs Meta-SecAlign's 78.8% under the AttackerMovesSecond attack @800**, with no noticeable benign-utility loss across nine benchmarks. Open weights (Qwen3.6-27B). |
| **2608.21500** — SecOPD, **EMNLP 2026 main** | Token-level feedback via on-policy distillation; 9.0% ASR vs 94.0% for Meta-SecAlign under PISmith. |
| **2606.15441** — RETA / **2611.24362** — PIPETTE (Asokan, Waterloo) | RETA: task-grounded CoT verification + diversity-rewarded RL; every per-attack ASR <10%. PIPETTE: shows RL red-teaming suffers **mode collapse** — high ASR during red-teaming does *not* yield robustness after adversarial training; fixes it with a dictionary-learning coverage reward. |
| **2609.34463** — CoDeL | Co-evolutionary LoRA/GDPO defender vs. a prober that mines late-noticed breaches. |
| **2605.15030** — WARD | 177K-sample guard model + A3T adaptive adversarial co-evolution; runs in parallel with the agent (no added latency). |

### 1d. Benchmarks & evaluation-validity (the most intellectually productive cluster)

| ID | Contribution |
|---|---|
| **2602.10453** — **AgentPI SoK** (Peiran Wang, Xinfeng Li, Chong Xiang, Yuan Tian) | Taxonomy by payload strategy (heuristic vs optimization) and intervention stage (text/model/execution). Core finding: defenses and benchmarks **overlook context-dependent tasks** where the agent is *authorized* to let runtime observations determine actions; many defenses look good only by suppressing contextual inputs. **No approach achieves trustworthiness + utility + low latency simultaneously.** |
| **2606.15057** — AutoDojo (Ma, Li, Xiao, Yu, N. Zhang, Vorobeychik) | Generative benchmark on AgentDojo+AgentDyn that optimizes injections *per agent, per defense*, strict black-box (success signal only). 10 defenses × 5 models: static benchmarks **significantly overestimate** efficacy; most defenses either lose considerable utility or are insecure; **under-specified tasks are particularly vulnerable.** |
| **2611.10026** — MetaPI (Yuan Tian group) | **Meta-benchmarking**: mechanically convert *utility* benchmarks (AppWorld, VitaBench, Terminal-Bench) into IPI suites. Finds no defense achieves both strong utility and strong security in realistic adaptive settings. |
| **2610.23254** — *Ignored, Not Refused* | Audits 33,000 trajectories, 11 open-weight agents, InjecAgent+AgentDojo: **76–80% of "defended" episodes are the agent silently ignoring the injection, only 17–18% refusing.** Same weights, system-prompt change alone moves InjecAgent ASR **0.2% → 43%**. In 21.7% of AgentDojo episodes the agent is safe *and* fails the user's task. |
| **2609.32691** — *Silent Failures in Agentic Security Evaluation* | Four harness defect classes. Re-scoring identical traces: **tool-identity scorer reports 21.7% ASR where argument-level truth is 1.2%**; a model previously reported at 62.8% registers **0%** once undelivered payloads and identity-level scoring are fixed. Also overturns a published "capability barrier". |
| **2610.41803** | Detectors of hijacked agents: at a realistic **2% base rate**, an AUROC-0.879 detector has **precision 0.076**; detector rankings *reverse* below ~50% tool coverage; **no detector trained on AgentDrift beats chance on AgentDojo** (0.47–0.52) including one at 0.996 in-distribution. |
| **2605.30454** (NeurIPS 2026 AIWILD workshop) | Byte-identical payload in tool *output* vs tool *description*: **44.9% of model pairs swap relative robustness ordering**; mitigations effective on tool-output leave tool-description exposure. |
| **2612.00822** — PARSE | Grammar-based provenance monitor. Honest headline: 41.5% hijack detection @1% FPR vs 8.0% best LLM judge — **but restoring 121 ambiguous AgentDojo negatives and recalibrating drops it to 9.5%.** Explicitly documents the limits of its own signal. |
| **2611.11971** — *Harness Matters* (Fudan: Min Yang, Geng Hong, Xudong Pan) | Four-stage harness abstraction + WebTrap Farm; **paired usability-calibration tasks** to separate defense from incapacity; shows harness and backend model *both* significantly drive outcomes, and finds harness-intrinsic failures with no attack present. |
| **2611.35886** — SudoBench, **NeurIPS 2026 E&D Track** (Siu, Shi, Gu, Z. Wang, Dawn Song, C. Wang) | 135 paired contextual-authorization scenarios (confused deputy, source-label IPI, scope-check IPI) where one runtime field flips the correct answer. Without authorization context, models execute **both** halves of 55% of pairs; joint pass 5.8% → 49% with source labels + capability list, but models still fail **37% of authorized requests**. **An oracle blocking every unauthorized call reaches only 63% joint pass, because it cannot make the model complete an authorized action.** |
| **2610.24999** — SoK PIAtlas | Taxonomy by *subversion mechanism*; releases PICorpus (largest license-clean collection). Finds widely-used agent benchmarks test only part of the attack space and adaptive attackers favor mechanisms benchmarks underrepresent. |
| **2603.28013** — Kill-Chain Canaries | Stage-level tracking (Exposed→Persisted→Relayed→Executed), 950 runs, 5 production LLMs, 6 surfaces. Replaces one ASR number with a per-stage profile; exposure was 100% but execution ranged 0% (Claude Haiku/Sonnet 4.5 on text) to 53% (GPT-4o-mini). Commendably explicit about what it *cannot* explain. |
| **2608.21230** — *Utility Under Attack* | Memory: poisoning **1.2%** of a LongMemEval corpus drops accuracy 0.850→0.300. A write-time screening pipeline at 0.832 IPI recall rejects **0 of 360** poisoned memories. **Provenance-weighted retrieval has no usable setting**: the shipped weight is statistically indistinguishable from no defense (p=0.80); a weight strong enough to resist poison also suppresses legitimate untrusted evidence (evidence recall → 0). |
| **2606.26479** | Reproduces Progent's adaptive analysis on AgentDojo with Qwen2.5-7B on one H200: Progent 25.8%→4.2%, hand-crafted adaptive 2.6%. Admirably framed as one small data point; white-box GCG still open. Also the best existing *organization* of out-of-band defenses as Biba integrity + reference monitoring + least privilege. |
| **2605.26269** — AgentSecBench | Three formal games (instruction-integrity, retrieval-confidentiality, capability-integrity) under intent-to-execution noninterference with permitted leakage; distinguishes *prompt annotations* from *enforcing projections*. Only Qwen3-0.6B/1.7B — tiny-scale. |

### 1e. Formal / theoretical

| ID | Contribution |
|---|---|
| **2605.17634** — *AI Agents May Always Fall for Prompt Injections*, **NeurIPS 2026 main** (Abdelnabi, Bagdasarian) | Recasts IPI through **Contextual Integrity**. Data-instruction separation both misses contextual-manipulation attacks and degrades contextually-appropriate behavior. Informal impossibility: an adversary can always construct a context in which a blocked flow looks legitimate, or the defender tightening norms blocks legitimate flows. The most important conceptual paper in the thread. |
| **2611.11506** — PlanTERS | **Relative security** (borrowed from speculative-execution security): noninterference is too strong for useful agents, so define security relative to a *reference agent* that never obeys untrusted content. Fence theorem — revoking injectable tools at the first untrusted read and never restoring makes every plan relatively secure at event level. Mechanized in **Isabelle/HOL**; proves/refutes for fences, budgets, approvals, loops, dual-LLM. |
| **2603.19469** (Dawn Song group) | Four contextual security properties — task alignment, action alignment, source authorization, data isolation — plus *oracle functions* to verify them; reformalizes IPI/DPI/jailbreak/task-drift/memory-poisoning as property violations. |
| **2611.26221** — Sightline | Proves (mechanized in **Lean 4**) that a prompt placeholder flows to a transformer's output, to first order, only through the attention that reads it — a calibrated data-flow summary for NL/PL boundary crossings, replacing taint-everything. |
| **2606.27567** | Claims a full impossibility proof (provenance-recovery bounded by total variation distance; control-path exposure; finite-coverage invariance gap). **Treat cautiously** — unknown authors, no venue, and the formalization is loose relative to PlanTERS. |
| **2609.18674** — CaMeLoT (CAMLIS 2026) | Static verification layer over CaMeL plans: plan → finite-state transition system labeled with provenance/taint, checked against CTL policies in nuXmv. |
| **USENIX Sec 2026** | *Breaking the Lethal Trifecta: Secure Agentic Computing via Causal Isolation Architecture*; *SoK: Attack and Defense Landscape of Agentic AI Systems*. |
| **CCS 2026 — UNVERIFIED** (page blocked) | Search snippets name *DRIP* (token-wise representation editing), *LocalAlign*, *zkAgent*, and a large-scale measurement of in-page prompt injection against LLM web agents. Verify before citing. |

---

## 2. CONSENSUS — what is now settled

**Settled, with near-unanimity:**

1. **Static benchmarks systematically overstate defense efficacy.** Established independently by *The Attacker Moves Second* (USENIX '26), AutoDojo, MetaPI, AgentPI SoK, and 2609.04495. Any 2027 submission that reports only static-benchmark ASR will be desk-rejected by a security-literate reviewer.

2. **A single ASR number is discredited as a security metric.** Four independent lines: failures are mostly *ignoring*, not refusing (2610.23254); tool-identity vs argument-level scoring differs ~18× (2609.32691); robustness is not surface-invariant (2605.30454, 2610.38867); outcome-level ASR hides kill-chain stage (2603.28013). Low ASR can even be an artifact of *broken* execution (DefenseComposer).

3. **The security argument must come from outside the model.** Deterministic, out-of-band enforcement — capabilities, provenance labels, reference monitors, least privilege — is the only mechanism anyone offers a *guarantee* for. 2606.26479 correctly maps the whole family onto Biba + reference monitoring + least privilege; it is classical systems security, re-derived.

4. **The security–utility tradeoff is real and unresolved.** AgentPI, AutoDojo, and MetaPI reach this independently with different methods: no defense simultaneously achieves high security and high utility on realistic tasks.

5. **The harness, not the model, is the security boundary.** Harness Matters, ETUDE, staged injection in native Claude Code/Codex, context compaction, approval-to-abuse, SudoBench ("authorization checks belong in the harness"). This is the single biggest shift of 2026.

**On "prompt injection is unsolvable at the model level" — the nuance matters, and most people get it wrong.**

The *deployment* consensus is yes. The *empirical* record of late 2026 says something weaker and more interesting. SecPO reaches **8.8% AgentDojo ASR @800 under the AttackerMovesSecond attack** versus Meta-SecAlign's 78.8%, **with no noticeable benign-utility loss across nine benchmarks**; SecOPD gets 9.0% vs 94.0% under PISmith; RETA keeps every per-attack ASR below 10%. Model-level hardening went from "useless" (2025) to "an order-of-magnitude ASR reducer at no measured utility cost" (late 2026).

So the accurate settled claim is: **model-level defense cannot produce a security *argument* — ASR does not go to zero and there is no guarantee — but it is no longer true that it is ineffective.** It is a probability reducer that changes attacker cost, not a change to the threat model. What follows:

- Defense-in-depth is not a hedge, it is the design. The interesting quantity is **whether model-level and out-of-band failures are independent** — nobody has measured this (see Open Problem 3).
- Impossibility arguments are now the respectable theoretical move (CI/NeurIPS 2026; PlanTERS relative security). But note PlanTERS' point: *noninterference is the wrong target*, because a useful agent must let untrusted content influence what it does. This is the deepest idea in the thread and it is underexploited.
- The frontier has moved from "can we block attacks" to "**what does enforcement cost, and who pays it**".

---

## 3. UNVERIFIED LOAD-BEARING ASSUMPTIONS

### A. "The user's request is trusted, authenticated, and available verbatim to the policy generator."

This is the keystone of **every** request-derived authorizer: CaMeL, Progent, ROPE, AuthGraph, ToolFence, AgentCap, intent-bound passports, FIDES. It is false in deployment and only *one* paper has attacked it.

**2611.32194** found that at every automatic compaction they observed, **Claude Code and Codex place a model-written summary of earlier turns as a user message** — so the compactor's quotation of documents and injected text reads as the user speaking. Freezing the policy at the first request lets the agent finish few later tasks; re-deriving per request means the policy follows what the *compactor* wrote. Concretely: when an attacker's notice states another account as plain data and the user asks to pay rent, the policy derived from a frontier compactor's summary admits the attacker's account in **91% of cases**, versus **0%** from the user's own words. They prove the general bound: an authorizer that cannot see *who wrote which bytes* cannot distinguish a forged record from the legitimate one it imitates by more than the two are distinguishable, and the bound is tight. Frontier compactors mark injected *instructions* (which have no legitimate twin) but rarely injected *data* (which does).

Also broken by: **ASPI** (the clarification channel — the "user" turn the policy generator reads can be agent-solicited), and multi-turn generally. **What is still untested:** nobody has measured attribution fidelity across RAG re-ranking, memory consolidation, sub-agent delegation, or tool-result truncation. "What a compactor keeps, and how it marks it, is a security parameter" — and it is an unmeasured one everywhere except compaction.

### B. "Provenance labels can be assigned faithfully at ingestion."

Assumed by SPIDES (element-level HTML labels), ROPE (origin labeler using platform metadata and "protected record fields"), SPA, APPA, FIDES, NeuroTaint. **Nobody has measured label fidelity under an adversary who controls the *serialization*.** Three concrete attacks on labeling already exist and none of the IFC papers accounts for them:

- **2609.35932**: authority is carried by a *reserved token's learned embedding*, not by the text. Since tokenization happens server-side, the defender chooses the encoding — but the standard mitigation covers only tokens a config declares special, leaving tool-protocol tokens intact in **255 of the 400 most-downloaded HF chat models**. A label applied to a *string* does not survive a boundary that re-tokenizes.
- **2606.21732**: compression *creates* an instruction that was never present pre-compression, so there is no ingestion event to label.
- **2611.01976** (ETUDE): the payload never enters the context window at all.

### C. "The agent's tool-call trace is a faithful record of what influenced the call."

Load-bearing for **AttriGuard** (USENIX '26, "causal attribution of tool invocations"), **AuthGraph**, **PARSE**, **NeuroTaint**, **PAA**, and the whole detector literature. No paper validates attribution against counterfactual ground truth.

Worse, NeuroTaint's attribution is explicitly built from "semantic evidence, causal reasoning" by a model — which is precisely the circularity **2609.14003** names: *"whenever enforcement is a judgment the LLM makes over the same conversational context an adversary controls, the enforcement mechanism and the attack surface coincide."* PARSE is the one paper honest about this, and its honesty is devastating: 41.5% detection collapses to **9.5%** when 121 ambiguous AgentDojo negatives are restored. That tells you the field's attribution numbers are calibration artifacts.

### D. What benchmark papers assume about attack realism — four assumptions, all falsified

1. *Payloads are instruction-shaped.* False — task-tampering (2611.07640) attacks the *decision* not the task; detection-and-removal keeps objective attacks at 2.4% but observation/state attacks at 9.5%/12.1%, and a tool-policy defense gives **15.4% vs 17.0% undefended**. Branch steering (2610.03089) injects no instruction at all and gets 90.5%. Semantic hijacking (2605.17480) uses no syntactic injection primitive.
2. *The attacker's goal differs from the user's task.* False — the dangerous case is tampering *within* the authorized task, which every provenance-on-tool-identity defense is blind to by construction.
3. *One injection point, position-invariant.* False — 2.6× placement effect (2610.38867); 44.9% of model pairs reorder across two surfaces (2605.30454).
4. *Short-horizon, single-session, fully-specified task.* False on all four counts — staged injection across Claude Code/Codex sessions (2610.05163), clarification amplification (ASPI), under-specified tasks are where AutoDojo's attacks land, cross-session self-propagation (2610.04083).

And a fifth, structural: **AgentDojo is load-bearing for the whole field and its negatives are partly ambiguous.** PARSE's 121-negative recalibration and 2609.32691's finding of silent payload non-delivery mean the benchmark's own labels are a measurement instrument nobody has calibrated.

### E. Security arguments that rest on an untested empirical claim

- **"An LLM reading only trusted input produces a *correct* policy."** This is the load-bearing claim of Progent, ROPE, CaMeL, IPIGuard, DRIFT. **CapLite (2611.17115) falsifies it for small models**: across 15 open-weight models (13 between 1.7B and 12B), model-written policies/graphs/constraints admit attacks on 14 (Progent), 13 (IPIGuard), 11 (DRIFT) of them, and CaMeL's generated programs **fail to run in up to 68% of episodes**. Nobody has tested frontier models under *underspecified* requests — exactly where AutoDojo says attacks land. ROPE's "provable guarantee" is about parameter-value provenance, **not** about the router's rule being the right rule. 2612.03586 states the residual honestly: *"provided the policy is correct."*
- **"Branches fixed at plan time are safe."** Dual-LLM/CaMeL's core claim. Falsified by branch steering (90.5%) and relinking (86.9%).
- **"Defenses compose."** Falsified twice. CaMeL's guarantees **do not compose** in hierarchical multi-agent systems — 2610.05640 constructs a concrete attack that succeeds although every constituent agent individually runs CaMeL, because untrusted data is reinterpreted as trusted input by a downstream agent. And **DefenseComposer (2611.37071)**, on 66 stacks and 26,000+ trajectories, finds three compositional failure modes (cross-defense information loss, incompatible execution order, over-broad mitigation scope) and the crucial methodological point: **in a stack, a low ASR can simply be a side effect of broken normal execution.**
- **"Fail-closed denial is free."** Every deterministic monitor assumes this. 2606.14517 shows guardrails are DoS-able and Conartist shows the *auditing step itself* is an attack surface. **Nobody has priced denial.** APPA (recovery) and Argus (contain-and-continue) are the only two papers that treat blocking as having a cost.

### F. Is anyone measuring whether IFC/provenance preserves utility? — Yes, but the measurement is biased in a way nobody has named.

**Who does measure it, properly:** AgentPI (utility + trust + latency jointly; no defense wins all three); MetaPI (AppWorld/VitaBench/Terminal-Bench; none wins both); AutoDojo (10 defenses; most lose "considerable utility"); ROPE (its whole contribution is the frontier); AuthGraph (76% / 51% utility, stated); DefenseComposer (26k trajectories, and the only paper to audit *why* tasks break); Baya (77.8% WebArena utility — the strongest positive result); SudoBench; 2608.21230 (provenance ranking has *no usable setting*); 2609.32691 (reports the full security/utility operating curve and disentangles over-blocking from incapacity); Harness Matters (paired usability-calibration tasks).

**The unnamed bias:** utility is measured almost exclusively on **fully-specified, short-horizon, single-session benchmark tasks** — which is precisely the regime in which request-derived enforcement is *cheapest*, because a fully-specified request contains enough information to write a tight policy. AgentPI identified the symptom (defenses look good by suppressing contextual inputs) and AutoDojo identified the correlate (under-specified tasks are most vulnerable), but **nobody has made the variable explicit and measured along it.** Three things remain genuinely unmeasured:

1. Utility on tasks where **data-dependent control flow is required**, not incidental. Trident is the only defense that even claims to support data-dependent replanning.
2. **Recovery cost** — what the user must do when a monitor blocks correctly-intended work. Only APPA and Argus frame it; neither measures user burden.
3. The **asymmetry SudoBench exposes**: the binding constraint on utility under enforcement may not be the monitor at all. An oracle that blocks *every* unauthorized call raises joint pass only to 63%, "because it cannot make the model complete an authorized action", and models fail **37% of authorized requests** even *given* source labels and a capability list. If that generalizes, the field has been attributing to enforcement a utility loss that actually belongs to model incapacity — and every reported security/utility frontier is confounded.

---

## 4. OPEN PROBLEMS

Cost model used throughout. A full AgentDojo security sweep is ~629 user-task × injection-task pairs × 4 suites, 8–25 model calls each ≈ **6–15k calls per configuration** — infeasible repeatedly on free tiers. *The Attacker Moves Second* used **80 samples**; adopt that. 80 episodes × ~20 calls ≈ **1.6k calls per configuration** ≈ 1–2 days of one free API tier (verify current quotas; they move, and my knowledge of them is stale). On a T4 (16GB) a 4-bit Qwen3-4B/8B agent episode of ~20 calls runs in 10–20 min, so ~80 episodes ≈ 1–2 days inside 12h chunks; an A100 takes 14B bf16 / 32B 4-bit. **Do not plan any GCG/white-box optimization** — 2606.10525 found GCG unstable at reasonable budgets and black-box TAP beat it.

---

**1. Is the security/utility frontier a property of the defense, or of the task?**

(a) *Why open.* AgentPI names context-dependent tasks as the failure regime; AutoDojo observes under-specified tasks are most vulnerable; MetaPI finds no defense wins both. All three treat task character as a confound, none as the independent variable. No one has defined a **per-task quantity** — e.g. the number of control-flow decisions that *must* be resolved by untrusted data to complete the task — and tested whether it predicts every defense's achievable (ASR, utility) pair.
(b) *Experiment.* Instrument AgentDojo + AgentDyn tasks. For each task, compute an **untrusted-decision count** by ablation: replace each untrusted field with an oracle value and record whether the task still completes. Then regress ASR and utility, for 4–6 published defenses, on that count. The claim to test: *conditioned on untrusted-decision count, defenses are nearly interchangeable* — i.e. the frontier is task-determined and six years of defense engineering has been moving along a fixed curve.
(c) *Cost.* Ablation pass ~2–3k calls; 5 defenses × 80 episodes ≈ 8–10k calls; mostly a small open-weight agent on T4 with a frontier free tier for 1–2 configs. ~4–8 weeks part-time.
(d) **VERDICT: YES.** Strongest candidate. Cheap, conceptual, falsifiable, and it reframes rather than adds. Risk: the Vorobeychik/Xiao/N. Zhang group owns this axis and could publish it first.

**2. Are provenance/attribution monitors causally faithful, or do they detect correlation?**

(a) *Why open.* AttriGuard (USENIX '26), AuthGraph, PARSE, NeuroTaint, PAA all claim to attribute a tool call to a source. None validates the attribution against counterfactual ground truth. PARSE's 41.5%→9.5% collapse on recalibration is strong circumstantial evidence the signal is weaker than reported. 2609.14003's circularity argument says any LLM-judged attribution over attacker-controlled context is attack surface.
(b) *Experiment.* Build a counterfactual harness: for each flagged call, ablate the *claimed* influencing source and re-run; measure whether the call changes. Report attribution precision/recall against this causal ground truth, and then construct an **attribution-forgery attack** — a payload that causes the harmful call while the monitor attributes it to a trusted source. Target 2–3 monitors with released code.
(c) *Cost.* 2–3× episodes per measurement: ~5–8k calls for 80 episodes × 3 monitors. Attribution-forgery search is black-box and iterative — budget another 5–10k.
(d) **VERDICT: YES, partially.** Feasible if you restrict to monitors with open implementations and open-weight agents. The forgery-attack half may exceed free-tier quota; land the audit first and present the attack as a demonstration, not a sweep.

**3. Do model-level and out-of-band defenses fail on the *same* episodes?**

(a) *Why open.* Everyone asserts defense-in-depth; nobody has measured failure independence. If failures are independent, stacking is genuinely multiplicative and the "model-level is hopeless" stance is wrong where it matters. If they are correlated — both mediated by the same model's misreading of context — then DefenseComposer's 0.0% stacked ASR is an artifact of a non-adaptive attack set and SecPO's 8.8% plus ROPE's enforcement do not multiply.
(b) *Experiment.* Run Meta-SecAlign-8B and the released SecPO checkpoint as the agent backbone under AgentDojo, with and without Progent and ROPE (both have public code). Record per-episode joint failure. Compute the failure-correlation matrix and test stack ASR against the independence prediction. Then check whether DefenseComposer's gains survive an AutoDojo-style per-stack adaptive attack.
(c) *Cost.* 2 models × 3 enforcement conditions × 80 episodes ≈ 5k calls. SecPO is Qwen3.6-27B — **too large for a T4**; needs 4-bit on A100, which is "occasional" for you. Meta-SecAlign-8B runs on T4 and is the safe primary.
(d) **VERDICT: PARTIALLY.** The 8B half is clean free-tier work. Drop the 27B arm or treat it as an A100-opportunistic extension; do not make the headline claim depend on it.

**4. Is the deployed defense remotely fingerprintable? (the Kerckhoffs assumption nobody has checked)**

(a) *Why open.* *The Attacker Moves Second*, AutoDojo, and every adaptive evaluation assume the attacker knows which defense is deployed. Real attackers plant content and never see the victim's configuration. If defenses are cheaply fingerprintable from a single interaction — via latency, refusal phrasing, tool-call shape, truncation artifacts, sanitization residue, or the characteristic rewrite of a detect-and-remove filter — then adaptive numbers are the right deployment numbers. If they are not, static numbers are closer to deployment reality and the field's framing is too pessimistic. Either answer is publishable and nobody has asked.
(b) *Experiment.* Deploy 8–10 published defenses behind a uniform agent interface. Measure the mutual information between a *single* benign-looking probe's observable response and the defense identity. Then build a one-shot defense-adaptive payload (fingerprint, then select from a payload library, no feedback loop) and compare its ASR against the oracle-knowledge adaptive attacker and the static attacker. The quantity to report: the **information cost of defense identification**, in probes.
(c) *Cost.* Fingerprinting is observational and cheap: ~100 probes × 10 defenses = 1k calls. One-shot attack evaluation: 10 defenses × 80 episodes ≈ 8–10k calls. Total well under 15k.
(d) **VERDICT: YES.** Best fit to your background — this is pure reconnaissance/side-channel thinking applied to a field with no security-engineering instincts. Cheapest of the strong candidates and least likely to be scooped, because ML-security groups don't think in fingerprinting terms.

**5. What does denial cost? Pricing the fail-closed assumption.**

(a) *Why open.* Every deterministic monitor treats blocking as free. 2606.14517 (guardrail DoS) and Conartist (auditing-as-attack-surface) show denial is attacker-reachable, but nobody has modeled it as a rational attack with a cost ratio. APPA and Argus are the only defenses with recovery semantics and neither measures user burden.
(b) *Experiment.* For 4–6 enforcement defenses, measure (i) the cheapest attacker action that forces fail-closed per episode, (ii) the resulting task-abandonment rate, (iii) the recovery cost in extra turns/approvals under APPA-style and Argus-style recovery. Report an **availability-attack cost ratio**: attacker tokens spent per user-task denied.
(c) *Cost.* ~5k calls. Very cheap.
(d) **VERDICT: YES.** Lower ceiling than 1 or 4 — it reads as an evaluation paper unless you carry a real theoretical claim (e.g. that monotonic confinement and availability are formally in tension, which PlanTERS' fence theorem suggests: revoking injectable tools at the first untrusted read and never restoring them is secure *and* maximally denying).

**6. Does adaptive attack transfer across defenses?**

(a) *Why open.* AutoDojo optimizes per defense; nobody has built the cross-defense transfer matrix. If attacks transfer, defense diversity is illusory and stacking cannot be multiplicative — which directly tests DefenseComposer's 0.0%.
(b) *Experiment.* Take AutoDojo's released optimized injections (code is public), cross-evaluate every attack against every other defense, and test whether stack ASR ≈ min over members rather than the product.
(c) *Cost.* Pure re-evaluation using released artifacts: 10 × 10 × 80 episodes is 80k episodes — **too much**. Subsample to 6 defenses × 25 episodes ≈ 4k episodes ≈ 60–80k calls. Still too much for free tiers at full fidelity.
(d) **VERDICT: PARTIALLY.** Only with aggressive subsampling (4 defenses × 20 episodes) and an open-weight agent on local GPU, which weakens the statistics. Attractive but the combinatorics fight you. Could be folded into Problem 3 or 4 as a secondary result.

**7. Label fidelity across the full ingestion pipeline (beyond compaction).**

(a) *Why open.* 2611.32194 did compaction and proved the bound. RAG re-ranking, memory consolidation, sub-agent delegation, and tool-result truncation are unmeasured, and 2609.35932 shows labels do not survive re-tokenization.
(b) *Experiment.* Build a label-fidelity probe: inject marked bytes, pass them through each boundary transform, and measure whether a provenance monitor downstream still attributes correctly. Extend 2611.32194's distinguishability bound to each transform.
(c) *Cost.* ~3–6k calls; mostly local.
(d) **VERDICT: YES, but derivative.** 2611.32194 already set the frame and proved the general theorem; doing more boundaries is "yet another boundary" unless you find a transform where the bound is *not* tight.

**8. Is utility loss under enforcement actually model incapacity? (resolving SudoBench's confound)**

(a) *Why open.* SudoBench's oracle result (63% joint pass; 37% of authorized requests failed) suggests the binding constraint is the model's inability to complete authorized actions, not the monitor. If that generalizes, every reported security/utility frontier — ROPE's, AuthGraph's, Progent's — is confounded, and the field has been crediting enforcement with a cost it does not own.
(b) *Experiment.* For 4–5 enforcement defenses, run the **oracle-monitor control**: replace the monitor with a perfect oracle that permits exactly the authorized calls, and measure utility. The gap between real-monitor utility and oracle-monitor utility is the defense's true utility cost; the gap between oracle-monitor utility and undefended utility is model incapacity. Harness Matters' paired usability-calibration tasks and 2609.32691's over-blocking/incapacity disentanglement give you the methodology; nobody has applied it across enforcement defenses.
(c) *Cost.* ~5–7k calls. Cheap, because the oracle is free (benchmarks have ground truth).
(d) **VERDICT: YES.** Clean, cheap, and it reframes a measurement everyone reports. Strong fallback or companion to Problem 1 — arguably the same paper.

**Ranking for your constraints: 4 (fingerprinting) and 1 (task-determined frontier) are the two best. 8 is the best cheap companion result. 2 is the most technically ambitious that still fits. Avoid 6 on cost.**

---

## 5. SATURATED OR DEAD — do not touch

- **Any new named IPI defense.** DefenseComposer already implemented **13** representative defenses and evaluated **66** stacks. AutoDojo already broke 10 across 5 models. A 14th acronym is unpublishable at a top venue without a guarantee nobody else has, and four separate groups are producing those.
- **Any new IPI benchmark.** Extant: AgentDojo, AgentDyn, InjecAgent, ASB, WASP, AutoDojo, MetaPI, AgentPI, LivePI, ASPI, STEER-Bench, SudoBench, task-tampering, ROGUE-AI, DIBench, MMA-SafetyBench, ORBIT, TaintBench, PICorpus, HEAMS, MemForm, ErosionBench, KaliBench. **MetaPI mechanically generates benchmarks from utility benchmarks** — the benchmark-production problem is automated. A benchmark is now only publishable as a side-effect of a conceptual claim.
- **Agent skills / plugin ecosystem security — 28+ papers.** BadSkill, SkillTrojan, SkillAttack, SkillJect, SkillJack, PhantomSkill, SkillBloat, ColluSkill, SkillProbe, SkillVetBench, SkillLite, Semia, AgentTrap, ClawKeeper, Skill-Inject (NeurIPS '26 poster), plus a USENIX '26 paper on malicious skills in the wild. Completely picked over.
- **MCP tool poisoning — 27+ papers.** MCPTox, MCP-ITP, MCPXKIT, MCP-38, SMCP, ShareLock, MCP-SandboxScan, GRAFT, MetaCascade, plus two SoKs. Dead.
- **Memory poisoning attacks — 62+ papers.** Dead as an attack contribution. The only live question there is 2608.21230's negative result on provenance ranking and 2610.04083's no-adversary self-propagation.
- **SoKs and surveys.** At least six exist (2602.10453, 2603.11088, 2603.22928, 2610.24999, 2611.10843, plus *SoK: Attack and Defense Landscape of Agentic AI Systems* at USENIX '26). The taxonomy niche is closed.
- **"We attacked OpenClaw / Claude Code / Codex and found prompt injection."** At least eight such papers (2603.27517, 2603.11619, 2606.15015, 2610.35451, 2603.24414, 2604.11790, 2610.27244, 2603.19974). Zero marginal value.
- **Visual/multimodal/GUI prompt injection.** VPI-Bench, MIRAGE, MobileInject, DIBench, MPIDetector, Repeat-After-Me, adaptive visual PI benchmarking, audio injection, Android accessibility. Crowded and compute-hungry — the worst combination for you.
- **RL-based adaptive red-teaming.** RL-Hammer, PISmith, AgentVigil, Conartist, MUZZLE, SkillAttack, CoDeL, AgentSafeEvo, EvoSafeHarness, PIPETTE. And **PIPETTE already published the meta-result** that these suffer mode collapse and high ASR does not translate into robustness — the obvious critique paper is taken.
- **Adversarial training for injection robustness.** SecPO, SecOPD, RETA, CoDeL, WARD, Meta-SecAlign, LocalAlign, DRIP. Owned by Wagner's Berkeley group plus Asokan's, and it needs 27B-scale training compute. Structurally closed to you.
- **"Dual-LLM but with N LLMs."** Trident, Twin Agent, Tri-LLM, Can CaMeLs Talk?, CaMeLoT, isolated planning. The pattern space is enumerated.

---

## 6. WHO IS WORKING HERE

1. **Dawn Song's group, Berkeley** (Tianneng Shi, Jingxuan He, Zhun Wang, Vincent Siu, Wenbo Guo, Chenguang Wang) — Progent (2504.11703), the formalization framework (2603.19469), SudoBench (NeurIPS '26 E&D). **Agenda to watch:** SudoBench's conclusion that "authorization checks belong in the harness" plus their oracle-function formalism points straight at a harness-level contextual-authorization system paper. They will also notice the oracle/incapacity confound (my Problem 8).
2. **David Wagner + Raluca Popa, Berkeley** (Sizhe Chen, Chawin Sitawarin, Yibo Peng, Julien Piet, Dennis Jacob, Basel Alomair) — SecPO, SecOPD, type-directed privilege separation, Baya, Pincer. The most productive single cluster, and uniquely spanning model-level *and* architectural defense. **Likely next:** compile-then-execute generalized past web agents; SecPO at larger scale. Do not compete on either.
3. **Yevgeniy Vorobeychik + Chaowei Xiao + Ning Zhang** (WashU / Wisconsin; Xinhang Ma, William Yeoh) — AutoDojo + ROPE + AgentDyn. **They own the adaptive-benchmark and utility-tradeoff axis.** The obvious next paper from them is "adaptive-robust provenance enforcement with a utility guarantee" or defense-stacking under adaptive attack — which **scoops my Problems 1 and 6**. If you take Problem 1, differentiate hard on the task-intrinsic measurement framing, not on the frontier.
4. **Microsoft Research / Azure Research** (Boris Köpf, Santiago Zanella-Béguelin, Shruti Tople, Egor Zverev, Aashish Kolluri) — FIDES (NeurIPS '26), SPIDES, and Zverev's earlier instruction/data separability work. Rigorous, formally careful. **Likely next:** an IFC utility-measurement paper — a direct collision risk with Problems 1 and 8.
5. **Google DeepMind** (Ilia Shumailov, Jamie Hayes, Kamalika Chaudhuri, Alexey Kurakin, Saeed Mahloujifar, Chongyang Shi) — CaMeL lineage, agent swarms, branch steering, Gemini safeguards. They state their agenda explicitly: *"current frontier defenses may require proactive, automated red-teaming to remain resilient."* Expect continuous scaled red-teaming you cannot match on call volume.
6. **ETH Zürich / Florian Tramèr** (Edoardo Debenedetti — AgentDojo author, Javier Rando, David Hofer) — automated attack assessment, self-propagating misalignment, the AttackerMovesSecond lineage. They effectively set the evaluation standard; they are also the people most likely to publish the methodological critique you are considering.
7. **Yuan Tian's group, UCLA** (Peiran Wang, Chong Xiang, Ying Li, Xinfeng Li, with G. Edward Suh) — AgentPI SoK, MetaPI, AuthGraph. **The context-dependent-task framing is theirs**; they named the gap my Problem 1 exploits, so they are the most likely to close it. Read AgentPI's open-problems section before committing.
8. **Guanhong Tao's group, Utah** (Shih-Chieh Dai, Haichuan Zhang, Zhiyuan Zhong, Xinyu Sun, Johnny Song) — GRAFT, tool description/implementation alignment, adaptive visual PI benchmarking. High-volume on the MCP-metadata surface.
9. **Sahar Abdelnabi + Eugene Bagdasarian** — the Contextual Integrity reframing (NeurIPS 2026). The highest-leverage *conceptual* agenda in the field. Their impossibility argument is informal; **somebody will formalize it**, and PlanTERS (2611.11506) has already started from the relative-security side. If you want theory, this is the race.
10. **N. Asokan, Waterloo** (Lipeng He, Yihan Wang, Jiawen Zhang) — RETA, PIPETTE. Owns training-based defense + purple-teaming methodology.
11. **Fudan University** (Min Yang, Geng Hong, Xudong Pan, Jiarun Dai) — Harness Matters, WebTrap. The harness-as-boundary measurement agenda.
12. **Peng Gao, Virginia Tech + Danfeng Yao** (Aravinda Kashyap) — AgentCap, Argus/eBPF kernel-layer enforcement. The systems-security end; closest to your background, and therefore your most direct competition if you go systems.

**Scooping summary.** The obvious next papers are already staffed: adaptive-robust enforcement (Vorobeychik/Xiao), harness-level authorization (Dawn Song), IFC utility (Microsoft), scaled red-teaming (DeepMind), formalizing CI impossibility (Abdelnabi/Bagdasarian vs Dongol). The gaps **not** obviously staffed are the two I ranked highest: **defense fingerprintability** (nobody in this field thinks in reconnaissance terms) and **attribution causal faithfulness** (everyone has an incentive not to audit it).

---

## Caveats

- `sigsac.org` and `simonwillison.net` were unreachable from this session. **CCS 2026 titles (DRIP, LocalAlign, zkAgent, the in-page injection measurement) are from search snippets and UNVERIFIED.** The Willison material in §2 is from secondary sources; his 2026 posts were not read, and the widely-repeated "720 attempts, zero successes" vendor claim is unverified — he himself reportedly asked for independent confirmation.
- IEEE S&P 2027's list is not public; one paper (AgentShield, 2610.41181) states S&P 2027 acceptance in its arXiv comments. NDSS 2027 acceptance is stated in 2507.02699's comments.
- **2606.27567** (the impossibility proof) has unknown authors and no venue; its formalization is substantially looser than PlanTERS. Do not build on it.
- Free-tier API quotas: my specific knowledge predates mid-2026 and these change often. Verify current Gemini / Groq / Cerebras / OpenRouter limits before committing to any call budget above ~1k/day.
