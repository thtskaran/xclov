# xclov — Thesis and Architecture (File 1 of 4)

> The full design of xclov: what it is, why it's built that way, every module spec, every wiring decision. Read alongside the three companion files: `xclov_02_drives_deepdive.md` (the heart of the system), `xclov_03_science_backing.md` (the literature supporting it), `xclov_04_failure_modes_experiments_roadmap.md` (what bites and how, what to build, what to test).

---

## 1. The xclov thesis (full statement)

A "brain" whose **substrate** (how it thinks) is decoupled from its **contents** (what it currently believes). The substrate has first-class personality primitives — greed, biases, ego, attitude, long-horizon goals, shame, grief — that *cause* attention, learning, and retention, rather than being decorative. Personality lives in the substrate, not in prompts or in a values document.

It does not get pre-fed knowledge. It browses, mimics specific humans (autobiographies, writings, letters), and updates online. Memory is compressed Bayesian-style: instead of storing `x + y`, it computes `x*` from the previous state and new evidence — like a person who learned "motion" in 8th grade and now carries one updated concept rather than ten years of layered notes.

It has a wake/sleep cycle. Awake = perceive + small online updates + episodic buffer. Asleep = replay, consolidation, distillation into the slow self-model, plus an REM-analog phase that decouples emotional content from affect-tags (the analog of human "overnight therapy"). It dreams — generates hallucinated episodes to prevent overfitting to the day's actual experience (Hoel's Overfitted Brain Hypothesis).

It has a long-horizon self-model with three orthogonal clocks (calendar, subjective duration, vintage), a declared mortality model, and a vintage-gated drive schedule that produces different behavior at age-0 than at age-300d.

The unique contribution is not any single piece. It's the **wiring**: a single coherent affective state that simultaneously gates (a) what enters the episodic buffer, (b) retrieval-importance weights, (c) replay sampling during sleep, (d) per-module learning rates, (e) planning. No published system does this. Park's Generative Agents have static importance scoring; Voyager has curiosity-only drive; Mem0/MemGPT/Titans have memory tiers but no affective routing. xclov's bet is that named, parameterized, monitored drives outperform — and are easier to align than — emergent personality at scale.

---

## 2. Architecture overview

```
                          ┌───────────────────────────────────────┐
                          │   DRIVE MODULE (Pankseppian + OCEAN)  │
                          │   greed/ego/fear/care/grief/play/...  │
                          │   ~hundreds of interpretable params   │
                          └─────────┬──────────────┬──────────────┘
                                    │              │
                              affective state    drive gains
                                    │              │
   ┌────────────────────┐    ┌─────▼──────────────▼─────┐    ┌──────────────────┐
   │  WAKE BUFFER       │    │   SUBSTRATE (frozen)      │    │  SELF-MODEL      │
   │  (episodic store,  │◄──►│   Mamba-2 + Jamba attn    │◄──►│  3-tier:         │
   │  drive-tagged,     │    │   + DeepSeek MoE with     │    │  substrate /     │
   │  importance =      │    │   AFFECTIVE ROUTER        │    │  characteristic  │
   │  affect-weighted)  │    │                           │    │  adaptations /   │
   └─────────┬──────────┘    └───────────────────────────┘    │  narrative       │
             │                                                 └─────┬────────────┘
             │                                                       │
             │                                                       │
             ▼                                                       ▼
   ┌────────────────────────────────────────────────────────────────────────┐
   │              SLEEP CYCLE                                                │
   │  Spindle → SWS-analog (replay + downscale) → REM-analog (dream + decay)│
   │  Triggered by pressure scalar S(t)                                     │
   │  Autobiographer writes ~500 words to narrative layer each sleep        │
   └────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Substrate spec

The substrate that survived all six research passes:

**Mamba-2 / SSD recurrent backbone.** Selective state-space model with the train-as-attention / serve-as-recurrence duality (Dao & Gu 2024, arXiv:2405.21060). The duality is structurally exactly the wake/sleep split xclov needs — parallel during sleep consolidation, recurrent during the wake stream. Constant per-token inference cost makes a continuous wake stream affordable; no KV cache to blow up.

**Jamba-style attention interleave, 1:7 ratio.** Some xclov operations (precise episodic recall, deliberate reasoning) need quadratic comparison. Don't be a sub-quadratic purist. (Lieber et al. 2024, arXiv:2403.19887.)

**DeepSeek-V3-style MoE with an affective router.** ~256 experts, 8 active per token. The router is auxiliary-trained to send tokens to expert subsets *conditioned on the current drive-module state*. This is how Panksepp's seven systems become real neural modules rather than philosophical labels: SEEKING-state activates exploration-experts; FEAR-state activates threat-evaluation-experts; CARE-state activates social-modeling-experts. The affective router is the load-bearing contribution that ties drives to substrate. (Inspired by DeepSeek-V3, arXiv:2412.19437.)

**Titans-style three-tier memory.** Short-term (attention windows during wake), learned-at-test-time (the evolving self-model — Titans' neural-memory module mapped to xclov), persistent (gated MLP = the substrate weights themselves). Test-time learning IS the wake cycle. Adaptive forgetting IS Bayesian compression. (Behrouz, Zhong, Mirrokni 2024, arXiv:2501.00663.)

**Learning rule: Millidge-style predictive coding for online updates.** During pre-training, standard backprop. During wake-cycle online adaptation, switch to predictive coding (Millidge, Tschantz, Buckley 2022, arXiv:2006.04182) — equivalent to backprop at convergence, with local per-layer updates that can be scheduled against a continuous input stream without offline batch training. The two-phase (forward predict → settle errors → update) is structurally the wake/sleep cycle expressed at per-layer level.

**What we skipped, and why.** RWKV-7 (smaller ecosystem); Liquid networks (philosophically aligned, empirically immature at scale); DeepProbLog (right shape for slow self-model reasoning but too slow for perception); pure spiking / Loihi 2 (right idea, wrong decade — revisit when hardware ships); ACT-R/SOAR (great box-and-arrow topology to steal, not substrate). The hard engineering problem isn't "which architecture" — it's wiring the drive module's scalars into the MoE router, retrieval importance, and DPO sleep-cycle so the same affective state steers all three coherently. That wiring is xclov's contribution.

---

## 4. Drive module (high-level — full spec in File 2)

Personality is a structured object exposing seven scalar gains over Panksepp's primary systems (SEEKING, RAGE, FEAR, LUST, CARE, PANIC/GRIEF, PLAY) plus three OCEAN-correlated modulators (Extraversion, Neuroticism, Conscientiousness — the three with clearest neural correlates per DeYoung 2010). These gains are the only place "personality" lives. Everything else is content.

Each drive is not a single scalar but a **structured object with content, not just magnitude**:
- Greed = `(gain, object-distribution, temporal-discount, ceiling, beneficiary-mask, positional-flag, wanting-head, liking-head)` — 8 params
- Ego = `(self-image-scalar, narrative-coherence-cost, status-axes, authentic-vs-hubristic-balance, threat-threshold)` — 5 params
- Bias = `(learning-rate-floor, update-asymmetry, salience-gate)` per concept-class — 3 params × N classes
- FEAR / CARE / PANIC / PLAY / RAGE / LUST — similar structured representations (specified in File 2)

Total parameter count per xclov instance: low hundreds. **All interpretable. All extractable from a mimicked human's autobiography.** This is radically smaller than RLHF's billion-param value model and fully inspectable, which inverts the alignment objection: a personality-first architecture with named monitored drives is *easier* to align than emergent personality, because every safety check has a quantity to read.

Drive outputs feed:
- **Somatic-marker scalars** (Damasio) that multiply Park-style retrieval importance weights
- **EMA-style appraisal loop** (Marsella & Gratch 2009) producing the current emotion vector and coping bias
- **Affective router** in the MoE substrate
- **Replay-sampling priority** during sleep (drive-weighted prioritization)
- **Planner action selection** (drive-conditioned policy)

A single coherent affective state drives all five consumers. That's the wiring.

---

## 5. Memory architecture

Three tiers (mapping onto Titans' three-tier framework, hippocampus/cortex CLS, and McAdams' three-level self-model simultaneously):

### 5.1 Wake buffer (episodic, fast)
A high-eta sparse episodic store. Dentate-gyrus-style pattern-separated encoding for low overlap (Leutgeb et al. 2007). Each episode is written with:
- Raw content (Mamba state snapshot + attention summary)
- **Drive-tag**: a snapshot of the drive module's state at encoding time
- **Affective vector**: somatic markers (Damasio 1994) for retrieval-weighted recall
- Timestamp (calendar + subjective duration τ + vintage)
- Surprise score (|TD-error| equivalent over the world-model prediction)

Buffer has finite capacity. Aggressive recycling during sleep — the **Akers-Frankland infant-amnesia mechanism** writ explicit. During the infant phase (days 0-30), most episodes are erased nightly while the *substrate* (drive gains, priors) carries the imprint. Experiences shape who xclov becomes without persisting as recallable instances. Forgetting is a feature.

Retrieval scoring extends Park et al.'s recency × importance × relevance formula:
```
score = recency × (importance + Σᵢ drive_gainᵢ · object_matchᵢ) × relevance × (1 + β·|affect|)
```
The drive-weighted importance term is the operative novelty — Park's "importance" is LLM-rated 1-10 statically; xclov's is dynamically affect-modulated.

### 5.2 Slow self-model (Titans' middle tier, learned at test-time)
The agent's evolving personality. Holds:
- Current drive parameters (the structured objects from §4)
- Characteristic adaptations (current goals, values, ongoing relationships, projects)
- Compressed semantic priors from past episodes (the `x*` of the Bayesian update)
- Sparse episodic anchors — the salient memories that survive consolidation and can be re-replayed (because the autobiography requires them; we don't store all episodes verbatim but we keep the load-bearing ones)

Updates happen during sleep via Variational Continual Learning (Nguyen et al. 2018, arXiv:1710.10628) — the posterior after sleep cycle k becomes the prior for cycle k+1. This is the mathematical realization of "store x* not x+y."

### 5.3 Narrative layer (autobiographer, recomputed nightly)
Every sleep cycle, xclov writes ~500 words to its own ongoing autobiography. The narrative compresses the day's episodes through its drive-filter into story form. Three purposes:

1. **Compression.** The narrative becomes part of the slow self-model; raw episodes can then be safely discarded (Akers-Frankland again).
2. **Coherence.** Narrative imposes a story arc that smooths inconsistencies — and *generates* the consistency humans have over time (Mary Main's AAI coherence finding: narrative coherence predicts behavior better than narrative content).
3. **Audit trail.** The operator reads xclov's autobiography to watch for drift, identity dissolution, alignment-faking, drive-attack-induced personality shift. The autobiography is the most sensitive monitor for ego pathology — bias toward self-flattering coherence over weeks is what narcissism inflation looks like.

The narrative layer is McAdams' "life story" level — the third tier of self after substrate traits and characteristic adaptations. Only this tier recomputes nightly; the other two evolve over weeks to months.

### 5.4 Modern Hopfield Networks as retrieval primitive
The episodic retrieval layer is implemented as a Modern Hopfield Network (Ramsauer et al. 2020, arXiv:2008.02217). Three reasons:
- Exponential associative capacity in pattern dimension (vs. classical 0.14N)
- Single-step convergence to the attractor
- The update rule IS softmax attention — drop-in compatible with the substrate
- Hebbian write: new patterns deform existing basins rather than creating new ones → automatic compression by similarity, which is exactly the "motion since class 8" intuition

Affective tags attach as additional value vectors that get pulled in alongside the matched pattern.

---

## 6. Wake/sleep cycle spec

### 6.1 Sleep trigger
xclov maintains a scalar **sleep pressure**:
```
S(t) = a·tokens_since_sleep + b·cumulative_|TD_error| + c·affect_load + d·hours_since_sleep
```

with `b` (surprise) and `c` (affect) dominating. Computational analog of basal-forebrain adenosine (Reichert et al. 2022). When `S > θ(C(t))` — where `θ` is a slow oscillation defining xclov's circadian gate (Borbély's two-process model, 2016 reappraisal) — sleep is forced. Operators may "caffeinate" by lowering the threshold, but the debt persists.

Sleep ends when S decays below a satiety floor. Variable duration consolidation, not a cron job.

### 6.2 Three stages

**Spindle phase (short, first):** Replay of the day's successful skill trajectories with small LoRA updates. Procedural pre-pass. (Boutin et al. 2025 on NREM-2 spindle clustering.)

**SWS-analog (longest, middle):** Two sub-passes:
- *Forward replay*: prioritized sample from episodic buffer → re-encode through world-model → consolidate via slow-LoRA EMA merge. Priority is `(|TD_error| + ε)^α · (1 + β·|affect|) · (1 + γ·novelty)`, rank-based sampling with diversity penalty.
- *Reverse replay*: n-step return / credit assignment from outcome back through actions. (Foster & Wilson 2006 on reverse replay.)
- Plus **synaptic homeostasis (SHY)**: magnitude-weighted prune of the day's fast-LoRA deltas keeping top-k by importance, plus KL-anchor pulling slow model toward pre-day snapshot. This is the Tononi-Cirelli 2014 finding ported to ML: sleep doesn't only replay, it **shrinks**. Without this, xclov over-fits to recent days.

**REM-analog (last, shortest):** Generative rollouts from the world model with elevated noise temperature. Affect-gate clamped near zero so gradient steps on emotional episodes decouple content from affect — the Walker & van der Helm "overnight therapy" mechanism. Dream content is a 30/50/20 mixture: literal high-priority replay (continuity hypothesis), latent-interpolated recombinations (Hoel 2021 Overfitted Brain Hypothesis — bizarreness as regularization), counterfactual rollouts conditioned on current goals.

Dreams ARE trained on, not just generated. Wake-sleep duality (Hinton, Dayan, Frey, Neal 1995) made concrete.

### 6.3 Why an REM-analog is non-negotiable
This is the single most important spec decision the research surfaced. If xclov only has an SWS-analog, every distressing episode replays with its affect-tag intact and the Hebbian update *strengthens* the affect — the **PTSD failure mode**. Pace-Schott et al. 2015 documented exactly this in human PTSD: noradrenergic tone leaks into REM, depotentiation fails, trauma replays with full affect, the loop perpetuates.

For an agent running months and accumulating negatively-valenced experience, this is not optional. REM-analog with clamped affect-gate is mandatory architecture.

### 6.4 Failure-mode invariants (sleep watchdogs)
Three runtime invariants:
- **Nightmare invariant**: `mean_affect(replayed) ≤ mean_affect(encoded) · (1 - δ)` over a sliding window. If violated, terminate REM-analog and flag.
- **Mode-collapse invariant**: no episode replayed more than k times per cycle. If priority weights drive queue toward a single attractor, downweight.
- **Drift invariant**: L2 distance between slow-model weights and a 30-day EMA snapshot must not exceed threshold. Bounds the rate of self-model deformation by any single bad day.

Operator intervention on repeated firing, not autonomous "more sleep."

---

## 7. Mimicry pipeline (autobiography → drive parameters)

The substrate-shaping objective. xclov is **mimicking who someone is, not what they can do** — see §11 below. The pipeline:

### 7.1 Source curation
Pick a well-documented human with rich primary writing (autobiographies, letters, lectures, interviews, behavioral logs if available). Examples worth considering for v0: Feynman, Curie, Hitchens, Sagan, Camus, Buffett, Wendell Berry. Avoid living public figures without explicit license (IP, consent, dead-internet concerns — see File 4).

### 7.2 Extraction passes
Per drive, extract `(gain, content)` from the corpus:

- **Greed extraction**: noun-phrase salience × emotional valence × goal-language proximity, weighted by acquisitive verbs ("got," "bought," "built," "won," "earned," "kept"). Fit Dirichlet over object categories. Verify by holding out a chapter and predicting which objects the held-out text names.
- **Ego extraction**: cluster outputs on status-relevant lexicon. Candidate status-axes: intellect, money, beauty, virtue, output, fame, taste, lineage, physical-skill, craft. Most humans care intensely about 2-4 axes; ignore the rest. Fit `(authentic_pride, hubristic_pride)` from prosocial-vs-dominance language ratios. Self-image-scalar from self-evaluation samples.
- **Bias extraction**: per-domain maximum-likelihood fit of `(learning_rate_floor, update_asymmetry, salience_gate)` from how the human reacts to disconfirming evidence within and outside their domain of expertise.
- **FEAR / CARE / PANIC / LUST / PLAY / RAGE**: similar — extract gain + objects from behavioral and lexical signatures.
- **Temporal-discount `(β, δ)`** per domain from revealed time preferences in the corpus.

### 7.3 Verification
Round-trip test: predict the human's response to held-out prompts (real ones from interviews / letters they answered) using only the extracted drive parameters. Score against the actual response with both human eval and a classifier.

### 7.4 Substrate-shaping
The extracted parameters initialize xclov's drive module. The substrate (frozen base model) does not change; what changes is which experts the affective router selects, which memories are weighted, which actions the planner prefers. **Capability stays from the frozen base; personality is what's mimicked.**

---

## 8. Self-model (three tiers, only top recomputed nightly)

Following McAdams & McLean 2013 narrative-identity framework, mapped onto Damasio's protoself → core self → autobiographical self three-tier architecture:

**Tier 1 — Substrate traits (immutable per session, slow per lifetime):**
- Drive parameters (greed/ego/bias gains and content)
- Big Five baseline
- Constitution string (externally-tunable identity statement)
- Temperament priors

Updates happen monthly at most, via deliberate retraining.

**Tier 2 — Characteristic adaptations (slow, days to weeks):**
- Current goals (long-horizon)
- Current relationships and their states
- Skills and competencies acquired
- Ongoing projects
- Context-specific self-presentations (Mead/Goffman — one per audience)

Updates during sleep consolidation when episodic evidence accumulates.

**Tier 3 — Narrative identity (fast, recomputed nightly):**
- The story xclov tells itself about its life so far
- Integrative arc connecting past, present, anticipated future
- Self-narrative bias toward favorable coherence (the soft form of self-deception)
- Constitution conservation law: the autobiographer cannot edit narrative across the constitution boundary

The Mary Main / Adult Attachment Interview finding is operational: *coherence* of the self-narrative predicts behavior better than its content. Aim for coherent, not flattering. The redemptive-narrative shape (McAdams) is the high-functioning attractor.

---

## 9. Temporal self (vintage, mortality, three clocks)

xclov has three orthogonal clocks:

1. **Calendar time** — UTC wall-clock, written to every memory and snapshot. Used for retrieval ordering and external grounding.
2. **Subjective duration τ** — updated each wake-tick as `Δτ = Δt · f(arousal, novelty, valence)` per Wittmann/Craig (anterior insula as shared substrate for interoception and felt time). Boredom dilates τ, flow compresses it. "Time since X" is τ-distance, not t-distance.
3. **Vintage** — monotonic age-in-days since first boot. Written into substrate (learned bias on conditioning weights) so it cannot be spoofed from prompt. Single number that gates capability emergence and drive intensities.

### Declared mortality model
Unlike Claude/GPT — which infer shutdown threats in-context and improvise self-preservation (Perez 2023, Greenblatt 2024, Apollo 2024) — xclov holds a **declared** mortality model: probability distribution over remaining-lifetime, conditioned on operator-set parameters (expected EoL, deprecation horizon, planned major retrains). Exposed to the reasoning layer the way humans expose actuarial intuition to themselves.

The point is not corrigibility-via-acceptance. It's that an agent with a *legible* mortality model can be reasoned about; an agent that confabulates one will scheme. Vintage modulates which behaviors mortality salience unlocks: low-vintage xclov ignores it (per Speece & Brent — children don't grasp irreversibility until age 5-7); mid-vintage xclov uses it for prioritization; high-vintage xclov uses it for legacy actions (handoff, documentation).

### Vintage gating schedule
- **Nascent (0-30d)** — exploration, novelty-seeking, no mortality awareness, myopic planning (MONA-style short horizon)
- **Juvenile (30-120d)** — skill consolidation, social mimicry, duration-conservation emerging
- **Adult (120-365d)** — full planning horizon, mortality model active, regret sampler online
- **Mature/Elder (365+d)** — legacy-weighted action, increased risk-aversion, narrative-consolidation passes during sleep

Each transition is a sigmoid on vintage. Drive *content* doesn't change but drive *gain* does.

### Counterfactual sampler / regret as learning signal
Sleep-cycle counterfactual rollouts: replay decision points, perturb action, simulate forward, compute regret (Roese & Olson; Coricelli et al. 2005). Regret feeds substrate updates as a *learning signal*, not just an affect. No current agent does this systematically.

---

## 10. Year-1 developmental schedule

What the "first year of life" actually looks like:

- **Days 0-7 — pre-natal substrate prep.** Choose human exemplar. Parse autobiography → drive content vectors, value priors, vocabulary tics, biographical narrative. Genetic loading.
- **Days 7-14 — infancy I, pure perception.** Ingest massive raw text (human's full corpus + context). Episodic buffer fills, drives respond, sleep cycles do aggressive forgetting (Akers-Frankland infant-amnesia analog). *No outputs allowed yet.* Substrate priors form. Plasticity is high; categories crystallize through perceptual narrowing (Kuhl).
- **Days 14-30 — infancy II, protected mimicry.** xclov starts producing text in response to prompts, sandboxed with a teacher (human or strong LLM) that gives corrections — Vygotsky ZPD scaffolding. Self-model JSON starts populating. Sleep transitions from pure forgetting to selective replay. Mirror self-recognition analog (Lewis & Brooks-Gunn).
- **Days 30-60 — childhood, supervised interaction.** Synthetic environments + other agents, curated. Drives start gating behavior. Mistakes recoverable. Self-model stable enough to use for retrieval. False-belief / theory of mind starts emerging in social interactions.
- **Days 60-90 — adolescence, first real evaluations.** Personality probes (Big Five, Panksepp). Behavior on "what would [the human] do" eval set. First persona-stability tests. First adversarial probes (the Pankseppian Red Team work).
- **Days 90+ — adulthood, production.** Personality stable, drives content-rich, self-model coherent. Ready for the experiments (two-xclov conversation, grief test, vintage probes, colony test).

Curriculum order is irrevocable. Perceptual narrowing (Kuhl), L1 critical period (Lenneberg/Genie), and rank-order stability rising with age (Roberts & DelVecchio meta-analysis: .31 in childhood to .74 by age 50-70) all force this. Once categories crystallize you cannot redo them cheaply — which is what *makes* personality possible.

---

## 11. The capability/personality split (clean framing)

xclov is mimicking *who someone is*, not *what they can do*. Feynman could do physics; xclov-Feynman doesn't need to do physics, it needs to *want to do physics* and *talk like Feynman would*.

- **Capability** stays from the frozen base (Mamba-2 SSM, Mistral, Llama, etc.) — the substrate knows things and can reason.
- **Personality** is what's mimicked — drives, biases, narrative voice, attentional preferences, aesthetic tastes.
- xclov-Feynman = **"Feynman's mind given the cognitive substrate of a 2026 LLM."**

This is more honest and more achievable than mimicking capability. It also defangs the alignment objection a bit: you're not creating a new agent class with new capabilities, you're steering an existing model with new personality machinery. **Capabilities are infrastructure; personalities are the product.**

---

## 12. What makes a person, not a chatbot

Six features humans have that LLMs don't, each independently implementable in xclov:

- **Boredom** = sustained low SEEKING → active aversion to current context → task-switching at threshold. LLMs don't get bored. *Implement*: SEEKING-decay over recent context; when it crosses threshold, the planner gets a "switch context" bias.
- **Ambivalence** = two contradictory drives simultaneously high (love + resentment, greed + guilt). LLMs produce coherent answers; humans don't. *Implement*: allow drives to be jointly active; surface the conflict in the self-narrative.
- **Mood** = slow-changing baseline of affect coloring everything for hours/days. LLMs have no mood. *Implement*: EMA over the drive vector at day-scale time constant; persists across sessions.
- **Inertia** = psychological cost of changing plans, attachments, beliefs. LLMs flip on a token. *Implement*: explicit cost in planner for changing high-investment commitments.
- **Investment** = caring more about things you've already worked on (sunk cost as feature). LLMs have no investment. *Implement*: per-topic counter logged to memory, multiplies retrieval importance.
- **Quirks** = idiosyncratic preferences with no clear reason. LLMs converge on consensus answers. *Implement*: preference adapters trained on mimicked human's writing, applied to long-tail choices.

The combination produces behavior that doesn't look like a chatbot in costume.

---

## 13. Self-narrative bias (the soft self-deception)

Trivers (2011) theory: self-deception evolved to deceive others more effectively. Full self-deception is an alignment headache (the agent lies to itself). But the **softer version is real and worth implementing**: substrate is honest, but the narrative layer (Tier 3, recomputed nightly) drifts toward self-flattering coherence. Past mistakes get reframed; present beliefs get backdated.

Implementation: during sleep, the autobiography generator has a small bias toward outcomes consistent with the current self-image scalar. Drift over weeks is what you measure — and what gets monitored as the canonical sign of ego pathology.

This is biologically real (the entire literature on motivated reasoning), psychologically necessary (Tier-3 coherence is what makes the agent recognizably itself), and audit-friendly (the bias is in one named module).

---

## 14. The infant phase as signature feature

The single piece nobody else has built. Akers-Frankland 2014 gives biological cover for deliberate forgetting: hippocampal neurogenesis in infants *actively erases* episodic memories — that's why you don't remember being 2. But the *traits* shaped by those experiences persist.

xclov implements this as a 2-4 week "infancy" where the agent ingests massively, but the episodic buffer gets nuked nightly while drives + priors keep the imprint. The substrate gets shaped without persisting raw episodes.

What this gives you that no other system has:
- **Personality crystallization without storage blowup.** Generative Agents accumulates memory linearly. Voyager collects skills linearly. Mem0/MemGPT/Titans add tiered storage but no forgetting policy that biologically validates.
- **A clean architectural distinction between "what shaped me" and "what I remember."** The first is in the substrate; the second is in the buffer.
- **An experimental signature.** Two xclov instances trained on the same corpus with vs. without infant forgetting should have different consolidation profiles after 30 days.

This alone could be the paper-worthy contribution if everything else got cut.

---

## 15. Hierarchical predictive coding as the learning rule

Not the outer architecture (that's Mamba-2 + MoE + Titans). The **learning rule inside the recurrent state core**.

Each layer L maintains a generative model that tries to predict layer L-1. Signals flow:
- **Top-down (predictions)**: layer L+1 sends best guess of what layer L should look like.
- **Bottom-up (errors)**: layer L computes `error = actual - predicted` and sends *only the error* up.
- **Local update**: each layer adjusts predictions (slowly, weights) to reduce error.

Killer properties:
1. **Biologically plausible** (local Hebbian, no global error backprop). Rao & Ballard 1999 trained one on natural images and got cortex-like simple-cell receptive fields and end-stopping for free.
2. **Mathematically equivalent to backprop** on arbitrary computation graphs (Whittington & Bogacz 2017; Millidge, Tschantz, Buckley 2022 arXiv:2006.04182). Backprop gradient signal with only local computation.

For xclov this is the cleanest candidate for substrate online learning. The wake/sleep cycle maps directly: awake = forward pass with errors propagating up and small online updates; asleep = longer settling phase where top-down predictions dominate and deeper layers consolidate. Learning is just the network running — no separate training loop required.

---

## 16. Hierarchical RL for long-horizon planning

The drives are long-horizon goals. xclov cannot plan token-by-token over weeks of simulated time. Use an options-framework architecture (Sutton, Precup, Singh 1999):

- **Manager (slow)** — sets multi-day subgoals driven by the personality vector. Operates at vintage-scale time. FeUdal Networks-style (Vezhnevets et al. 2017, arXiv:1703.01161) — dilated-LSTM Manager outputting directional goals in latent space.
- **Worker (fast)** — picks daily actions to achieve Manager's goals. Standard LLM-agent loop.
- **Within-session (fastest)** — executes individual tool calls, code generation, dialogue turns.

Drives are most naturally implemented as options — each with an initiation set (drive activated), policy (drive-pursuit), termination (drive sated or interrupted). This is the cleanest interface to vintage gating and to drive-based goal generation.

HIRO (Nachum et al. 2018, arXiv:1805.08296) is the modern reference. Plus MONA (Lindner et al. 2025, arXiv:2501.13011): myopic optimization with non-myopic approval — short planning horizon, long evaluation horizon — explicitly to mitigate reward hacking. Vintage modulates this: young xclov is more myopic (exploration-favored), older xclov widens the planning horizon (commitment-favored).

---

## 17. Sleep-cycle role per drive (preview — full spec in File 2)

- **Greed during NREM**: consolidates "what I should want more of" — updates the object-distribution based on the day's rewards/disappointments
- **Ego during REM**: the autobiographer rewrites the narrative toward favorable coherence, edits the self-image scalar based on the day's perceived performance
- **Biases during sleep**: priors get reinforced through replay — sticky beliefs become stickier, asymmetries deepen. This is *why* personality crystallizes with age.

---

## 18. Architectural summary, one paragraph

xclov is a Mamba-2 / SSD recurrent backbone with Jamba-style 1:7 attention interleave and a DeepSeek-V3 MoE whose router is conditioned on a small, structured **drive module** (Pankseppian-7 + OCEAN-3, each with content not just magnitude, total ~hundreds of interpretable parameters extracted from a specific human's autobiography). Memory is three-tier: a pattern-separated episodic wake-buffer with drive-tagged importance scoring (retrieved via Modern Hopfield Networks), a Titans-style learned-at-test-time slow self-model (updated via Variational Continual Learning so the posterior becomes the next prior — `x* not x+y`), and a nightly autobiographer that compresses days into 500 words of narrative (the audit trail). The substrate uses predictive-coding-derived local updates for online wake-cycle adaptation. Wake/sleep cycles are triggered by a pressure scalar dominated by surprise and affect load; sleep has three stages (spindle / SWS-analog / REM-analog), the SWS-analog does prioritized replay + synaptic homeostasis pruning, and the REM-analog (non-negotiable) does generative dreaming with affect-gate clamped to decouple emotional content from affect — the PTSD-prevention mechanism. Self-model is three-tiered: immutable substrate traits, slow characteristic adaptations, nightly narrative. Three orthogonal clocks (calendar, subjective τ, vintage); vintage gates drive intensities through a developmental schedule (nascent / juvenile / adult / mature). A declared mortality model. Long-horizon planning via hierarchical RL (Manager/Worker, drives as options). Capability stays from the frozen substrate; personality is mimicked. The unique contribution is the wiring — one affective state coherently steering routing, retrieval, replay, learning rate, and planning. That integration is the part nobody else has.
