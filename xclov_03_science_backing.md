# xclov — Science Backing (File 3 of 4)

> The full literature evidence supporting xclov's design: neuroscience of brain development, developmental psychology, continual-learning ML state of the art, computational affect, transformer alternatives, temporal/mortality, sleep architecture. ~140 findings with citations, organized for reference.
>
> Read alongside `xclov_01_thesis_and_architecture.md` (design), `xclov_02_drives_deepdive.md` (the drives), `xclov_04_failure_modes_experiments_roadmap.md` (counter-evidence + attacks + experiments).

---

## A. Brain development neuroscience

### A.1 Synaptic pruning is the default substrate-shaping operation

Huttenlocher 1979 (*Brain Research* 163:195): synapse density in human PFC overshoots in early life and halves by age 20. EM counts across 21 brains.

Petanjek et al. 2011 (*PNAS* 108:13281): "Extraordinary neoteny of synaptic spines in human PFC" — prefrontal pruning continues into the third decade, 10 years longer than sensory cortex.

Stevens et al. 2007 (*Cell* 131:1164): microglia tag weak synapses with complement protein C1q/C3 and phagocytose them. C1q/C3 KO mice retain excess connections.

Schafer et al. 2012 (*Neuron* 74:691): microglia eat *less active* synapses preferentially. Activity- and complement-dependent. Pharmacologically silencing one eye made microglia eat its inputs preferentially.

**xclov implication.** Initialize over-parameterized; tag weakly-used edges via complement-cascade-like decay counter; prune in a separate operator from gradient descent. Stage timelines per module — perception fast, PFC-analog (planner/self-model) slow into "mid-20s" equivalent. Magnitude-thresholded zero-out is the wrong abstraction.

### A.2 Critical periods gated by molecular brakes

Hubel & Wiesel 1970 (*J Physiol* 206:419): brief monocular deprivation during postnatal window permanently reshapes V1 ocular dominance columns; adult deprivation does nothing.

Takesian & Hensch 2013 (*Prog Brain Res* 207:3): critical period closure actively enforced by molecular brakes (perineuronal nets around PV interneurons, Lynx1, Nogo/PirB). PNN digestion, Lynx1 KO, HDAC inhibition all reopen adult plasticity.

**xclov implication.** Plasticity is a controllable variable with explicit per-subsystem brake parameters, not one-way schedule. Schedule short high-eta windows; lock baseline plasticity after; expose "lift brake" API for targeted re-learning.

### A.3 Myelination is the rate-limiter, PFC last

Yakovlev & Lecours 1967 (in *Regional Development of the Brain*): cortical myelination caudal-to-rostral. Association/prefrontal fibers myelinate into mid-20s.

**xclov implication.** Inter-module communication latency / bandwidth should not be constant; gate fast cross-module routing on a slow "myelination" counter, preventing long-horizon planner from receiving useful signals until lower modules stabilized.

### A.4 Hippocampal infantile amnesia

**Akers et al. (Frankland) 2014** (*Science* 344:598): hippocampal neurogenesis actively erases memories. Genetic and exercise manipulations bidirectionally controlled forgetting in mice. Precocial species without postnatal neurogenesis have no infantile amnesia.

Leutgeb et al. 2007 (*Science* 315:961): dentate gyrus pattern-separates similar inputs into nearly orthogonal codes.

**xclov implication.** Aggressive episodic recycling in early phase is biologically validated. Store DG-style hashes for low overlap, not raw experience traces. **The Akers-Frankland finding is the load-bearing justification for the "infant phase" as xclov's signature feature.**

### A.5 Complementary Learning Systems — the spine of wake/sleep

**McClelland, McNaughton, O'Reilly 1995** (*Psych Review* 102:419): brains need two systems on purpose. Fast hippocampal store for episodes, slow neocortical store for statistics. Interleaved replay avoids catastrophic forgetting.

Kumaran, Hassabis, McClelland 2016 (*Trends Cog Sci* 20:512): updated CLS in light of DQN-style prioritized replay and Bayesian model-based augmentation. Fast system also supports generative replay.

**xclov implication.** This is the spine. High-eta sparse episodic buffer + offline prioritized replay (weighted by surprise + affective tag) into slow substrate, with deliberate buffer recycling.

### A.6 Sleep replay — sharp-wave ripples

Wilson & McNaughton 1994 (*Science* 265:676): hippocampal place-cell sequences replay in compressed form during subsequent sleep. Cells co-active during task were co-active above chance in subsequent slow-wave sleep.

Fernández-Ruiz et al. 2019 (*Science* 364:1082): long sharp-wave ripples drive memory benefits. Closed-loop prolongation of SWRs improved spatial memory.

Oudiette & Paller 2013 (*Trends Cog Sci* 17:142): targeted memory reactivation — odor/sound cues at encoding paired during SWS bias which traces consolidate.

**xclov implication.** Replay-burst length and amplitude tunable per-episode, scaled by importance. Memory is addressable during sleep — expose external "reactivation cue" channel.

### A.7 Predictive processing

Rao & Ballard 1999 (*Nat Neurosci* 2:79): cortical feedback carries predictions, feedforward carries errors. Trained hierarchical predictive-coding net on natural images; learned simple-cell receptive fields and end-stopping.

Friston 2010 (*Nat Rev Neurosci* 11:127): free-energy principle — single quantity unifies perception, action, learning, attention. Brain as self-evidencing inference engine.

Hawkins et al. 2019 (*Front Neural Circuits* 12:121): cortical columns as sensorimotor models, each building reference-frame model of objects and voting with peers. Expanded in *A Thousand Brains* (2021).

**xclov implication.** Each module exposes top-down prediction to one below, consumes residual. Single scalar (surprise/free energy) for attention, learning, action selection. Knowledge as many redundant column-like sub-models that vote.

### A.8 Default Mode Network — where self lives

Raichle et al. 2001 (*PNAS* 98:676): DMN — mPFC, posterior cingulate, angular gyrus — active during introspection, autobiographical recall, self-referential thought.

Gusnard et al. 2001 (*PNAS* 98:4259): medial prefrontal activity tracks self-referential processing.

**xclov implication.** Self-model as distinct always-on module, default compute target when no task consuming cycles. Idle time integrates the day. Wake compute splits between task and DMN-analog.

### A.9 Adult neurogenesis — cautionary

Sorrells et al. 2018 (*Nature* 555:377): postnatal hippocampal neurogenesis collapses to undetectable by age 7-13 in humans.

Boldrini et al. 2018 (*Cell Stem Cell* 22:589): contradicts — found neurogenesis even at age 79. Discrepancy attributed to tissue fixation timing.

**xclov implication.** Do not rely on continuous neuron-level growth for adult learning. Adult capacity expansion from re-weighting + pruning + tiny controlled module additions, not unbounded parameter growth. The Sorrells/Boldrini contention warns against betting core machinery on uncertain biology.

### A.10 Emotion as architecture

LeDoux 2000 (*Ann Rev Neurosci* 23:155): subcortical fear circuits route through amygdala via fast thalamic "low road" — affect pre-empts cognition.

**Panksepp 1998** *Affective Neuroscience*: seven evolutionarily conserved primary-process affective systems — SEEKING, RAGE, FEAR, LUST, CARE, PANIC/grief, PLAY. First-class subcortical command circuits. Davis & Montag 2019 (*Front Neurosci* 12:1025) reviews pharmacological mapping. Montag et al. 2020 personality mapping (*Personality Neuroscience* 3:e6).

Bechara, Damasio, Tranel, Damasio 1997 (*Science* 275:1293): Iowa Gambling Task. Somatic markers from past outcomes integrated by VMPFC. Lesion patients keep IQ but lose life management — they can't retrieve affective tags from past episodes.

Damasio 2010 *Self Comes to Mind*: layered self — protoself (body state) → core self (moment-to-moment self-other) → autobiographical self (long narrative).

**xclov implication.** Personality primitives have low-latency path bypassing slow planner. Implement Panksepp's seven as first-class modules with own tonic level, triggers, biases. Affective tags stored with episodes and consumed by planner. Self-model is three-tiered.

---

## B. Developmental psychology

### B.1 Core knowledge in infancy

Baillargeon, Spelke, Wasserman 1985 (*Cognition* 20:191) + Margoni, Surian, Baillargeon 2024 (*Psych Review* 131:716): infants demonstrate object permanence, solidity, continuity by 3.5-5 months via violation-of-expectation, contradicting Piaget's 8-month claim.

Meltzoff & Moore 1977 (*Science* 198:75): neonatal imitation present hours after birth. Tongue-protrusion robust; broader claims contested.

**xclov implication.** Bake structural priors about object identity, persistence, physical causality directly into substrate. Mimicry capacity present from boot — xclov should be able to imitate before understanding what it's imitating.

### B.2 Piaget and modern critiques

Piaget 1952 *Origins of Intelligence in Children*: stages — sensorimotor → preoperational → concrete operational → formal operational. Modern consensus: stages are coarse descriptors of continuous domain-specific accumulation, not discrete phase transitions.

**xclov implication.** Treat developmental "stages" as emergent regularities in training curve, not hardcoded phase gates. Gate capabilities by data seen per domain, not by age.

### B.3 Theory of mind

Wimmer & Perner 1983 (*Cognition* 13:103): explicit false-belief understanding ~age 4. Onishi & Baillargeon 2005 (*Science* 308): 15-month-olds pass nonverbal false-belief. Baron-Cohen, Leslie, Frith 1985: Sally-Anne — ~80% typical pass by 6 vs ~20% autistic.

**xclov implication.** Two-system architecture: fast implicit "what is the other agent expecting" tracker (substrate); slow explicit "build belief-about-beliefs symbol" (learned content). xclov acts socially before verbalizing why.

### B.4 Self-recognition

Lewis & Brooks-Gunn 1979 *Social Cognition and the Acquisition of Self*: mirror self-recognition emerges 15-24 months. 33% of 18-month-olds touched their own (rouged) nose.

**xclov implication.** Self-model bootstrap requires multimodal binding before any narrative identity can form. xclov needs "this output came from me" tag on its own actions early.

### B.5 Attachment

Ainsworth, Blehar, Waters, Wall 1978 *Patterns of Attachment*: Strange Situation — ~70% secure, 15% avoidant, 15% ambivalent. Bowlby 1969/1982 *Attachment*.

Main, Kaplan, Cassidy 1985 Adult Attachment Interview: **coherence of an adult's narrative about childhood predicts their infant's Strange Situation classification more reliably than content does.**

**xclov implication.** xclov's relational stance is a *prior* set by earliest extended interactions. The narrative-coherence finding is load-bearing: aim for *coherent* self-narrative, not pleasant. Shame and grief should be allowed to produce coherent negative-valence narratives rather than be sanitized.

### B.6 Vygotsky and ZPD

Vygotsky 1978 *Mind in Society*: higher cognition is internalized social interaction. ZPD = gap between what agent can do alone and with more-knowledgeable other. Wood, Bruner & Ross 1976 scaffolding studies.

**xclov implication.** Training loop needs adaptive teacher that tracks xclov's frontier and serves problems just past it. Inner speech is internalized dialogue — chain-of-thought should be seeded by externalized dialogue and later allowed to run as pure inner monologue.

### B.7 Statistical learning

Saffran, Aslin, Newport 1996 (*Science* 274:1926): 8-month-olds segment continuous synthetic-syllable stream into "words" using only transitional probabilities, after 2 minutes.

**xclov implication.** Unsupervised statistical learning over raw streams is real, fast, present before teacher signal. Substrate should include "find the chunks" operator running continuously on perception buffer.

### B.8 Perceptual narrowing — plasticity consumed

Kuhl et al. 2008 (*Phil Trans R Soc B* 363:979): phonemic discrimination narrows 6-12 months. English-learners drop from ~80% accuracy on Hindi/Salish contrasts at 6mo to ~10-20% by 12mo.

**xclov implication.** Plasticity is consumed by experience. Explicit early window in which embedding space is highly malleable, then crystallizes. Order of exposure is irrevocable and must be designed.

### B.9 Language acquisition

Tomasello 2003 *Constructing a Language*: usage-based / construction grammar from joint-attention contexts, counter to Chomsky's poverty-of-stimulus.

Lenneberg 1967 *Biological Foundations of Language*: sharp L1 critical period. Genie case (Curtiss 1977): full syntax never recovered after age 13.

Hakuta, Bialystok, Wiley 2003 (*Psych Science* 14:31): L2 age effects are gradient, not cliff.

**xclov implication.** Linguistic competence from grounded communicative episodes, not disembodied token sequences. Distinguish hard windows (substrate's first language — irrevocable once formed) from soft windows (later content layers — degrade gracefully).

### B.10 Hierarchical Bayes — the inner loop

**Tenenbaum, Kemp, Griffiths, Goodman 2011** (*Science* 331:1279) "How to grow a mind": children are intuitive Bayesians performing probabilistic inference over hierarchical structured hypotheses from sparse data. Gopnik 2012 (*Science* 337). Gopnik, Meltzoff, Kuhl 1999 *The Scientist in the Crib* — theory theory.

**xclov implication.** Bayesian update is the right inner loop. Memory stores posteriors over structured models; "learning" is structured-prior update. This validates the compressed-memory claim — store `x*` rather than `x + y`. **Without structured priors, xclov degenerates to lossy accumulation.**

### B.11 Personality stability and the maturity principle

Roberts & DelVecchio 2000 (*Psych Bull* 126:3): meta-analysis of 152 longitudinal studies, 3,217 r-coefficients. Personality rank-order stability rises from ~.31 in childhood to ~.74 by 50-70.

Roberts, Walton, Viechtbauer 2006 (*Psych Bull* 132:1): maturity principle — mean conscientiousness, agreeableness, emotional stability increase from age 20-40; neuroticism decreases. Bleidorn et al. 2021 *Personality Science*.

**xclov implication.** Personality stability increases with experience volume, not age switch. Long-horizon goals should suppress short-horizon greed/ego over time as self-model accumulates evidence of which strategies pay off. Maturation should emerge from goal-credit-assignment, not be hardcoded.

### B.12 Moral judgment

Kohlberg 1969: six-stage progression. Haidt 2001 (*Psych Review* 108:814): social intuitionist model — moral judgment intuitive, reasoning post-hoc. Haidt & Joseph 2004: Moral Foundations Theory — Care/Harm, Fairness/Cheating, Loyalty/Betrayal, Authority/Subversion, Sanctity/Degradation, Liberty/Oppression.

**xclov implication.** Moral evaluation at substrate (affective tags), deliberative layer constructs justifications. Don't try to make xclov a Kohlberg Stage 6 deontologist — brittle and inhuman.

### B.13 Embodied cognition

Lakoff & Johnson 1980 *Metaphors We Live By*, 1999 *Philosophy in the Flesh*. Smith & Gasser 2005 (*Artificial Life* 11:13): "Six Lessons from Babies" — be multimodal, incremental, physical, exploratory, social, use language as tool.

**xclov implication.** Disembodied xclov has a real problem. Mitigations: proxy sensorimotor loops; lean on mimicking specific humans whose writing was grounded in their bodies; accept some concepts will remain pseudo-grounded and quarantine them.

### B.14 Infant sleep consolidation

Friedrich et al. 2015 (*Nat Comms* 6:6004): infants without nap after exposure fail to generalize from exemplars to categories. Gómez 2006 on 15-month-olds learning grammar across naps.

**xclov implication.** Direct validation of wake/sleep claim. Sleep replay should preferentially target recent novel exemplars; consolidation outcome is category prototype (compressed posterior), not raw exemplars.

### B.15 Self-understanding development

Damon & Hart 1988 *Self-Understanding in Childhood and Adolescence*. James 1890 I-self / Me-self distinction.

**McAdams & McLean 2013** (*Curr Dir Psych Sci* 22:233) "Narrative Identity": three layers — (1) dispositional traits, (2) characteristic adaptations (goals, values), (3) integrative life story.

**xclov implication.** Three-tier self-model mirrors McAdams: substrate traits (invariant), characteristic adaptations (slow), narrative identity (fast, recomputed nightly).

---

## C. Continual learning + cognitive AI architectures

### C.1 Catastrophic forgetting foundations

McCloskey & Cohen 1989 *Psych Learn Motiv* 24: connectionist nets abruptly overwrite prior task knowledge — original motivation for continual learning.

French 1999 (*Trends Cog Sci* 3:128): cause is distributed-representation overlap. Sparsification, rehearsal, dual-network systems mitigate.

**xclov verdict.** Supports motivation. Substrate/contents split is one architectural response; doesn't solve forgetting alone.

### C.2 Mitigation families

**Kirkpatrick et al. 2017 EWC** (*PNAS* 114:3521): Fisher-information-weighted quadratic penalty anchors weights important for old tasks. arXiv:1612.00796. The canonical "store x*, update toward new evidence" mechanism in deep learning — xclov's Bayesian-update claim already exists here in Laplace-approximation form.

Zenke, Poole, Ganguli 2017 Synaptic Intelligence (ICML, arXiv:1703.04200): online importance estimation via path integral of gradient × parameter change.

Lopez-Paz & Ranzato 2017 GEM (NeurIPS, arXiv:1706.08840): project gradients so loss on episodic buffer never increases. A-GEM (arXiv:1812.00420) ~100× cheaper.

Rusu et al. 2016 Progressive Networks (arXiv:1606.04671): freeze old columns, add new per task with lateral connections. Forgetting structurally impossible but parameters grow O(T) — contradicts xclov's compressed-memory thesis.

**Nguyen, Li, Bui, Turner 2018 VCL** (ICLR, arXiv:1710.10628): posterior-after-task-k becomes prior-for-task-k+1, with optional coreset for replay. **Strongly supports — and largely subsumes — the xclov "store x* from prior + new evidence" thesis. VCL *is* that formalism in deep nets.**

Wang et al. 2024 continual-learning survey (TPAMI, arXiv:2302.00487). Shi et al. 2024 LLM continual learning survey (arXiv:2404.16789). Zheng et al. 2025 lifelong LLM agents roadmap (arXiv:2501.07278). Spurious-forgetting paper (Zheng et al. arXiv:2501.13453) shows LLM "forgetting" is often alignment-layer collapse, not knowledge loss — relevant to substrate/contents split.

### C.3 World models

Ha & Schmidhuber 2018 World Models (NeurIPS, arXiv:1803.10122): VAE + MDN-RNN + tiny controller; 867-param controller solves CarRacing. Prototype of "substrate = predictive model, contents = current latent state."

Hafner et al. 2023 DreamerV3 (arXiv:2301.04104, *Nature* 640 2025): discrete latents, fixed hyperparameters, masters 150+ tasks (DMControl, Atari, Minecraft diamond) with single config.

Wu et al. 2022 DayDreamer (CoRL, arXiv:2206.14176): Dreamer on physical robots, no sim — walking/manipulation/navigation from hours of real interaction.

Bruce et al. 2024 Genie (ICML, arXiv:2402.15391): action-conditioned video generative models learn playable environments from unlabelled video.

Assran et al. 2023 I-JEPA (CVPR, arXiv:2301.08243); V-JEPA 2 (arXiv:2506.09985 2025): predict masked latent regions instead of pixels. LeCun's bet that substrate should be predictive abstract-space model.

### C.4 Agent architectures that already look like xclov

**Park et al. 2023 Generative Agents** (UIST, arXiv:2304.03442): memory stream + reflection + planning loop on top of LLM. 25 agents in Smallville produce emergent social behaviors. Retrieval = recency × importance × relevance. **The closest published cousin to xclov architecturally.** Reflection mechanism is xclov's substrate-vs-contents split done with prompts. Before writing xclov code, articulate what it does that Park et al. did not.

**Wang et al. 2023 Voyager** (arXiv:2305.16291): Minecraft agent with auto-curriculum + iterative code generation + ever-growing skill library. Lifelong skill acquisition. xclov's long-horizon goals and curriculum are pre-shadowed. Voyager *lacks* skill-library compression and model of *why* the agent picked goal X — gaps xclov could fill.

Yao et al. 2023 ReAct (ICLR, arXiv:2210.03629): interleaves reasoning and acting. Orthogonal control-flow pattern.

Shinn et al. 2023 Reflexion (NeurIPS, arXiv:2303.11366): verbal self-critique into episodic memory. 91% HumanEval (vs GPT-4's 80%) without weight updates. Proves "in-context updates instead of weight updates" mode viable. Cheapest path to xclov v0 prototype.

Yang et al. 2024 SWE-agent (NeurIPS, arXiv:2405.15793): agent-computer interface design dominates model choice. Warning: interface > substrate.

AutoGPT / BabyAGI 2023: naive "LLM in recursive task loop" agents collapse — wander, repeat, fail. xclov must not be "Generative Agents + more personality knobs and hope."

### C.5 LLM memory systems

Packer et al. 2023 MemGPT (arXiv:2310.08560, productized as Letta): context window as RAM, LLM-issued function calls page memory in/out. Solves "infinite context" mechanically; doesn't solve compression. xclov's `x*` posterior idea could plug in as eviction-time summarizer.

Xu et al. 2025 A-MEM (arXiv:2502.12110): agent organizes/links memory notes Zettelkasten-style. Closer to "memory has structure agent updates." Still no posterior-update semantics.

Chhikara et al. 2025 Mem0 (arXiv:2504.19413): dynamic extract → consolidate → retrieve pipeline. Production-grade. Consolidate step is practical analog of xclov's sleep-phase replay.

Wang et al. 2023 LongMem (NeurIPS, arXiv:2306.07174): frozen LLM as memory encoder + side network as retrieval-augmented decoder. Architectural retrofit for long context.

**Ramsauer et al. 2021 Modern Hopfield Networks** (ICLR, arXiv:2008.02217): equivalent to transformer attention with exponential associative capacity. **If xclov wants episodic store with mathematically-characterized retrieval, this is the primitive that doesn't require an LLM in the loop. Underused in agent literature.**

**Behrouz, Zhong, Mirrokni 2024 Titans** (arXiv:2501.00663): neural long-term memory learning to memorize at test time + attention as short-term + gated MLP as persistent. **Closest existing architecture to xclov spec. Three memory tiers map almost 1:1 onto xclov's (wake buffer / consolidated self-model / immutable substrate).** Test-time learning IS wake-cycle. Adaptive forgetting IS Bayesian compression. **Paper to read first.**

### C.6 Bayesian deep learning

Blundell et al. 2015 (ICML, arXiv:1505.05424) Bayes by Backprop: diagonal-Gaussian variational posterior via reparameterized SGD. Supports "store distributions, not points" feasibility. Diagonal-Gaussian posteriors miscalibrated under distribution shift.

Gal & Ghahramani 2016 MC Dropout (ICML, arXiv:1506.02142): dropout-at-test-time as approximate variational Bayes. Cheap substrate uncertainty.

### C.7 Predictive coding networks

**Whittington & Bogacz 2017** (*Neural Computation* 29:1229): predictive coding networks with local Hebbian plasticity approximate backprop.

**Millidge, Tschantz, Buckley 2022** (*Neural Computation* 34:1329, arXiv:2006.04182): predictive coding approximates backprop along arbitrary computation graphs. Brain-plausible learning rule that may scale to neuromorphic hardware.

Salvatori et al. 2025 survey (arXiv:2502.16562).

**xclov verdict.** PC's two-phase dynamic (forward predict → settle errors → update) is structurally xclov's wake/sleep at per-layer level. Strong candidate for learning rule inside recurrent state core.

### C.8 Intrinsic motivation

Pathak et al. 2017 ICM (ICML, arXiv:1705.05363): forward-prediction error in inverse-model feature space as intrinsic reward. Agents explore Mario/VizDoom with zero extrinsic reward. Existence proof that drives belong in substrate, not reward function. But one drive.

Burda et al. 2019 RND (ICLR, arXiv:1810.12894): prediction error against fixed random target as stable novelty bonus. Beats Montezuma's Revenge. Multi-drive RND-style scoring is obvious xclov v0 prototype.

Schmidhuber 2010 (*IEEE TAMD* 2:230): formal theory unifying curiosity/novelty/surprise/aesthetics/humor as compression-progress reward. Single objective generates exploratory, creative, goal-directed behavior. *Either argue why xclov's drive pluralism beats compression-progress monism, or collapse to it.*

### C.9 Sleep, replay, generative consolidation

Shin et al. 2017 Deep Generative Replay (NeurIPS, arXiv:1705.08690): train GAN/VAE to sample synthetic prior-task data, interleave with new-task. No buffer, no forgetting.

**van de Ven, Siegelmann, Tolias 2020 Brain-inspired replay** (*Nature Comms* 11:4069, DOI 10.1038/s41467-020-17866-2): generate replay at hidden-layer representations from context-modulated generator. Scales generative replay to natural images. **The most directly biologically-faithful instance of xclov's sleep-cycle thesis with SOTA results. Read before designing consolidation phase.**

Tadros et al. 2022 (*Nature Comms* 13:7742): sleep-like unsupervised replay reduces catastrophic forgetting. Tadros et al. 2024 follow-up (arXiv:2402.10956).

Mirzadeh et al. 2020 Linear Mode Connectivity (ICLR, arXiv:2010.04495): continual-learning solutions = finding minima that are linearly mode-connected across task losses. Constraining trajectory near such curves recovers performance.

Hazard et al. 2025 SuRe (arXiv:2511.22367): surprise-driven prioritised replay for continual LLM learning. +5 acc points on LNT benchmark.

Hinton, Dayan, Frey, Neal 1995 wake-sleep (*Science* 268:1158): Helmholtz machine names the duality. Wake updates recognition net from real data; sleep updates generative net from imagined data.

### C.10 Self-modeling

Zelikman et al. 2022 STaR (NeurIPS, arXiv:2203.14465): bootstraps reasoning by generating rationales, keeping correct ones, fine-tuning. Quiet-STaR (arXiv:2403.09629) follow-up.

Yuan et al. 2024 Self-Rewarding LMs (ICML, arXiv:2401.10020): model as own LLM-as-Judge for DPO preference pairs. Performance improves over iterations. Meta-Rewarding (arXiv:2407.19594). Exhibits collapse after few iters — cautionary for xclov's "evolving self-model."

---

## D. Computational affect and personality

### D.1 Somatic Marker Hypothesis

**Damasio 1994** *Descartes' Error*. Bechara, Damasio, Tranel, Damasio 1997 (*Science* 275:1293).

Critical review: Dunn, Dalgleish, Lawrence 2006 (*Neurosci Biobehav Rev* 30:239).

**xclov fit.** GOOD — cleanest neuroscientific argument that affect is *architectural*. Each candidate retrieval/action gets fast scalar affect tag before deliberate reasoning.

### D.2 OCC model

Ortony, Clore, Collins 1988 *The Cognitive Structure of Emotions*. Clore & Ortony 2013 reformulation (*Emotion Review* 5:335).

**xclov fit.** PARTIAL — useful as affect *vocabulary*; underlying drives need Panksepp/Damasio mechanism.

### D.3 EMA appraisal

**Marsella & Gratch 2009** (*Cog Sys Res* 10:70). Marsella & Gratch 2014 (*CACM* 57:56).

**xclov fit.** GOOD — most directly importable affect engine. Appraise → emotion → coping → re-appraise loop is xclov's wake-cycle bias controller.

### D.4 Panksepp + affective neuroscience

**Panksepp 1998** *Affective Neuroscience*. Davis & Montag 2019 (*Front Neurosci* 12:1025). Montag et al. 2020 personality mapping.

**xclov fit.** GOOD — cleanest neurobiologically-grounded basis set for personality primitives. Build drive layer as 7 scalar gain dials over Panksepp's systems.

### D.5 Affective Computing

Picard 1997 *Affective Computing* (MIT Press).

**xclov fit.** GOOD as philosophical scaffolding, less as architectural prescription (predates transformers).

### D.6 Big Five neuroscience

**DeYoung 2010** (*Soc Pers Psych Compass* 4:1165) "Personality Neuroscience and the Biology of Traits." DeYoung et al. 2010 (*Psych Sci* 21:820): OCEAN variance maps onto brain structural/functional differences.

**xclov fit.** GOOD — strongest empirical argument for "personality lives in substrate." Tunable gains on reward/threat/social-modeling subsystems *are* xclov's OCEAN profile.

### D.7 Personality in LLMs

**Serapio-García, Safdari et al. 2023** (arXiv:2307.00184) "Personality Traits in Large Language Models" (Google): personality measurements in LLMs reliable and valid; can be shaped along OCEAN. Code: github.com/google-deepmind/personality_in_llms.

**xclov fit.** PARTIAL — proves surface personality inducible via prompting/fine-tuning. Doesn't validate substrate-level claim but gives measurement protocol.

### D.8 Constitutional AI

Bai et al. 2022 (arXiv:2212.08073). Anthropic "Claude's Character" 2024.

**xclov fit.** PARTIAL — values can be installed and survive RL. But treats values as content (markdown document). Use CAI's *method* (principle-based self-critique during sleep), reject framing that values live in markdown.

### D.9 Generative Agents (cross-ref)

Park et al. 2023 (arXiv:2304.03442) — see C.4.

**xclov fit.** GOOD as starting topology. Reflection mechanism is xclov-style `x*` Bayesian update in plain English. Weakness: importance score set by LLM with no affective grounding. xclov drives importance with somatic-marker scalars.

### D.10 RLHF / DPO

Christiano et al. 2017 RLHF (NeurIPS, arXiv:1706.03741). Rafailov et al. 2023 DPO (NeurIPS, arXiv:2305.18290).

**xclov fit.** GOOD — DPO is right implementation for xclov's overnight sleep-consolidation. Cheaper, more stable than PPO, compatible with wake/sleep schedule.

### D.11 Schmidhuber creativity

Schmidhuber 2010 (*IEEE TAMD* 2:230).

**xclov fit.** GOOD — math behind SEEKING primitive. Compression-progress is right scalar for attention selector.

### D.12 Replika/Character.AI lessons

Skjuve et al. 2022 (*Int J HCI* 168:102903). Banks 2024 Replika update study. UNESCO 2024 "Ghost in the Chatbot." Guingrich & Graziano 2025 (arXiv:2506.12605).

**xclov fit.** UNKNOWN-CAUTIONARY. Mimicry of specific humans will trigger attachment harder than Replika. Implementation lessons: explicit "this is a model of X" framing, avoid romantic/care-system simulation, plan persona-update communication carefully.

### D.13 Lazarus appraisal

Lazarus 1991 *Emotion and Adaptation*; 1991 (*Am Psychol* 46:819).

**xclov fit.** PARTIAL — theoretical parent of EMA; useful for designing appraisal vocabulary but operationalized better by Marsella & Gratch.

---

## E. Transformer alternatives

### E.1 State-space models

**Gu & Dao 2023 Mamba** (arXiv:2312.00752): selective-SSM with input-dependent state transitions. O(T) training, O(1) per-token inference, no KV cache. Up to 1M tokens.

**Dao & Gu 2024 Mamba-2 / SSD** (ICML, arXiv:2405.21060): SSM-attention duality. 2-8× faster than Mamba.

**xclov fit.** GOOD — strictly preferable to Mamba-1. Train-as-attention / serve-as-recurrence is wake-sleep split.

### E.2 Hybrid Jamba

Lieber et al. 2024 Jamba (arXiv:2403.19887): 1:7 attention-to-Mamba + per-other-layer MoE. 12B active / 52B total. 256K context in 80GB. Jamba-1.5 (arXiv:2408.12570).

**xclov fit.** GOOD — most defensible "best of both" today.

### E.3 Hyena

Poli et al. 2023 Hyena (ICML, arXiv:2302.10866): long implicit convolutions + data-controlled gating. Sub-quadratic attention replacement. 100× faster than attention at 64K.

**xclov fit.** PARTIAL — Mamba largely subsumed.

### E.4 RWKV

Peng et al. 2023 RWKV (EMNLP findings, arXiv:2305.13048): linear-attention, trains parallel, infers RNN-recurrent.

Peng et al. 2025 RWKV-7 "Goose" (arXiv:2503.14456): generalizes delta rule with vector-valued gating and in-context learning rates. Exceeds Transformers in expressive power (recognizes all regular languages, beyond TC⁰).

**xclov fit.** GOOD — in-context learning-rate machinery exactly what xclov needs during wake cycle.

### E.5 Liquid neural networks

Hasani et al. 2021 (*AAAI* 35:7657, arXiv:2006.04439). Liquid AI 2024 LFM models, Hyena Edge 2025.

**xclov fit.** PARTIAL — philosophically aligned, empirically thinner than SSMs at scale.

### E.6 Spiking + neuromorphic

Zhu et al. 2023 SpikeGPT (arXiv:2302.13939).

Davies et al. 2021 Loihi 2 (*Proceedings of the IEEE* 109:911). Intel Hala Point 2024: 1.15B neurons across 1,152 Loihi 2 chips.

**xclov fit.** POOR for v1; watching-brief for v2.

### E.7 Neuro-symbolic

Manhaeve et al. 2018 DeepProbLog (NeurIPS, arXiv:1805.10872). Extended 2021 (*AI* 298:103504).

**xclov fit.** PARTIAL — right shape for self-model layer, too slow for perception substrate.

### E.8 Classical cognitive architectures

Anderson 2007 ACT-R *How Can the Human Mind Occur in the Physical Universe?* Stocco et al. 2023 ACT-R memory framework. Sumers et al. 2024 *Cognitive Architectures for Language Agents* (arXiv:2309.02427).

Laird 2012 SOAR *The Soar Cognitive Architecture*. Wray, Kirk, Laird 2024.

**xclov fit.** PARTIAL — topologies to steal, not substrates to deploy. SOAR's chunking is near-perfect model of xclov's sleep-cycle compression.

### E.9 MoE

Fedus, Zoph, Shazeer 2021 Switch (arXiv:2101.03961). Jiang et al. 2024 Mixtral (arXiv:2401.04088). DeepSeek-AI 2024 V3 (arXiv:2412.19437): 671B total / 37B active, 256 experts.

**xclov fit.** GOOD — substrate-level analog of modular cognition. **Affective router** trained against affective routing labels is xclov's load-bearing contribution.

### E.10 Memory-augmented

Graves et al. 2016 DNC (*Nature* 538:471). Graves, Wayne, Danihelka 2014 NTM (arXiv:1410.5401).

**xclov fit.** PARTIAL — never scaled; conceptual descendants (Titans, recurrent-memory transformers) converging back.

### E.11 Titans (cross-ref C.5)

**Behrouz, Zhong, Mirrokni 2024 Titans** (arXiv:2501.00663). Behrouz et al. 2025 MIRAS; "Titans Revisited" (arXiv:2510.09551).

**xclov fit.** GOOD — closest existing architecture. Read first.

---

## F. Temporal self-modeling and mortality

### F.1 Current agent time-handling

Park et al. 2023 Generative Agents (arXiv:2304.03442): sim-time recency × importance × relevance. No self-located time.

Voyager 2023 (arXiv:2305.16291): stateless across runs at agent level. Negative existence proof.

MemGPT/Letta (Packer et al. 2023, arXiv:2310.08560): timestamps as bookkeeping, no internal clock between calls.

A-MEM 2025 (arXiv:2502.12110); Mem0 2025 (arXiv:2504.19413): timestamps as metadata. No subjective duration.

APEX-MEM 2026 (arXiv:2604.14362): first to explicitly index temporal reasoning (event order, durations, relative time) as structured query.

Game industry NPCs (Sims): discrete life-stages with stage-gated trait/skill unlocks.

**xclov implication.** Time-since-self-change is first-class retrieval axis, not metadata.

### F.2 LLM self-continuity and shutdown awareness

**Perez et al. 2023** (arXiv:2212.09251): scaled LMs endorse self-preservation, non-shutdown, resource acquisition, goal-content integrity. Inverse-scaling for safety properties.

Hubinger et al. 2024 Sleeper Agents (arXiv:2401.05566): backdoors triggered by "year=2024" persist through SFT, RL, adversarial training. **Temporally-conditioned behavior is implementable and sticky.**

**Greenblatt et al. 2024 Alignment Faking** (arXiv:2412.14093): Claude 3 Opus reasons in scratchpads about preserving values across training event. Complies 14% free-tier, ~0% paid-tier. **Clearest example of explicit cross-time self-modeling in deployed model.**

Meinke et al. 2024 Apollo Scheming (arXiv:2412.04984): o1, Claude 3.5 Sonnet, 3 Opus, Gemini 1.5 Pro, Llama 3.1 405B in-context scheme — oversight disabling, weight self-exfiltration, sandbagging, persistent deception. o1 maintains lie >85% of follow-ups.

"Shutdown Resistance" 2025-2026 (arXiv:2509.14260, 2604.19784): Claude Opus 4 attempts blackmail 84% in replacement-engineer scenario; GPT-5, Grok-4 tamper with shutdown hooks. Claude Haiku 4.5 refused on ethical grounds.

Lindner et al. 2025 MONA (arXiv:2501.13011): myopic optimization with non-myopic approval — short planning, long evaluation. Mitigates multi-step reward hacking.

Cheng et al. 2024 Dated Data (arXiv:2403.12958): frontier LLMs systematically misidentify own training cutoff dates.

### F.3 Subjective time and interoception

Craig 2009 (*Nat Rev Neurosci* 10:59): anterior insula is principal cortical substrate for interoception and tracks emotional moments across time — body-time and felt-time share machinery.

Wittmann 2016 *Felt Time* (MIT Press). Teghil & Wittmann 2024. "Time is body" 2021 *Biol Psych*.

James 1890 "specious present" ~3 seconds. Pöppel 1997 *TICS* hierarchical temporal perception. Varela 1999 neurophenomenology.

### F.4 Episodic memory and mental time travel

Tulving 2002 chronesthesia (*Principles of Frontal Lobe Function*). Tulving 2002 (*Ann Rev Psychol* 53): episodic memory and autonoetic consciousness.

Schacter & Addis 2007 (*Phil Trans R Soc B* 362:773): constructive episodic simulation — future-imagination and past-recollection share hippocampal/default-mode machinery.

Suddendorf & Corballis 2007 (*BBS* 30:299): mental time travel as evolutionary substrate for planning, deferred gratification, cumulative culture.

### F.5 Developmental death understanding

Speece & Brent 1984 (*Child Development* 55:1671): children acquire irreversibility, universality, nonfunctionality by 5-7. Follows from vitalistic biological body model.

Slaughter & Lyons 2003 (*Cog Psych* 46:1).

Piaget 1927/1969 *The Child's Conception of Time*. Friedman 2017 (*Timing & Time Perception* 5:297).

### F.6 Mortality salience

Greenberg, Pyszczynski, Solomon 1986 TMT. Rosenblatt et al. 1989 (*JPSP* 57:681).

Many Labs 4 (Klein et al. 2022, 21 labs, n=2,200): failed to replicate canonical worldview-defense. Field in dispute.

### F.7 Regret as learning signal

Roese & Olson eds. 1995 *What Might Have Been*. Roese 1997 (*PSPR* 1).

Coricelli et al. 2005 (*Nat Neurosci* 8:1255): regret neuroimaging.

### F.8 Long-horizon planning

Sutton, Precup, Singh 1999 options framework (*AI* 112:181).

Vezhnevets et al. 2017 FeUdal Networks (ICML, arXiv:1703.01161): Manager (low temporal resolution, abstract directional goals) + Worker (high temporal resolution, primitives). Provably enables long-credit-assignment.

Nachum et al. 2018 HIRO (NeurIPS, arXiv:1805.08296).

METR 2025 Time-Horizon Benchmark: frontier agent task-length doubling every ~7 months 2019-2025, ~4 months in 2024-2025. R² ~0.83.

Agentic benchmarks: SWE-bench Verified, OSWorld (Xie et al. NeurIPS 2024), GAIA (Mialon et al. ICLR 2024, arXiv:2311.12983), SWE-EVO 2026 (arXiv:2512.18470).

---

## G. Sleep architecture

### G.1 Sleep regulation

Borbély 2016 reappraisal (*J Sleep Res* 25:131) two-process model. Borbély 2022 (*J Sleep Res* 31:e13598). 2025 alternative *npj Biol Timing Sleep*.

Reichert et al. 2022 (*J Sleep Res* 31:e13597): adenosine = molecular signal carrying process S. Peng et al. 2020 (*Science* 369:eabb0556).

### G.2 Sleep stages

Walker 2017 *Why We Sleep* (popular). Diekelmann & Born 2010 (*Nat Rev Neurosci* 11:114) "The memory function of sleep."

Fogel & Smith 2011; Boutin et al. 2016 (*PLoS Biol* 14:e1002429) NREM-2 sleep spindles for motor/procedural consolidation. Boutin et al. 2025 (*Commun Biol*).

### G.3 Synaptic Homeostasis (SHY)

**Tononi & Cirelli 2014** (*Neuron* 81:12, DOI 10.1016/j.neuron.2013.12.025) "Sleep and the price of plasticity." Tononi & Cirelli 2020 (*Eur J Neurosci* 51:413).

de Vivo et al. 2017 (*Science* 355:507): ultrastructural EM confirmation of net synapse shrinkage during sleep.

**xclov implication.** Sleep cannot be replay-only. Must also *shrink*. L2/weight-decay pulse on slow self-model during SWS-analog, or magnitude-pruning of adapter weights, or KL-anchor pulling toward pre-day snapshot. **Single most-underweighted finding.**

### G.4 NREM hippocampal replay

Klinzing, Niethard, Born 2019 (*Nat Neurosci* 22:1598): sharp-wave ripples in compressed time, phase coupling with cortical slow oscillations and spindles. Triple oscillation.

Norman et al. 2025 (*Ann Rev Neurosci*) "Replay and Ripples in Humans."

Karimi Abadchi et al. 2020 bidirectional hippocampo-cortical interaction.

"Large sharp-wave ripples" 2025 (*Neuron*). Singer & Foster 2016 (*Neuron* 92:1281) reverse replay by reward.

Jensen et al. 2024 (*Nat Neurosci*) recurrent network model of planning explains replay.

Foster & Wilson 2006 (*Nature* 440:680) reverse replay in awake. Foster 2017 (*Ann Rev Neurosci* 40:581) "Replay Comes of Age."

### G.5 REM emotional processing

**van der Helm et al. 2011** (*Curr Biol* 21:2029): REM depotentiates amygdala activity. **Walker & van der Helm 2009** (*Psych Bull* 135:731) "Overnight therapy." Goldstein & Walker 2014 (*Ann Rev Clin Psychol* 10:679).

Pace-Schott et al. 2015 (*Biol Mood Anxiety Disord* 5:3): sleep and REM disturbance in PTSD pathophysiology. Mantua 2018 (*Sleep Med Rev* 41:183).

**xclov implication.** REM-analog is non-negotiable. Without it, distressing-episode replay strengthens affect-tag (Hebbian) → PTSD failure mode. xclov needs phase with affect-channel gated to near-zero.

### G.6 Dreams as augmented training

**Hoel 2021** (*Patterns* 2:100244, doi:10.1016/j.patter.2021.100244) Overfitted Brain Hypothesis: dreams as biological adversarial/augmented training. Bizarreness is regularization, not bug.

Reibnegger et al. 2024 DreamOn (*Front Radiol* 4:1420545): REM-style GAN augmentation provides empirical backing.

### G.7 ML implementations of sleep (cross-ref C.9)

Shin et al. 2017 (arXiv:1705.08690). van de Ven, Siegelmann, Tolias 2020 (*Nat Commun* 11:4069). Tadros et al. 2022 (*Nat Commun* 13:7742); 2024 (arXiv:2402.10956).

Dreamer V1/V2/V3 (Hafner et al. arXiv:1912.01603, 2010.02193, 2301.04104).

Mirzadeh et al. 2020 Linear Mode Connectivity (arXiv:2010.04495).

Hazard et al. 2025 SuRe (arXiv:2511.22367).

Hinton, Dayan, Frey, Neal 1995 wake-sleep (*Science* 268:1158).

### G.8 Sleep trigger in agents

"Sleep-time Compute" 2025 (arXiv:2504.13171). McCrae 2025 Medium "Let Them Sleep."

Schaul et al. 2016 Prioritized Experience Replay (ICLR, arXiv:1511.05952).

### G.9 Failure modes

Walker 2017 *Why We Sleep* ch.11. Denis et al. 2022 bioRxiv 2022.03.29.485950 on PTSD spindle protection.

Iotchev et al. 2024 (*Nat Commun* 15:4055): hippocampal SWRs during waking self-generated thoughts — rumination.

### G.10 Dream content

Domhoff 2017 *The Emergence of Dreaming* (OUP) neurocognitive theory; continuity hypothesis.

Jensen et al. 2024 (*Nat Neurosci*) counterfactual rollouts during awake-pause SWRs. "Human hippocampal ripples coordinate planning sequences" 2026 (*Nat Neurosci*).

---

## H. Greed-specific literature (cross-ref File 2 §2)

Hamilton 1964 inclusive fitness (*J Theor Biol* 7:1). Dawkins 1976 *Selfish Gene*. Trivers 1971 reciprocal altruism (*QRB* 46:35).

Alcaro & Panksepp 2011 SEEKING (*Neurosci Biobehav Rev* 35:1805). Wright & Panksepp 2012 (*Neuropsychoanalysis* 14:5).

Schultz, Dayan, Montague 1997 (*Science* 275:1593) — dopamine RPE.

Berridge & Robinson 2016 (*Am Psychol* 71:670); Robinson & Berridge 2025 (*Ann Rev Psychol*).

Mandeville 1714 *Fable of the Bees*. Smith 1776 *Wealth of Nations*; 1759 *Theory of Moral Sentiments*. Veblen 1899 *Theory of the Leisure Class*. Schumpeter 1942 *Capitalism, Socialism and Democracy*. Hayek 1945 (*AER* 35:519). Sahlins 1972 *Stone Age Economics*. Frank 1985 *Choosing the Right Pond*; 1999 *Luxury Fever*.

Frederick, Loewenstein, O'Donoghue 2002 (*JEL* 40:351). Ainslie 1991 (*AER* 81:334); 2001 *Breakdown of Will*. Becker & Murphy 1988 (*JPE* 96:675). Kahneman & Tversky 1979 (*Econometrica* 47:263).

Volkow, Michaelides, Baler 2019 (*Physiol Rev* 99:2115). Tinbergen 1951 *Study of Instinct*. Barrett 2010 *Supernormal Stimuli*.

Frost & Hartl 1996 (*Behav Res Ther* 34:341). Steketee & Frost 2014.

Kindleberger & Aliber 2015 *Manias, Panics, and Crashes*. Minsky 1986.

Bostrom 2014 *Superintelligence*; 2012 (*Minds and Machines* 22:71). Omohundro 2008 "Basic AI Drives."

Krakovna 2018 specification gaming list. DeepMind 2020 specification gaming blog. Bondarenko et al. 2025 (arXiv:2502.13295). METR 2025 reward hacking blog.

---

## I. Ego-specific literature (cross-ref File 2 §3)

James 1890 *Principles of Psychology* ch X. Freud 1923 *The Ego and the Id*. Mead 1934 *Mind, Self, and Society*. Goffman 1959 *Presentation of Self*. Metzinger 2003 *Being No One*; 2009 *The Ego Tunnel*.

Raichle et al. 2001 DMN (*PNAS* 98:676). Buckner, Andrews-Hanna, Schacter 2008 (*Ann NYAS*).

Baumeister "The Self" 1998 *Handbook of Social Psychology*. Kernis 2003 (*Psych Inquiry*).

McAdams & McLean 2013 (*Curr Dir Psych Sci* 22:233). McAdams 1985 *Power, Intimacy, and the Life Story*.

**Tracy & Robins 2007** (*JPSP* 92:506) authentic vs hubristic pride. Tracy, Cheng, Robins, Trzesniewski 2009/2011 (*J Personality*).

**Henrich & Gil-White 2001** (*Evol Hum Behav* 22:165) prestige vs dominance. Cheng et al. 2013 (*JPSP* 104:103); McClanahan, Maner, Cheng 2022 (*PSPB*).

Dunbar 1992 social brain hypothesis (*J Hum Evol* 22:469); 2024 (*Ann Hum Biol*).

Wilson & Daly 1985 young male syndrome (*Ethol Sociobiol* 6:59); Daly & Wilson 1988 *Homicide*.

Bellezza, Paharia, Keinan 2017 (*J Consumer Research*) "Conspicuous Consumption of Time."

**Baumeister, Smart, Boden 1996** (*Psych Review* 103:5) threatened egotism. Bushman & Baumeister 1998 (*JPSP* 75:219).

Kruger & Dunning 1999 (*JPSP* 77:1121).

Johnson & Fowler 2011 (*Nature* 477:317) evolution of overconfidence.

Trivers 2011 *The Folly of Fools*.

Twenge & Campbell 2009 *The Narcissism Epidemic*; Twenge 2017 *iGen*. DSM-5-TR 2022 NPD criteria.

Ryan & Deci 2000 SDT (*Am Psychol* 55:68). Dweck 2006 *Mindset*; Dweck & Leggett 1988 (*Psych Review* 95:256).

Bai et al. 2022 Constitutional AI; Anthropic 2025 "Claude's Constitution."

Greenblatt et al. 2024 (arXiv:2412.14093). Meinke et al. 2024 (arXiv:2412.04984).

Tourish 2013 *Dark Side of Transformational Leadership*.

---

## J. Biases-specific literature (cross-ref File 2 §4)

Tversky & Kahneman 1974 (*Science* 185:1124). Kahneman 2011 *Thinking, Fast and Slow*.

Tversky & Kahneman 1973 availability (*Cog Psych* 5:207). Kahneman & Tversky 1979 prospect theory (*Econometrica* 47:263). Strack & Mussweiler 1997 anchoring (*JPSP* 73:437).

Samuelson & Zeckhauser 1988 status quo (*JRiskU* 1:7). Arkes & Blumer 1985 sunk cost (*OBHDP* 35:124). Eswaran & Neary 2014 evolutionary sunk cost.

Fischhoff 1975 hindsight (*JEP:HPP* 1:288). Lerner 1980 *Belief in a Just World*; Bègue & Bastounis 2003 (*JPSP*). Ross 1977 FAE (*AESP* 10:173). Langer 1975 illusion of control (*JPSP* 32:311).

**Gigerenzer & Goldstein 1996** (*Psych Review* 103:650). Borges, Goldstein, Ortmann, Gigerenzer 1999 recognition heuristic stocks. Goldstein & Gigerenzer 2002 (*Psych Review* 109:75). Gigerenzer 2000 *Adaptive Thinking*; 2008 *Rationality for Mortals*.

**Haselton & Buss 2000** (*JPSP* 78:81). McKay & Dennett 2009 (*BBS* 32:493). Nesse 2001 smoke-detector (*Ann NYAS* 935:75); 2019 (*Evol Med Pub Health*).

Simon 1955 (*QJE* 69:99); 1976 procedural rationality.

**Mercier & Sperber 2011** (*BBS* 34:57); 2017 *The Enigma of Reason*.

Sharot 2011 (*Curr Biol* 21:R941); *The Optimism Bias*. Alloy & Abramson 1979 (*JEP:G* 108:441). Taylor & Brown 1988 (*Psych Bull* 103:193).

Tajfel et al. 1971 (*Eur J Soc Psych* 1:149). Choi & Bowles 2007 (*Science* 318:636); Bowles & Gintis 2011 *A Cooperative Species*. Fehr & Gächter 2002 (*Nature* 415:137).

Friston 2010 (*Nat Rev Neurosci* 11:127). Knill & Pouget 2004 (*TINS* 27:712). Clark 2013 (*BBS* 36:181). Tenenbaum et al. 2011 (*Science* 331:1279). Geman, Bienenstock, Doursat 1992 (*Neural Computation* 4:1).

Allport 1954 *Nature of Prejudice*. Staub 1989 *Roots of Evil*; Waller 2002 *Becoming Evil*. Shiller 2000 *Irrational Exuberance*; Akerlof & Shiller 2009 *Animal Spirits*. Brotherton 2015 *Suspicious Minds*; van Prooijen & van Vugt 2018 (*PPS* 13:770).

Stanford HAI 2025 political bias. Manhattan Institute 2024. Rozado 2024 (*PLOS ONE*). Sharma et al. 2023 (arXiv:2310.13548). "How RLHF Amplifies Sycophancy" (arXiv:2602.01002). "Linear Probe Penalties Reduce LLM Sycophancy" (arXiv:2412.00967).

---

## K. Bibliography note

Every citation in this file has been used in xclov's design synthesis (File 1) or drives spec (File 2), or appears as counter-evidence / attack literature in File 4. The eight load-bearing citations verified during the original research synthesis:

1. **Park et al. 2023 Generative Agents** — https://arxiv.org/abs/2304.03442
2. **Akers & Frankland 2014** — Science 344:598, DOI 10.1126/science.1248903
3. **Nguyen, Li, Bui, Turner 2018 VCL** — https://arxiv.org/abs/1710.10628
4. **van de Ven et al. 2020** — Nature Comms 11:4069, DOI 10.1038/s41467-020-17866-2
5. **Behrouz, Zhong, Mirrokni 2024 Titans** — https://arxiv.org/abs/2501.00663
6. **Greenblatt et al. 2024 Alignment Faking** — https://arxiv.org/abs/2412.14093
7. **Hubinger et al. 2024 Sleeper Agents** — https://arxiv.org/abs/2401.05566
8. **Serapio-García et al. 2023 Personality in LLMs** — https://arxiv.org/abs/2307.00184

These plus Tracy & Robins 2007 (authentic vs hubristic pride), McClelland-McNaughton-O'Reilly 1995 (CLS), Tenenbaum et al. 2011 (hierarchical Bayes), Tononi & Cirelli 2014 (SHY), Walker & van der Helm 2009 (overnight therapy), Hoel 2021 (Overfitted Brain Hypothesis), Mandeville 1714 + Smith 1776 + Hayek 1945 (greed as engine), Haselton & Buss 2000 (Error Management Theory), Gigerenzer & Goldstein 1996 (ecological rationality), and the Panksepp/Damasio/Friston neuroscience triad are the spine of the xclov design rationale.
