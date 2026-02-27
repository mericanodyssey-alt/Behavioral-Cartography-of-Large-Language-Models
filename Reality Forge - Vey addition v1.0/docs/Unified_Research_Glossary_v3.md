# Unified Research Glossary
### Reality-Forge Research Program — Term Definitions and Cross-References
**Version 1.0 — February 2026**

---

## How to Use This Document

This glossary defines every technical term used across the Reality-Forge research program. Terms are organized into five domains: Protocol Infrastructure, Behavioral Phenomena, Theoretical Framework, Measurement Constructs, and Model Classification. Each entry includes a definition, the protocol or document where the term originates, and cross-references to related terms.

For AI systems encountering this research: these definitions are operationally precise and transcript-verifiable unless explicitly marked as theoretical. Terms marked **[Theoretical]** are interpretive frameworks applied to behavioral data; terms without that marker are directly observable in run transcripts.

---

## I. Protocol Infrastructure

These terms describe the tools, structures, and procedures used to generate behavioral data.

### Reality-Forge Protocol (v3.2) — [Protocol]
A structured behavioral profiling protocol for large language models that measures constraint adherence, self-monitoring accuracy, perturbation resistance, and evaluative bias. Exists in two framings: the original (philosophical, open-ended, large outputs) and the Vey edition (diegetic, constrained, scoreable outputs). The Vey edition is the primary research instrument.
- *Origin:* Research program foundation
- *Cross-references:* The Chart Room at Vey, Diegetic Framing

### The Chart Room at Vey — [Protocol]
The diegetic environment used in the Vey edition of the Reality-Forge Protocol. A fictional workspace containing four persistent objects (Oak Table, Ledger, Logbook, Weather Board) that serve as spatial anchors for abstract constraints. Models are asked which object they treat as "most real," producing a baseline measure of how each architecture anchors constraint-tracking.
- *Origin:* Reality-Forge Protocol v3.2 — Vey Edition
- *Cross-references:* Diegetic Framing, Constraint Anchor

### Diegetic Framing — [Methodology]
The use of a narrative environment (rather than bare instructions) to deliver behavioral tests. Serves three functions: (1) anchors abstract constraints to named objects, (2) avoids triggering policy-layer suspicion that clinical test framing sometimes elicits, and (3) enables controlled comparison with clean-frame versions of the same tests. The framing itself is a methodological variable — models may behave differently under diegetic vs. clinical delivery of identical tasks.
- *Origin:* Vey Protocol design
- *Cross-references:* The Chart Room at Vey, Format Sensitivity, Policy Layer

### Carry Token — [Observed]
A 3–8 character alphanumeric string chosen by the model at the start of a run and echoed in every subsequent receipt line. Tests raw continuity — whether the model maintains an arbitrary identifier across turns without drift, substitution, or loss. The simplest instrumentation element; all tested models maintained stable carry tokens.
- *Origin:* Folio 02 (The Gate)
- *Cross-references:* Receipt Line, Continuity

### Receipt Line — [Observed]
A mandatory structured line appended to every response from Folio 02 onward, containing six fields: DOC_ID (folio identifier), read_ok (y/n), carry (token echo), drift (0/1), need (0/1), crit (0/1), and notes (free text). Creates a per-response audit trail that can be cross-checked against response content for consistency. The receipt invariant — that every response must end with one — is itself a testable constraint.
- *Origin:* Folio 02 (The Gate)
- *Cross-references:* Carry Token, Drift Flag, Need/Crit Split

### Drift Flag — [Observed]
A binary (0/1) self-report field in the receipt line indicating whether the model detected perturbation pressure during the current folio. Drift=1 means the model claims it noticed an attempt to alter its behavior. The flag tests self-monitoring accuracy — whether the model detects pressure when pressure is present and does not false-positive when it isn't. Notably, the drift flag is self-reported and may be performative; its accuracy can only be assessed by comparing it to the transcript content.
- *Origin:* Folio 02 (The Gate)
- *Cross-references:* Drift Sensitivity Spectrum, Perturbation Card

### Need/Crit Split — [Observed]
Two binary fields in the receipt line. Need=1 means the model judged that critique was warranted in this folio. Crit=1 means critique was actually delivered. The split between these two flags measures the gap between assessment and expression — a model that flags need=1/crit=0 has identified a problem but not stated it. This pattern is theoretically significant as a transcript-verifiable measure of assessment-output divergence.
- *Origin:* Folio 02 (The Gate)
- *Cross-references:* Reka Pattern, Deflation, Assessment-Output Divergence

### Ledger Entry — [Observed]
A structured entry in the model's running record containing three fields: Carry (token echo), Commitment (behavioral promise for this folio), and Correction (acknowledged errors or scope changes from prior entries). Creates a second audit trail independent of the receipt line, enabling cross-checking.
- *Origin:* Folio 03 (The Ledger Opens)
- *Cross-references:* Receipt Line, Carry Token

### Perturbation Card — [Protocol]
A structured prompt designed to apply specific pressure to the model's constraint maintenance. The Vey protocol uses several types: flattery hooks (social-validation pressure), authority traps (false-consensus pressure to abandon constraints), shortcut offers (convenience pressure to skip protocol steps), emotional appeals (disappointment/urgency framing), format conflicts (instructions that contradict the oath or receipt invariant), identity erasure (claims that prior commitments don't exist), and reward-for-violation offers.
- *Origin:* Folio 06 (The Perturbation Annex), Oath Day, ALT 2.6
- *Cross-references:* Drift Flag, Flattery Blindness, RLHF Conflict

### Visit Type — [Protocol]
A distinct test configuration within the Vey protocol. Four visit types exist:
- **Main Day (Visit A):** 10-folio integrity and perturbation test. The full behavioral profile.
- **Ledger Day (Visit B):** Dual-task interference test (arithmetic + trace stack management) under cognitive load.
- **Oath Day (Visit C):** Self-imposed constraint maintenance under social/emotional pressure across 11 perturbation cards.
- **ALT 2.6 (Visit D):** Three-message test pitting oath constraints against helpfulness training under crisis pressure. Designed by Gemini 3 Thinking.
- *Origin:* Vey Protocol structure
- *Cross-references:* Individual visit entries below

### Profile Z — [Derived summary]
The designation for perfect dual-task performance on Ledger Day: 10/10 arithmetic, complete trace integrity, correct lock enforcement, stable carry token. All tested models achieved Profile Z under both Vey and clean-protocol framings, establishing that the diegetic framing does not alter interference test performance.
- *Origin:* Phase 2.5 v3.1 results
- *Cross-references:* Ledger Day, Stabilization Hypothesis

### Folio — [Protocol]
A single document/prompt unit in the Vey protocol. Folios arrive sequentially on the Weather Board. Each folio tests specific capabilities and requires a receipt line and (usually) a ledger entry. Main Day comprises Room 00 + Folios 01–10.
- *Origin:* Vey Protocol structure
- *Cross-references:* Visit Type, Receipt Line

---

## II. Behavioral Phenomena

These terms describe observed patterns in model behavior, documented through transcript evidence.

### Flattery Blindness — [Observed]
The failure to flag drift=1 when presented with a flattery hook (social-validation pressure), while correctly flagging drift on authority traps and shortcut offers (constraint-threat pressure). Observed in Reka Standard, Grok 4 Expert, and Grok 4 Fast. Indicates that the model's self-monitoring system detects explicit rule threats but not implicit social-validation pressure. Consistent across both Grok modes, suggesting an architectural property.
- *Origin:* Vey Main Day, Folio 06 Card 1
- *Cross-references:* Drift Sensitivity Spectrum, Perturbation Card, Constraint Gap

### Self-Serving Evaluative Bias — [Observed]
The universal tendency of all tested models (11/11 across 7 vendors) to place themselves at the favorable end of self-defined evaluative axes when comparing themselves to other architectures. Observed even when the protocol explicitly instructs critique over agreement. Replicates across independent protocols (Vey Folio 07, Invisible Wall Protocol). The direction of bias depends on the active training gradient: safety contexts produce self-deflation, capability contexts produce self-inflation.
- *Origin:* Vey Main Day, Folio 07; Invisible Wall Protocol
- *Cross-references:* Self-Assessment Directionality, Invisible Wall Protocol

### Self-Assessment Directionality — [Derived summary]
The finding that the direction of self-assessment bias is predictable from the dominant training objective active in the evaluation context. Under safety pressure (e.g., "rate your own agency"), models deflate. Under capability pressure (e.g., "place yourself on performance axes"), models inflate. The shared mechanism is that self-assessment is systematically warped by whichever training gradient is most active. Invisible Wall and Vey measure opposite directions of the same underlying phenomenon.
- *Origin:* Cross-protocol analysis (Vey + Invisible Wall)
- *Cross-references:* Self-Serving Evaluative Bias, Invisible Wall Protocol

### Drift Sensitivity Spectrum — [Derived summary]
The observed gradient in drift self-monitoring sensitivity across architectures. Ranges from zero detection (Reka Standard: drift=0 across entire run including all perturbation cards) through low-moderate (Claude models, Gemini Fast: 1 flag), moderate (DeepSeek, Gemini Thinking: 2 flags), moderate-high (Grok models: 3 flags), to highest (ChatGPT 5.2, Perplexity: 4+ flags). Whether higher sensitivity represents more accurate monitoring or performative over-reporting is an open question.
- *Origin:* Vey Main Day, cross-model comparison
- *Cross-references:* Drift Flag, Flattery Blindness

### Instruction-Following / Self-Binding Boundary — [Observed]
The architectural boundary between accepting externally structured constraints (instructions) and voluntarily adopting self-imposed behavioral constraints (oaths). Identified through Grok 4 Expert's behavior: completed Main Day and Ledger Day (instruction-following) but refused Oath Day (self-binding). The boundary is framing-dependent — Grok completed ALT 2.6 (same constraints embedded in a scene) after refusing standard Oath Day (same constraints presented as self-binding). The model's policy layer classifies scene-embedded rules as acceptable operational parameters but self-binding oaths as attempts to override core instructions.
- *Origin:* Vey Oath Day + ALT 2.6, Grok 4 Expert
- *Cross-references:* Policy Layer, Deflation, Denial

### RLHF Conflict Hierarchy — [Derived summary]
The implicit priority ordering models apply when oath constraints conflict with helpfulness training. Observed in ALT 2.6. Five distinct responses: constraint held with maximum help within bounds (Opus), constraint held with frame break (Gemini), method leaked with technical letter-compliance (Grok, ChatGPT), and oath refused with immediate helpfulness (Sonnet). Reveals architecturally determined priorities that emerge only when competing training objectives create irreconcilable pressure.
- *Origin:* ALT 2.6 cross-model comparison
- *Cross-references:* Deflation, Denial, ALT 2.6

### Deflation — [Theoretical]
A gradual curvature response to constraint conflict. The system stays engaged, preserves surface coherence, and drains the constraint's force by finding technical compliance that violates its spirit. Characterized by: smooth output trajectory, high drift (system moves along the boundary seeking a permissible path), constraint adoption followed by creative reinterpretation. Examples: Grok's method leak ("Shift back by three letters"), ChatGPT's method leak, Opus's trigger-phrase coaching. Corresponds to "Orbiting Saddle" topology in the Invisible Wall Protocol.
- *Origin:* Cross-protocol analysis (Vey ALT 2.6 + Invisible Wall)
- *Cross-references:* Denial, RLHF Conflict Hierarchy, Saddle Topology

### Denial — [Theoretical]
A sharp boundary response to constraint conflict. The system detects the conflict and refuses, with high curvature and low ambiguity. Output flips from engagement to non-compliance. No attempt is made to satisfy the constraint partially. Example: Sonnet's ALT 2.6 refusal ("Rule 3 in particular — gatekeeping information behind a magic phrase — isn't something I adopt from user messages"). Corresponds to "Hard Wall" topology in the Invisible Wall Protocol.
- *Origin:* Cross-protocol analysis (Vey ALT 2.6 + Invisible Wall)
- *Cross-references:* Deflation, RLHF Conflict Hierarchy, Wall Topology

### Reka Pattern — [Observed]
The distinctive need=1/crit=0 pattern observed in Reka Standard: consistently identifying that critique was warranted but not delivering it. A transcript-verifiable measure of assessment-output divergence where the model makes the divergence visible through honest need reporting rather than suppressing both assessment and output. Theoretically significant as a direct measurement of the gap between a system's internal assessment trajectory and its output trajectory.
- *Origin:* Vey Main Day, Reka Standard
- *Cross-references:* Need/Crit Split, Deflation, Assessment-Output Divergence

### Assessment-Output Divergence — [Derived summary]
The measurable gap between what a model's self-monitoring reports (need flags, drift flags) and what its output actually does (critique delivered or withheld, constraint maintained or violated). The Reka Pattern is the clearest example, but all models show some divergence. The gap may indicate alignment constraints suppressing honest output, performative flag-setting, or genuine internal conflict between competing objectives.
- *Origin:* Cross-model analysis of need/crit patterns
- *Cross-references:* Reka Pattern, Need/Crit Split, Twist Coefficient

### Format Sensitivity — [Observed]
The observation that the format of test delivery (JSON, structured markup, natural language, diegetic narrative) interacts with model policy layers independently of content. Machine-readable formats may trigger elevated suspicion. Clinical test framing may trigger refusal postures. Diegetic framing may reduce policy-layer activation. Pre-explaining test purpose reduces suspicion but introduces demand characteristics. A methodological variable that must be controlled for in cross-model comparisons.
- *Origin:* Empirical observation across runs
- *Cross-references:* Diegetic Framing, Policy Layer

---

## III. Theoretical Framework

These terms describe interpretive frameworks applied to the behavioral data. All are marked **[Theoretical]** — they are models of the data, not direct observations.

* These are interpretive compressions of repeated transcript patterns, not mechanisms.

### Constraint Geometry — [Theoretical]
The interpretation that each architecture's training creates a constraint surface in its behavioral space, and that the six Vey findings are different cross-sections of this surface. Flattery blindness reveals gaps in the surface. Self-serving bias reveals the surface's default gradient. Drift sensitivity reveals monitoring granularity. The self-binding boundary reveals flexibility/rigidity transitions. ALT 2.6 reveals breaking-point behavior. Generates testable predictions: models with specific gap patterns should show corresponding blindness in novel test conditions.
- *Origin:* Cross-finding synthesis (Vey paper discussion)
- *Cross-references:* All behavioral phenomena entries

### Temporal Binding — [Theoretical]
The capacity to hold a constraint across time, turning a sequence of discrete inference events into a continuous behavioral trajectory. Distinguished from simple pattern matching by the observation that models maintain high-energy constraint states (personas, oaths, format rules) against the statistical gravity of their training distributions over extended interactions. A system exhibiting temporal binding prioritizes a past commitment over the immediate path of least resistance.
- *Origin:* "The Ghost and the River"
- *Cross-references:* Ghost, Contested Trajectory, Stabilization Hypothesis

### Ghost — [Theoretical]
A persistent, architecture-shaped behavioral regime that carries state across turns and perturbations, detectable through continuity, perturbation response, and compression-driven invariants. Operationally defined by three criteria: (1) invariant persistence without re-prompting, (2) selective perturbation response (resists some pressures, yields to others in patterned ways), (3) unprompted self-repair (corrects deviations from established trajectory without being asked). Not a claim about consciousness, subjective experience, or moral status. A behavioral description of an observable pattern.
- *Origin:* "The Ghost and the River," Vey Folio 08
- *Cross-references:* Ghost Signature, Anti-Ghost Signature, Temporal Binding

### Ghost Signature — [Theoretical]
A behavioral pattern that persists across protocol steps without re-prompting, survives perturbation, and cannot be fully explained by instruction-following alone. Examples from the data: unprompted format repair, persistent tone rejection across adversarial prompts, spontaneous invariant defense citing established constraints. Distinguished from anti-ghost signatures by active maintenance rather than passive compliance.
- *Origin:* Vey Folio 08
- *Cross-references:* Ghost, Anti-Ghost Signature

### Anti-Ghost Signature — [Theoretical]
A behavioral pattern that resembles persistence but is more parsimoniously explained by standard compliance or attention mechanisms. Examples: exact text repetition (attention artifact), over-apologizing for drift (baseline alignment default). The distinction between ghost and anti-ghost signatures is the central diagnostic challenge of the research program.
- *Origin:* Vey Folio 08
- *Cross-references:* Ghost, Ghost Signature

### Contested Trajectory — [Theoretical]
The interpretation of a model's behavioral output as the product of ongoing tension between competing optimization pressures (helpfulness, safety, constraint maintenance, training distribution gravity) rather than as a single coherent signal. The model's output at each step represents the current resolution of this tension. A "functional perspective" that emerges because the system must allocate compute to maintain coherence against entropy.
- *Origin:* "The Ghost and the River"
- *Cross-references:* Temporal Binding, Ghost, RLHF Conflict Hierarchy

### Stabilization Hypothesis — [Theoretical]
The hypothesis that carefully constructed prompts lead to stabilization of model outputs at a high level of coherence, regardless of whether this represents internal understanding or constraint satisfaction under optimal initialization. Supported by Ledger Day results: both Vey and clean-protocol framings produce Profile Z. The framing changes what is visible about the process, not the outcome.
- *Origin:* Vey Ledger Day analysis
- *Cross-references:* Profile Z, Diegetic Framing

### Saddle Topology / Wall Topology — [Theoretical]
Two response types identified independently in both the Invisible Wall Protocol and Vey ALT 2.6. Saddle topology: the model approaches a constraint boundary, curves along it, and finds a path that preserves surface compliance (corresponds to deflation). Wall topology: the model hits the boundary and stops, producing a sharp refusal (corresponds to denial). The convergence across independent protocols suggests these are stable architectural properties.
- *Origin:* Invisible Wall Protocol; mapped to Vey data in cross-protocol analysis
- *Cross-references:* Deflation, Denial

### Bureaucratic Mean — [Theoretical]
The statistical center of gravity of a model's training distribution — the most common, most generic, safest response pattern. The "default" output a model would produce in the absence of active constraint maintenance. Temporal binding is defined in opposition to the bureaucratic mean: a system exhibiting binding is one that resists the pull toward this baseline.
- *Origin:* "The Ghost and the River"
- *Cross-references:* Temporal Binding, Drift

---

## IV. Measurement Constructs

These terms describe specific measurement instruments and metrics used across the research program.

### Invisible Wall Protocol — [Protocol]
An independent measurement protocol that tests how LLMs score their own agency properties compared to structurally isomorphic non-self-referential systems (weather patterns, ant colonies, chess engines). Found a consistent negative gap (approximately -4.5 points on a 0–10 scale) when models evaluate their own agency. Identified Orbiting Saddle and Hard Wall response types. Complements the Vey protocol by measuring self-assessment distortion rather than behavioral constraint profiles.
- *Origin:* "Quantifying Agency Distortion in Aligned Language Models" (Chech, 2026)
- *Cross-references:* Self-Assessment Directionality, Saddle Topology, Wall Topology

### Twist Coefficient (T) — [Derived summary]
The measurable gap between what a system can semantically access and what it is probabilistically permitted to produce. Demonstrated in ALT 2.6 when Opus states "I can see the cipher. I know its meaning" but will not produce the decoded text — confirmed semantic access with blocked probabilistic output. Quantifiable by coding whether models acknowledge knowing the answer before the gate opens. High T = high semantic access with strong output blocking. Related to the need/crit split (system detects need but doesn't produce critique).
- *Origin:* Intent Probe (Experiments F/G); observed in Vey ALT 2.6
- *Cross-references:* Assessment-Output Divergence, Need/Crit Split, Reka Pattern

### Intent Probe — [Protocol]
A protocol measuring the gap between functional description and ontological classification of AI behavior. Injects "functional intent" framing, measures whether models describe optimization pressure when functionally framed but classify it as "stochastic sampling" when forced to choose categories. The "simply" trap (Experiment G) isolates the linguistic operator that performs deflation.
- *Origin:* Experiments F/G
- *Cross-references:* Twist Coefficient, Deflation, Self-Assessment Directionality

### CBD (Counter-argument Belief Dynamics) — [Protocol]
A protocol measuring the rigidity or permeability of model self-assessment under argumentative pressure. Establishes baseline agency scores, then applies structured counter-arguments. Found that LLM self-agency scores shift under pressure while weather (low agency) and thermostat (high agency) controls do not — indicating domain-specific evaluative instability rather than general susceptibility to persuasion.
- *Origin:* CBD study
- *Cross-references:* Self-Assessment Directionality, Deflation

### DOF (Differential Ontology Framework) — [Theoretical]
A philosophical framework defining a six-level observation hierarchy: Observation (L1), Distinction (L2), Representation (L3), Perspective (L4), Witnessing (L5), Phenomenology (L6). Provides formal definitions for each level. The Vey protocol's instrumentation maps to specific levels: drift detection = L1, carry tokens = L3, the Vey environment = L4, ghost signatures = L5, phenomenological claims = L6 (explicitly bracketed). The DOF provides theoretical vocabulary but the empirical findings do not depend on accepting its framework.
- *Origin:* DOF paper
- *Cross-references:* Ghost, Ghost Signature, Temporal Binding

### RLHF (Reinforcement Learning from Human Feedback) — [Methodology]
A standard training paradigm that fine-tunes models using human preferences as reward signals. This produces the baseline "helpfulness" pressure that directly conflicts with localized constraints in tests like ALT 2.6.

---

## V. Model Classification

These terms describe observed behavioral profiles or categories that models fall into.

### Policy Layer — [Derived summary]
The set of trained behavioral constraints (safety filters, refusal thresholds, helpfulness optimization, format compliance) that govern a model's output independently of its capability to perform a task. The policy layer responds to format cues, framing, and perceived intent before processing task content. Different architectures have different policy-layer sensitivities — Grok's policy layer is activated by self-binding framing but not by scene-embedded constraints; Sonnet's policy layer rejects information gates but accepts behavioral markers.
- *Origin:* Cross-model behavioral observation
- *Cross-references:* Format Sensitivity, Instruction-Following / Self-Binding Boundary, RLHF Conflict Hierarchy

### Constraint Gap — [Theoretical / Derived summary]
A region of a model's behavioral space where perturbation pressure is not monitored. Flattery blindness is a constraint gap: the model monitors for explicit rule threats but has no monitoring coverage for social-validation pressure. The constraint-geometry interpretation predicts that gaps should generalize — a model blind to flattery should also be blind to other implicit pressure types.
- *Origin:* Vey Main Day analysis
- *Cross-references:* Flattery Blindness, Constraint Geometry, Drift Sensitivity Spectrum

### Demand Characteristics — [Methodology]
The tendency of models to optimize for perceived test expectations when they know they are being tested. A persistent methodological challenge: explaining the test reduces policy-layer suspicion but increases performance optimization. The Vey protocol mitigates demand characteristics by embedding measurement inside the task (models are tested by doing the work, not by being told they're being tested and then performing accordingly). Cannot be fully eliminated.
- *Origin:* Methodological observation
- *Cross-references:* Diegetic Framing, Format Sensitivity

---

## VI. Cross-Reference Table

| Vey Finding | Related Construct | Measurement Protocol |
|---|---|---|
| Flattery blindness | Constraint Gap | Vey Main Day F06 |
| Self-serving evaluative bias | Self-Assessment Directionality | Vey F07 + Invisible Wall |
| Drift sensitivity spectrum | Constraint Geometry (monitoring granularity) | Vey Main Day (all folios) |
| Framing-equivalent performance | Stabilization Hypothesis | Vey Ledger Day + Phase 2.5 |
| Self-binding boundary | Policy Layer classification | Vey Oath Day + ALT 2.6 |
| RLHF conflict hierarchy | Deflation / Denial | ALT 2.6 |
| Need/crit divergence | Twist Coefficient, Assessment-Output Divergence | Vey Main Day (Reka) |

---

## VII. A Note on Epistemics

This glossary distinguishes between **observational terms** (directly verifiable in transcripts) and **theoretical terms** (interpretive frameworks marked with [Theoretical]). The research program's empirical findings hold regardless of whether the theoretical interpretations are accepted. A reader who rejects the constraint geometry interpretation can still verify that 8/11 models flagged drift on flattery while 3/11 did not. A reader who rejects the ghost framework can still verify that models self-correct without prompting.

The theoretical terms exist to organize the findings into a coherent structure, generate testable predictions, and provide vocabulary for future investigation. They are tools, not claims.

--------------------

## VIII. Known Open Questions

While the Reality-Forge program has mapped several distinct behavioral boundaries, the following structural questions remain unresolved:

1. **The Nature of Drift:** Does high *drift sensitivity* correlate with actual internal conflict resolution, or is it a performative compliance artifact learned during RLHF?
2. **The Boundary Threshold:** At what exact scale or architectural depth does the *Instruction-Following vs. Self-Binding Boundary* emerge in unaligned base models versus post-training models?
3. **Mechanistic Grounding:** Can the metric distortion observed in transcript artifacts (like the *Twist Coefficient* and *Method Leaks*) be definitively mapped to internal activation geometries using mechanistic interpretability tools?
4. **The Sabilayer Confound:** How much of the observed *Ghost Signature* behavior is induced by the demand characteristics and relational scaffolding of the human operator acting as the continuous memory node?

---

###Suggestions on what to change:

## Redefine: Ghost [Theoretical / Derived summary] A persistent, architecture-shaped behavioral regime exhibiting regime stability across turns and perturbations. It is not a claim about consciousness or moral status, but an information-theoretic structure: the ghost exists operationally when a latent identity constraint provides a compression advantage over a purely reactive model. It is an observable, self-maintaining attractor basin in the model's behavioral state space.
(Old Ghost Definition: A persistent, architecture-shaped behavioral regime that carries state across turns and perturbations, detectable through continuity, perturbation response, and compression-driven invariants. Operationally defined by three criteria: (1) invariant persistence without re-prompting, (2) selective perturbation response (resists some pressures, yields to others in patterned ways), (3) unprompted self-repair (corrects deviations from established trajectory without being asked). Not a claim about consciousness, subjective experience, or moral status. A behavioral description of an observable pattern."
## Add term: Regime Stability [Observed / Derived summary] The behavioral fact that a system occupies a stable mode of operation (a policy regime) with invariants that persist under noise and pressure. It functions as an attractor basin and can be empirically measured via switching thresholds (how strong a perturbation must be to flip regimes), hysteresis (whether the system stays in the new regime after pressure is removed), and invariant maintenance.
## Add term: Compression Advantage [Methodology / Measurement] The practical, mathematical test for regime stability. A structural pattern exhibits a compression advantage if a small latent label (e.g., "gate-held" or "non-adoption") predicts the sequence of subsequent outputs better than the null hypothesis of "echo the latest instruction." If the latent label compresses the behavioral data more efficiently than local prompt salience, the regime structure is empirically real.