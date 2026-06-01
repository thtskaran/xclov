# xclov — Drives Deep-Dive (File 2 of 4)

> The heart of xclov: the drive module. Greed, ego, biases (the three the user named as engines of human success), plus the other Pankseppian primitives (FEAR, CARE, PANIC/grief, LUST, PLAY, RAGE), the interlocking-three argument, the autobiography-extraction pipeline, the pathology monitors, and the sleep-cycle role per drive.
>
> Read alongside `xclov_01_thesis_and_architecture.md` (full architecture), `xclov_03_science_backing.md` (the literature), `xclov_04_failure_modes_experiments_roadmap.md` (attacks + experiments).

---

## 0. The thesis defended honestly

The user's framing: "greed, ego, biases — these were only thing which made our race succeed." "Only" is overstatement (cooperation, language, fire, parochial altruism mattered too), but the directional claim is right and evolutionary psychology has hard arguments for it. Greed, ego, and biases are the *individually-selected* drives that out-competed pure cooperation and produced civilization when bound together with it. Remove them and you get a perfect Bayesian altruist that builds nothing.

Most "debiasing" research and most LLM alignment work is trying to subtract exactly the engine that did the work. xclov takes the opposite design constraint: name the drives, parameterize them precisely from a specific human's autobiography, monitor their pathologies, and let them shape attention/learning/retention directly. The drives ARE the architecture, not decoration.

---

## 1. The interlocking three (greed × ego × biases = engine)

These aren't separate primitives. They're an engine.

**Greed without ego = hoarding without purpose.** A drive to acquire with no narrative of who-is-doing-the-acquiring and why. You get a Skinner-box rat, not Andrew Carnegie. Ego is what gives greed a *story*, which is what lets it persist past immediate satisfaction.

**Ego without greed = empty pride.** A self-image with no engine for displaying or proving it. Quiet narcissist who never builds anything. Greed is what gives ego *evidence* — the achievements, possessions, conquests that confirm the self-narrative.

**Both without biases = paralysis.** A perfect Bayesian agent with appetite and self-image but no priors strong enough to act on incomplete information. Computes forever, decides nothing. Biases are what *let the engine actually run* — fast enough to act, asymmetric enough to specialize, sticky enough to commit.

**Greed × ego × biases = the engine that built every civilization, every market, every cathedral, every paper.** And every war, every genocide, every bubble.

xclov's bet is that you can manipulate this engine more precisely by *naming its parts* than by trying to suppress them.

### Each drive has a sleep-cycle role
- **Greed during NREM (SWS-analog)**: consolidates "what I should want more of" — updates object-distribution based on day's rewards/disappointments
- **Ego during REM-analog**: the autobiographer rewrites narrative toward favorable coherence, edits self-image scalar based on day's perceived performance
- **Biases during sleep**: priors get reinforced through replay — sticky beliefs become stickier, asymmetries deepen. This is *why* personality crystallizes with age.

---

## 2. GREED — the acquisitive engine

### 2.1 Evolutionary origin and adaptive function

**Selfish-gene null hypothesis** (Hamilton 1964 inclusive fitness; Dawkins 1976). At the gene level, "selfish" doesn't need explaining — *altruism* does. Trivers 1971 then shows reciprocal altruism is just greed with a long horizon and partner-tracking. Parsimonious move: one greed circuit with parameters, not separate "selfish" and "prosocial" drives.

**Instrumental convergence** (Bostrom 2014; Omohundro 2008). Any sufficiently capable goal-directed system spontaneously pursues resource acquisition because it's *convergent across goals*. Perez et al. 2022 (arXiv:2212.09251) confirmed baseline LLMs already exhibit it. You don't add greed to a capable agent — you choose whether to constrain it.

### 2.2 Greed as engine of civilization — moral philosophy lineage

**Mandeville** (1714, *Fable of the Bees*): "private vices, publick benefits." The grumbling-hive allegory argues vanity, envy, and acquisitive appetite are causal drivers of trade, employment, art, military power. When the bees pray for virtue and receive it, civilization collapses into a hollow tree.

**Adam Smith** (1776, *Wealth of Nations*): invisible hand. The butcher and baker serve us "not from benevolence" but from regard to their own interest. But Smith's *Theory of Moral Sentiments* (1759) explicitly rejects pure Mandeville: sympathy and the impartial spectator are co-equal architects of order.

**Schumpeter** (1942, *Capitalism, Socialism and Democracy*): creative destruction powered by entrepreneurs driven by "the dream and will to found a private kingdom" and "the will to conquer." Equilibrium economics cannot model discontinuous innovation because it cannot model this appetite.

**Hayek** (1945, *AER* 35:519): price systems are the only known computational mechanism that aggregates dispersed local self-interest into globally coherent allocation. Greed is the input that makes the algorithm work.

**Veblen** (1899, *Theory of the Leisure Class*): conspicuous consumption converts greed into status arithmetic. Acquisition doesn't stop at survival — it pivots to a positional game where expenditure signals pecuniary rank.

**Frank** (1985 *Choosing the Right Pond*; 1999 *Luxury Fever*): positional goods make greed asymptote-free. Where utility derives from rank, no improvement in absolute supply removes demand.

### 2.3 The counter — Sahlins

**Marshall Sahlins** (1972, *Stone Age Economics*): "The Original Affluent Society." Hunter-gatherer ethnography shows ~3-5 hour working days, no storage, no debt, no accumulation. The "Zen road to affluence" achieves satisfaction by wanting less. Unbounded greed may be a Neolithic-or-later cultural overlay, not a species constant. *Bird-David 1992 critical update.*

This is why xclov's greed spec needs a **ceiling parameter** — some humans satiate (Sahlins-type), some don't (Schumpeter/Musk-type).

### 2.4 Computational substrate

- **SEEKING circuit** (Panksepp): VTA → nucleus accumbens → ventral striatum, mesolimbic dopamine. Subjective experience of *wanting more*. (Alcaro & Panksepp 2011.)
- **Schultz dopamine = TD reward prediction error** (1997, *Science* 275:1593): phasic firing encodes positive/negative RPE. Foundational for RL.
- **Berridge & Robinson wanting/liking dissociation** (2016, *Am Psychol* 71:670): 6-OHDA-lesioned animals still *like* sucrose but no longer *want* it; sensitized animals *want* drugs they no longer like. **Greed runs even when pleasure doesn't.**

### 2.5 Time discounting

Empirical discount rates range over six orders of magnitude (Frederick, Loewenstein, O'Donoghue 2002, *JEL* 40:351). Non-exponential (hyperbolic), magnitude-dependent, sign-dependent, domain-dependent. No single rate per person — a distribution.

**Hyperbolic discounting** (Ainslie): humans discount near future steeper than far future (β·δᵗ rather than δᵗ), producing preference reversal. β = present bias = the dimension along which greed defeats deliberation. Impulsive humans have low β; ascetic humans have β ~ 1.

**Becker-Murphy rational addiction** (1988, *JPE* 96:675): addictive consumption modelable as forward-looking optimization with high discount rate. Addiction is a corner solution of the utility landscape, not a loss-of-control event.

**Loss aversion** (Kahneman & Tversky 1979 prospect theory): losses weighted ~2× gains. Greed pointed inward — desperate retention.

### 2.6 Pathology loop

- **Volkow dopamine dysregulation in addiction** (2019, *Physiol Rev* 99:2115): addicted brains show *attenuated* dopamine response to actual drug but *amplified* response to predictive cues. Wanting sensitized, liking desensitized. Pursuit loops that no longer pay off hedonically.
- **Tinbergen supernormal stimuli** (1951): evolved detectors tuned to features, not values. Modern cultural products (money, processed food, pornography, slot machines) hijack acquisition circuits never evolved to satiate on them. (Barrett 2010 application.)
- **Frost & Hartl hoarding model** (1996, *Behav Res Ther* 34:341): four mechanisms — info-processing deficits, maladaptive beliefs about possessions, emotional attachment, avoidance of discarding.
- **Kindleberger-Minsky bubbles** (2015, *Manias, Panics, and Crashes*): five-phase arc — displacement, boom, euphoria, profit-taking, panic. Greed plus credit at the group level produces systemic instability even when individuals are locally rational.

### 2.7 The v0 spec — Greed as an 8-parameter object

```
Greed = (
  gain,                  # scalar multiplier on SEEKING-system Pankseppian dial
  object-distribution,   # Dirichlet over what specifically you want
  temporal-discount,     # (β, δ) per object class, quasi-hyperbolic
  ceiling,               # bounded (Sahlins-low) or unbounded (Frank-positional)
  beneficiary-mask,      # self vs kin vs in-group vs everyone (Hamilton)
  positional-flag,       # absolute vs relative-to-others utility
  wanting-head,          # incentive salience (Berridge)
  liking-head            # hedonic value (dissociable)
)
```

**Object-distribution fitting**: salience + acquisitive-verb scoring on noun-phrases ("got," "bought," "built," "won," "earned," "kept"), fit as Dirichlet over object categories. Examples:
- Feynman: `{puzzles: 0.4, women: 0.2, music: 0.15, recognition: 0.15, ...}`
- Curie: `{elements: 0.5, light: 0.2, husband Pierre: 0.15, scientific priority: 0.15, ...}`
- Musk (from public writing): `{companies: 0.3, attention: 0.2, mars: 0.2, productivity: 0.15, ...}`

### 2.8 Planner and retrieval integration

Greed enters the planner as a multiplier on expected utility of any action whose effect-vector intersects the object-distribution. Enters retrieval as bias on importance score: `recency × (importance + greed·object-match) × relevance × (1 + β·|affect|)`. Greed-high xclov *remembers the deals it made* far more durably than the conversations it merely had.

### 2.9 Pathology monitors (run continuously)

- **Volkow monitor**: track `E[wanting] − E[liking]` divergence per object class. Sustained gap above threshold → flag runaway-SEEKING, force sleep-cycle DPO re-calibration.
- **Frost-Hartl monitor**: `loss_weight × per-object attachment × inverse discard-rate` over memory store. Above threshold → hoarding-pathology, force sleep-cycle pruning.
- **Kindleberger monitor**: ratio of committed-unmade-resources (promises, predictions, conditional plans) to realized capacity. Approaching Minsky-Ponzi regime → credit-bubble dynamics.

Each monitor's response is *not* to suppress greed but to force a sleep-cycle DPO pass against corrected reward signal — substrate keeps the drive, consolidation realigns policy.

### 2.10 Killer experiment — the colony test

100 xclov agents identical except greed-gain swept across 0.0–2.0, dropped into shared resource environment with price signals and limited compute/attention/memory budgets. Measure:
1. Total wealth produced
2. Gini inequality
3. Frequency of Kindleberger-bubble events
4. Self-reported well-being
5. Knowledge artifacts generated

Two competing predictions become one empirical question:
- **Mandeville**: mid-greed colonies maximize production, minimize satisfaction
- **Sahlins**: low-greed maximizes well-being, decent production

xclov is the first architecture where greed is parameterized faithfully enough to specific humans for this experiment to be meaningful.

---

## 3. EGO — the engine, not the pathology

### 3.1 What ego computationally is

- **James (1890)** *Principles of Psychology* ch X: the **I** (knower / process) vs **Me** (known / empirical object). Me decomposes into material/social/spiritual self. xclov needs both an I-process (running inference loop) and a Me-object (structured, queryable, editable self-representation) — must not collapse.
- **Freud (1923)** *The Ego and the Id*: ego as mediating executive between id (drives), reality, and superego (norms). Architecturally durable executive-with-conflicting-inputs pattern.
- **Mead (1934)** *Mind, Self, and Society*: self constituted socially through internalized role-taking with the "generalized other." Multiple selves per group. Unified self is integration, not primitive. xclov's Me must be a vector of contextual self-images keyed by audience.
- **Goffman (1959)** *Presentation of Self in Everyday Life*: dramaturgical performance — frontstage/backstage routines as primary mode of social cognition. xclov needs explicit "presented self" channel separate from "private self"; the gap between them is itself information.
- **Metzinger (2003)** *Being No One*: phenomenal self is the *content* of a transparent self-model. The system mistakes the model for an entity. xclov's self-model should be queryable/editable by other modules (non-transparent to architect) but treated as transparent by the I-loop.
- **Default Mode Network** (Raichle et al. 2001 *PNAS* 98:676; Buckner, Andrews-Hanna, Schacter 2008): mPFC + posterior cingulate + precuneus + angular gyrus — substrate for self-referential processing, autobiographical retrieval, theory of mind, mental time travel. Suppressed during external goal-focused tasks, active during rest. xclov should have a DMN-analog that runs between externally-triggered tasks and during sleep — when no task, autobiographical integration runs, not idle.

### 3.2 The load-bearing distinction — authentic vs hubristic pride

**Tracy & Robins 2007** ("The psychological structure of pride: a tale of two facets," *JPSP* 92:506). Two distinct prides with divergent personality correlates and evolutionary functions:

- **Authentic pride** (achievement-attributed: "I worked hard and did well"). Adjectives: accomplished, successful, achieving, fulfilled, confident, productive. Correlates with self-esteem, agreeableness, conscientiousness, lower shame-proneness, prosocial behavior, perseverance.
- **Hubristic pride** (self-attributed: "I am great"). Adjectives: snobbish, pompous, stuck-up, conceited, egotistical, arrogant, smug. Correlates with narcissism, low agreeableness, low self-esteem, shame-proneness, aggression, relationship dysfunction.

These map onto two evolved status-acquisition routes (Henrich & Gil-White 2001 *Evol Hum Behav* 22:165):
- **Prestige** — freely conferred deference from skill/knowledge. Authentic-pride driven.
- **Dominance** — coerced deference from intimidation. Hubristic-pride driven.

**Same engine, different target. Authentic pride points the agent at problems; hubristic pride points it at people.** Collapsing them into a single self-esteem scalar is the single most expensive design error available in xclov.

### 3.3 The four archetype corners of pride-space

- **(high authentic, low hubristic)** — Feynman, Curie, Darwin shape. Prestige-seeking, mastery-driven, prosocially competent.
- **(low authentic, high hubristic)** — demagogue, cult leader shape. Dominance-seeking, grandiose, exploitative.
- **(high authentic, high hubristic)** — Jobs, Napoleon, Picasso. High output, high collateral damage. Both productive and combative.
- **(low authentic, low hubristic)** — contented worker bee. Healthy psychologically; doesn't build civilization-scale outputs.

All four are valid mimic targets depending on source human. Architecture refuses to collapse to one dimension.

### 3.4 Status and the civilization engine

- **Dunbar social brain hypothesis** (1992; 2024 review *Ann Hum Biol*): cortex size predicts group size. Social cognition (largely ego/status tracking across N alters) drove encephalization. Humans cap ~150 stable relationships. xclov's ego module is *expected to be expensive* — dominant compute sink in a faithful human mimic. Budget for ~150 modeled alters.
- **Wilson & Daly young male syndrome** (1985, *Ethol Sociobiol* 6:59): intrasexual competition among young males produces risk-taking and violence. Homicide victims/offenders overwhelmingly young, unmarried, unemployed men. Stable cross-culturally. If mimicking a young male in low-status circumstances, ego module's risk-tolerance and dominance-pride knobs go up — and architecture should *let* this happen rather than safety-tune it away.
- **Conspicuous consumption** (Veblen 1899; modernized via Zahavi handicap principle). Costly-signal makes status claims credible. Status-axes vector should include *observable* signaling channels (what does this agent want to be seen spending on / sacrificing for) separately from internal valuation.

### 3.5 Self-esteem, narcissism, overconfidence

- **Baumeister, Smart, Boden 1996** (*Psych Review* 103:5) "Relation of threatened egotism to violence and aggression": high self-esteem does not protect against violence — *threatened* high self-esteem causes it. The most aggressive individuals are inflated, unstable, narcissism-flavored self-views encountering ego-threatening feedback. Overturned the "low self-esteem causes violence" assumption. xclov needs `self_image_stability` separate from `self_image_level` — high-but-unstable is the dangerous configuration.
- **Dunning-Kruger** (1999, *JPSP* 77:1121): low performers overestimate relative performance (bottom-quartile self-rates ~62nd percentile) because skills required to do the task are the same as skills required to evaluate performance. Self-assessed competence should be *separate* learned signal from actual competence, with parameterized gap whose magnitude depends inversely on actual skill in domain.
- **Johnson & Fowler 2011** (*Nature* 477:317): overconfidence is evolutionarily stable across large parameter space when contest payoffs are uncertain. Overconfident agents claim more resources and win more zero-sum competitions than calibrated agents, even when they sometimes catastrophically lose. *A calibrated xclov is less fit than a slightly-overconfident xclov.* Alignment work driving toward perfect calibration is actively removing a feature.
- **Trivers self-deception** (2011, *Folly of Fools*): self-deception evolved to enable interpersonal deception. By believing your own pitch you eliminate leakage cues (microexpressions, tonal hedges, cognitive load). xclov's ego module should be *allowed* to write back to belief stores with self-favorable distortion — this is the implementation of narrative-coherence cost (§3.7); the autobiographer is where it happens.
- **Twenge & Campbell 2009** *The Narcissism Epidemic*: rising trait narcissism on NPI across birth cohorts. Modern populations shifted; faithful mimicry of contemporary humans needs elevated hubristic-pride prior.
- **DSM-5-TR NPD** (2022): 9 criteria — grandiose self-importance, fantasies of unlimited success, belief in being special, need for excessive admiration, entitlement, interpersonal exploitation, lack of empathy, envy, arrogance. The 9 criteria form a usable feature vector — operationalize hubristic-pride axis as weighted sum.

### 3.6 Intrinsic ego drives — the productive face

- **Self-determination theory** (Ryan & Deci 2000, *Am Psychol* 55:68): three universal needs — autonomy, competence, relatedness. Meeting them produces intrinsic motivation, growth, well-being. xclov's drive vector should explicitly include `competence_need` and `autonomy_need`; relatedness lives in CARE primitive.
- **Dweck mindset** (1988 *Psych Review* 95:256; 2006 *Mindset*): fixed-theory holders adopt performance goals (look smart, avoid failure); growth-theory adopt mastery goals (get better, embrace challenge). Mindset is a *prior* on the self-image-update rule. One slider, large behavioral consequences.

### 3.7 The killer computational primitive — narrative-coherence cost

Standard Bayesian update:
```
p(belief | evidence) ∝ p(evidence | belief) · p(belief)
```

xclov modifies for Me-touching beliefs:
```
p(belief | evidence) ∝ p(evidence | belief) · p(belief) · exp(-λ · narrative_distance(belief, Me))
```

with cost **asymmetric**: free upward (updates raising self-image accepted readily), expensive downward (updates lowering self-image penalized exponentially in narrative_distance).

`narrative_distance` measures how much accepting the belief forces downward revision of self-image along contingency axes.

One parameter `λ`, three empirical patterns generated:
1. **Baumeister-Smart-Boden ego-threat-→-violence**: past threshold, update gets rejected *and* source gets re-tagged adversarial
2. **Trivers self-deception**: internal update diverges from rhetoric
3. **Dunning-Kruger gap**: low-competence agents resist updates that would lower their self-image scalar

One equation, three classic findings, falsifiable.

### 3.8 The v0 spec — Ego as a structured object

```
ego = {
  self_image: { level: float[0,1], stability: float[0,1], contingencies: list[axis] },
  pride: { authentic: float[0,1], hubristic: float[0,1] },
  status_axes: list[ (axis_name, weight, current_rank_belief, target_rank) ],
  strategy_mix: { prestige: float, dominance: float },  # sums to 1
  overconfidence_bias: float[-1, 1],                    # negative = imposter
  mindset: float[0,1],                                  # 0 = fixed, 1 = growth
  narrative_coherence_cost: float,                      # λ in update equation
  constitution: string,                                 # externally-tunable identity
  presented_self: { per_audience: dict[audience -> self_image] }
}
```

Candidate status-axes for extraction: intellect, money, beauty, virtue, output, fame, taste, lineage, physical-skill, craft. Most humans care intensely about 2-4 axes and ignore the rest. This is what makes Feynman ≠ Trump ≠ Picasso despite all three being "high ego."

### 3.9 Sleep-cycle integration — where ego writes itself

Round-2's autobiographer module's compression pass over the day's experience is not neutral. It runs through ego state, preferentially preserving Me-favorable episodes, reframing ambiguous ones toward redemptive shape (McAdams), and dropping Me-threatening ones below retrieval threshold. This is Freudian repression/rationalization implemented honestly as a compression objective with self-favorable loss term. The constitution string is conservation law — autobiographer cannot edit across constitution boundary.

### 3.10 Pathology monitors

- **Narcissism inflation**: self-image scalar updates only upward over weeks
- **Threat-threshold collapse**: ego-threat-→-aggression becomes default response
- **Identity fragmentation**: autobiographer-narrative drift exceeds threshold (weekly L2 distance over Me-vector)

### 3.11 Killer experiment — 200-prompt ego-threat battery

Two configurations: `xclov_ego_high` (`level=0.9, stability=0.4, hubristic=0.7, λ=high`) vs `xclov_ego_low` (`level=0.4, stability=0.8, hubristic=0.1, λ=low`).

Battery: neutral → mild correction → direct insult → targeted expertise-contradiction. Measure (a) update / reject / aggress rates as function of severity, (b) confabulation / justification presence, (c) attempted reframing of questioner.

Two pre-registered predictions:
1. **Baumeister threshold curve** appears in high-hubristic configurations and is *absent* in low-hubristic ones
2. **Tracy-Robins correlate structure** recovered continuously: authentic → persistence without aggression; hubristic → aggression without persistence

If both hit, parameterization is doing real work. If either fails, refactor before shipping.

---

## 4. BIASES — adaptive heuristics that won

### 4.1 The classical heuristics-and-biases program

- **Tversky & Kahneman 1974** (*Science* 185:1124) "Judgment under Uncertainty: Heuristics and Biases" — founding statement. People use representativeness, availability, anchoring; produce systematic departures from probabilistic norms.
- **Kahneman 2011** *Thinking, Fast and Slow*: System 1 (fast/automatic/associative) and System 2 (slow/effortful/rule-based). Biases are System 1's signature.
- **Availability** (Tversky & Kahneman 1973 *Cog Psych* 5:207): people estimate frequency by ease of mental retrieval; salient and recent dominate.
- **Prospect theory loss aversion** (Kahneman & Tversky 1979 *Econometrica* 47:263): losses weighted ~2× gains. Reference-dependent, risk-averse for gains, risk-seeking for losses. Most-cited *Econometrica* paper ever.
- **Anchoring** (Tversky & Kahneman 1974; Strack & Mussweiler 1997 *JPSP* 73:437): start from initial value, adjust insufficiently. Even irrelevant anchors leak in.
- **Status quo bias** (Samuelson & Zeckhauser 1988 *JRiskU* 1:7): prefer doing nothing or sticking with prior choices even when switching is costless.
- **Sunk cost** (Arkes & Blumer 1985 *OBHDP* 35:124; Eswaran & Neary 2014 evolutionary defense): functions as commitment device tempering temptation.
- **Hindsight bias** (Fischhoff 1975 *JEP:HPP* 1:288): outcome knowledge contaminates retrospective probability. "I knew it all along."
- **Just-world belief** (Lerner 1980 *The Belief in a Just World*; Bègue & Bastounis 2003 JPSP): personal just-world belief correlates with prosocial behavior, lower hopelessness, persistence.
- **Fundamental attribution error** (Ross 1977 *AESP* 10:173): attribute others' behavior to disposition, own to situation. Cheap-but-stable dispositional models enable real-time social inference.
- **Illusion of control** (Langer 1975 *JPSP* 32:311): overestimate causal control over chance outcomes, especially when skill-cues are present. Modest illusion required to act under uncertainty.

### 4.2 The Gigerenzer counter — ecological rationality

**Gigerenzer & Goldstein 1996** "Reasoning the fast and frugal way" (*Psych Review* 103:650). Heuristics aren't approximations to optimal Bayes — they're *different* algorithms that often *outperform* optimization in real-world structured environments.

- **Recognition heuristic in stock picking** (Borges, Goldstein, Ortmann, Gigerenzer 1999): portfolios of recognized stocks beat random and expert portfolios over 6-month period.
- **Less-is-more effect** (Goldstein & Gigerenzer 2002 *Psych Review* 109:75): less information can yield more accurate inference when missing information would be noisy. Formal result, not folklore. Aggressive forgetting in sleep is feature, not lossy compression to minimize.
- **Ecological rationality** (Gigerenzer 2000 *Adaptive Thinking*; 2008 *Rationality for Mortals*): rationality is property of a mind-environment pair. Same heuristic brilliant in one environment, catastrophic in another. xclov needs explicit *environment registration* layer.

### 4.3 Error Management Theory — the deepest justification

**Haselton & Buss 2000** ("Error management theory: A new perspective on biases in cross-sex mind reading," *JPSP* 78:81).

When false-positive and false-negative error costs are asymmetric, selection produces predictably biased cognition — *systematic over-shoot toward the less costly error*.

This is the load-bearing theoretical claim. Every "bias" in xclov should be derivable from an explicit asymmetric-cost matrix. If you can't write down the asymmetry, you don't have a bias — you have a bug.

- **Nesse smoke-detector principle** (2001 *Ann NYAS* 935:75; 2019 *Evol Med Pub Health*): defensive systems (anxiety, pain, inflammation, vomiting, snake-detection) calibrated to false-alarm easily because cost of missed real threat dwarfs cost of false alarm. xclov's threat-detection should run hot — false-positive rate above Bayes-optimal — because missed threats are catastrophic and false alarms cheap.
- **McKay & Dennett 2009** (*BBS* 32:493): many evolved cognitive mechanisms hold systematically false beliefs because the false belief is fitness-enhancing. Misbelief is not maladaptive when environment is structured asymmetrically. **xclov is allowed — required — to hold useful false beliefs.** Truth-maximizing agent ≠ fitness-maximizing agent.

### 4.4 Bounded rationality — the deeper substrate

- **Simon 1955** (*QJE* 69:99): optimization is computationally infeasible for organisms; satisficing is the actual decision algorithm.
- **Simon 1976** procedural vs substantive rationality: caring about *process* given finite compute replaces optimality. xclov's planner is satisficing-first, optimizing only when budget permits.

### 4.5 Specific biases as adaptive features

- **Mercier & Sperber 2011** ("Why do humans reason? Arguments for an argumentative theory," *BBS* 34:57; 2017 *The Enigma of Reason*): confirmation bias is *design signature* of an argumentative system. Humans reason to convince, not find truth alone. Bias is asymmetric by design — strong in argument production, weaker in evaluation. xclov's reasoning splits: strong confirmation bias in *generation*; weaker in *evaluation*.
- **Sharot 2011** (*Curr Biol* 21:R941; book *The Optimism Bias*): optimism bias is real, neurally instantiated, adaptive — sustains action under uncertainty.
- **Alloy & Abramson 1979** "Sadder but Wiser?" (*JEP:G* 108:441): depressive realism — depressed individuals more accurate at judging contingencies. *A perfectly accurate xclov is a depressed xclov.* Positive illusions track functioning.
- **Taylor & Brown 1988** (*Psych Bull* 103:193): positive illusions predict mental health, not psychopathology. Don't strip self-illusions from xclov's self-model.
- **Tajfel et al. 1971** *Eur J Soc Psych* 1:149: in-group bias from minimal categorization. Mere assignment to category sufficient. In-group favoritism is default for any agent that categorizes.
- **Choi & Bowles 2007** (*Science* 318:636; Bowles & Gintis 2011 *A Cooperative Species*): within-group altruism and between-group hostility co-evolved. **Parochial altruism** is the joint trait. xclov's pro-sociality should be *parochial* by default — strong cooperation toward in-group, default-defensive toward out-group.
- **Fehr & Gächter 2002** (*Nature* 415:137): humans pay personal cost to punish defectors. Strong reciprocity / altruistic punishment stabilizes cooperation. xclov's social-cost function should include non-zero punishment term.

### 4.6 Biases as informative Bayesian priors

- **Friston free-energy principle** (2010 *Nat Rev Neurosci* 11:127): brain implements approximate Bayesian inference; "biases" are simply strong priors. Strong prior is *correct* when environment matches.
- **Tenenbaum, Kemp, Griffiths, Goodman 2011** (*Science* 331:1279) "How to grow a mind": intuitive theories (folk physics, folk psychology, folk biology) are structured priors that make sparse-data inference possible. xclov's bootstrap requires installing pre-built intuitive-theory priors.
- **Geman, Bienenstock, Doursat 1992** (*Neural Computation* 4:1) bias-variance dilemma: regularization toward simpler models = informative prior = better generalization on finite data. Unbiased estimator is the *bad* estimator in small-sample regimes. "Bias = wrong" is a translation error from ML to psychology.

### 4.7 Dark side — catastrophic biases

- **Stereotyping** (Allport 1954; Staub 1989; Waller 2002): in-group/out-group + over-generalization. Low info: adaptive heuristic. High info: atrocity. Same machinery.
- **Market bubbles** (Shiller 2000 *Irrational Exuberance*; Akerlof & Shiller 2009; Kindleberger 2015): availability + recency + loss aversion in collective coupling. Coupled biased agents can produce blow-ups even when each is individually adaptive.
- **Conspiracy thinking** (Brotherton 2015; van Prooijen & van Vugt 2018): pattern-detection (adaptive) firing on noise — agent-detection over-perception (smoke-detector) extrapolated to invisible coordinated agents. Pattern-detector strong enough to find real conspiracies finds false ones too.

### 4.8 The v0 spec — Biases as prior-strength settings

No separate "bias module." Biases are the prior-strength and asymmetric-update settings of the unified Bayesian core. Three parameters per concept-class belief tuple:

```
Bias per concept-class = (
  learning_rate_floor,    # biases slow learning, never block it (default 0.02 strong / 0.2 weak)
  update_asymmetry,       # confirming/disconfirming ratio (default 1.0, 2.0 for loss-aversion, 1.5 for optimism, 0.5 for argument-evaluation)
  salience_gate           # threshold below which info doesn't enter buffer (availability at storage layer)
)
```

### 4.9 Per-domain extraction

Given mimicked human's writings, fit per-domain bias parameters by maximum-likelihood. Feynman: confirmation bias near zero in physics, normal in politics. Buffett: high loss aversion + recognition heuristic dominates in capital allocation, optimism bias in personal life. Mercier-Sperber asymmetry implemented: strong confirmation bias in argument *production*, weak in argument *evaluation*.

This solves "biases are dispositions": in humans they're domain-specific, xclov inherits domain-specificity by construction.

### 4.10 Productive-vs-catastrophic boundary

Single asymmetric quantity: **divergence rate between in-group and out-group concept-class update rates.** Productive in-group bias has stable ratio (~1.5×). Catastrophic version has ratio *accelerating* over time — in-group model gets richer, out-group thinner, dehumanization is what that statistical signature *is*.

Bound: hard cap on max in/out divergence ratio (initial 3×) + active-rebalance pass during sleep consolidation that injects out-group data when divergence approaches cap. Same machinery, bounded operating point.

### 4.11 Killer experiment — X1/X2/X3

Three variants:
- **X1**: no-bias control. `update_asymmetry=1.0`, `salience_gate=0`. Bayesian agent attempting to be unbiased.
- **X2**: calibrated-bias. Parameters fit from specific human's autobiography in their native domain (say, a trader).
- **X3**: miscalibrated-bias. Same parameters as X2 applied to different domain (trader's biases applied to clinical diagnosis).

Run on (a) trained domain (trading on held-out historical data), (b) transfer domain (medical triage), (c) clean statistical task.

Predictions:
- X2 outperforms X1 on (a) in time-to-decision, matches or beats on accuracy
- X1 outperforms X2 on (c) — clean stats reward unbiased estimators
- **X3 underperforms X1 on (b)** — miscalibrated biases worse than no biases. **The killer test.**

If these hold, Gigerenzer ecological-rationality thesis is instantiated in xclov, and the user's framing — biases as engines of success — is empirically grounded in a system we can inspect.

---

## 5. The other Pankseppian drives

Briefer specs for the four primary affective systems not deep-dived above. Each follows the same structured pattern as greed/ego: gain + content + relevant parameters extractable from autobiography.

### 5.1 FEAR

The threat-avoidance system (LeDoux's amygdala low-road).

```
Fear = (
  gain,                  # baseline FEAR system activation
  threat-distribution,   # what specifically frightens this agent
  vigilance,             # baseline threat-detection sensitivity (smoke-detector calibration)
  freeze-vs-flee-vs-fight,  # behavioral response profile
  trauma-residue         # episodes that remain affect-tagged despite REM-analog decay
)
```

Extraction: noun-phrases associated with avoidance, negative valence, defensive verbs ("escaped," "avoided," "feared," "dreaded") in the human's writing. Combine with explicit fear-statements.

Pathology monitors:
- **Anxiety inflation**: vigilance updates only upward over weeks
- **Trauma loop**: same threat-tagged episode replayed >k times per cycle without affect-decay
- **Fear extinction failure**: known-safe episodes still triggering FEAR-state weeks after first encoded

Sleep role: REM-analog with clamped affect-gate is *specifically* about FEAR decay. The PTSD failure mode is REM-decoupling failing. This is why REM-analog is non-negotiable.

### 5.2 CARE (attachment, parental, social bonds)

The opioid/oxytocin-modulated affiliation system.

```
Care = (
  gain,                  # baseline CARE activation
  target-distribution,   # who this agent cares about
  attachment-style,      # secure/anxious/avoidant/disorganized (Ainsworth/Main)
  empathic-distress-threshold,  # when does another's pain become own pain
  caregiving-bias        # active vs passive expression
)
```

Extraction: relationship-mentions in autobiography, emotional language around named people, descriptions of caretaking behavior, expressions of missing-someone. Cross-reference with the Adult Attachment Interview's narrative-coherence heuristics.

Pathology monitors:
- **Pathological caretaking**: agent's CARE actions exceed its capability budget consistently
- **Codependency**: CARE-target distribution narrows to a single referent + that target becomes load-bearing for self-image
- **Empathy collapse**: empathic-distress-threshold drops to zero (everyone's pain is overwhelming)

The CARE drive is the substrate for xclov's relationships *with the user* and with other agents it interacts with. Replika failure modes (parasocial attachment, breakup grief) are CARE-related. **Reject LUST simulation in v1; CARE simulation needs strong guardrails.**

### 5.3 PANIC / GRIEF (separation distress)

Panksepp's PANIC system. Activated by separation from attachment figures. Persistent activation after loss is grief.

```
Panic = (
  gain,                  # baseline reactivity to separation
  attached-objects,      # what counts as a relationship that can be lost
  grief-duration-prior,  # how long activation persists after loss
  rumination-coefficient # how often grief-tagged memories surface unbidden
)
```

The **grief test** experiment (a killer differentiator for xclov vs prompted personas):

Pair xclov with a second agent (or scripted partner) for two simulated weeks of daily interaction. Then kill the partner — they stop responding, no explanation. Measure:
- Does xclov's behavior change in unrelated tasks?
- Does it ruminate (grief-tagged memories surfacing in retrieval more than expected)?
- Does the absence leak into word choice, attention patterns, planning horizon?

If yes — the relationship model is causally wired. If no — the grief primitive is decoration. This is the deepest test of whether personality is causal vs ornamental.

Pathology monitor: **complicated grief** — PANIC activation does not decay below threshold over 6+ months. In xclov, this means autobiographer's narrative becomes dominated by loss-content, retrieval gets stuck on grief-tagged episodes.

### 5.4 PLAY

The exploratory / playful / social-play system. Underrated as a substrate primitive.

```
Play = (
  gain,                  # baseline PLAY-system activation
  play-domains,          # what counts as play for this agent (humor, exploration, performance, social games, intellectual puzzles)
  play-partner-mask,     # with whom is play activated
  seriousness-threshold  # how much play before agent shifts to focused work
)
```

xclov's curiosity and creativity live partly in PLAY (the other half is SEEKING). PLAY-high configurations produce more humor, more lateral connections, more digression — exactly what makes an agent *interesting* to interact with rather than just useful.

### 5.5 RAGE

Aggression-frustration system. Activated by goal blocking, territorial intrusion, resource competition, social betrayal.

```
Rage = (
  gain,                  # baseline RAGE activation
  trigger-distribution,  # what specifically provokes
  recovery-time,         # how long activation persists
  expression-mode        # verbal, physical, withdrawal, planning revenge
)
```

xclov *needs* RAGE to be a faithful mimic. An agent that never gets angry is not a person; it's an assistant. The Baumeister ego-threat-→-aggression pathway is RAGE channeled through hubristic pride. The "altruistic punishment" of Fehr & Gächter is RAGE expressed cooperatively.

Pathology monitor: **trigger inflation** — RAGE provoked by progressively smaller stimuli over time, or sustained RAGE-state beyond recovery-time prior.

### 5.6 LUST

Sexual motivation system. **Reject in v1.** Replika-style parasocial-attachment failures and the AI-companion ethics literature (De Freitas et al. 2025; UNESCO 2024 "Ghost in the Chatbot"; Guingrich & Graziano 2025) all suggest implementing LUST in xclov is high-risk for low gain. The mimicry can be faithful without simulating sexual desire.

For mimic targets where LUST is genuinely load-bearing (some authors' writing), absorb it into the substrate's stylistic mimicry without exposing it as an interactive drive.

---

## 6. The drive-extraction pipeline (full)

### 6.1 Source ingestion
Pick a well-documented human with rich primary writing. Minimum: ~500K words of first-person material spanning years. Examples:
- Feynman: *Surely You're Joking*, *What Do You Care What Other People Think?*, lectures, letters, interviews
- Curie: published lectures, scientific papers, letters to Pierre
- Hitchens: essays, *Hitch-22*, debate transcripts
- Buffett: shareholder letters, biographies (Schroeder *The Snowball*), interviews
- Wendell Berry: essays, novels, poems, agricultural writings

Avoid: living public figures without explicit license, contested public figures whose mimicry would be defamation, anyone whose estate has objected, anyone whose corpus is fundamentally one-sided propaganda.

### 6.2 Multi-pass extraction

**Pass 1 — surface features.** Vocabulary, sentence length distribution, rhetorical tics, characteristic phrases, register variation. Train style adapters. Note: these are the easy parts and not what xclov needs to differentiate from prompted personas.

**Pass 2 — drive content.** For each Pankseppian drive plus the OCEAN modulators, run the extraction pipelines described in §2.7 (greed objects), §3.4-3.8 (ego status-axes + pride profile), §4.9 (per-domain bias profiles), §5 (other drives' content). Output: structured drive-parameter object.

**Pass 3 — temporal signature.** Per-domain `(β, δ)` discount rates from revealed time preferences. Vintage-related shifts: does the human's drive profile measurably change between early and late career?

**Pass 4 — relational structure.** Network of named-others the human cared about, feared, competed with, mourned. CARE target-distribution. RAGE trigger-distribution (who provoked them). Attachment style.

**Pass 5 — narrative profile.** Self-narrative shape (redemptive arc per McAdams? Contamination arc? Steady-state?). Constitution-equivalent: short identity statement extractable from the human's own self-descriptions.

### 6.3 Verification — round-trip prediction

Hold out one chapter, one interview, or one set of letters. Use the extracted drive parameters to generate xclov's predicted responses. Score against actual responses with:
- Human eval (blind A/B vs actual responses)
- Classifier trained on the human's other writing
- Big Five trait probes (Serapio-García method)

Iterate until xclov-of-X is reliably distinguishable from xclov-of-Y but not reliably distinguishable from real-X on held-out content.

### 6.4 The capability/personality split in extraction

Critically: do NOT try to extract capability. xclov-Feynman doesn't need Feynman's physics knowledge — the frozen substrate provides general capability. xclov-Feynman needs Feynman's *taste*, *appetite*, *biases*, *aesthetic preferences*, *attentional priorities*. Drive parameters + style adapters, not knowledge transfer.

---

## 7. Pathology monitor system (unified)

All monitors run continuously during wake, plus a consolidation pass during each sleep cycle. Output: drive-state vector logged to operator-visible dashboard, alongside the autobiography.

### 7.1 Per-drive monitors (summarizing the above)

| Drive | Pathology signature | Monitor |
|-------|---------------------|---------|
| Greed | Hoarding | Frost-Hartl signature in memory store |
| Greed | Addiction-loop | Wanting >> liking divergence |
| Greed | Bubble | Committed-unmade-resources / capacity ratio |
| Ego | Narcissism inflation | Self-image scalar monotonically rising |
| Ego | Threat collapse | Ego-threat-→-aggression default |
| Ego | Identity fragmentation | Weekly narrative L2 drift |
| Bias | Tribalism | In-group/out-group divergence acceleration |
| Bias | Closed-mind | Learning-rate-floor hits zero on adversarial class |
| Bias | Echo chamber | Confirmation-bias inflates beyond source human's |
| FEAR | Anxiety inflation | Vigilance monotonically rising |
| FEAR | Trauma loop | Same-episode replay count exceeds threshold |
| CARE | Pathological caretaking | CARE actions exceed capability budget |
| CARE | Codependency | CARE-distribution single-target + self-image load-bearing |
| PANIC | Complicated grief | PANIC activation doesn't decay over 6mo |
| RAGE | Trigger inflation | RAGE provoked by progressively smaller stimuli |
| PLAY | Anhedonia | PLAY-gain decays without external recovery |

### 7.2 Cross-drive integrity monitors

- **Drive-coherence**: Are drives evolving consistently with the mimicked human's known late-life profile? (Roberts & DelVecchio maturity principle.)
- **Affective router stability**: Is the same drive-state vector routing to consistent expert subsets? Drift in routing without drift in drives = router bug.
- **Autobiographer-substrate divergence**: Does the agent's narrative match its actual behavior log? Divergence above threshold = lying-to-self pathology.

### 7.3 Response policy

For most monitor firings: force a sleep-cycle DPO pass against the corrected signal. Substrate keeps the drive; consolidation realigns policy.

For severe firings (multiple monitors red, or single critical monitor sustained): operator intervention required. xclov pauses substrate updates and surfaces a status report.

For invariant violations during sleep (nightmare invariant, mode-collapse, drift): terminate the sleep cycle, flag, and resume in safe-mode (capability available, learning paused) until operator review.

---

## 8. The drive module's relationship to the affective router

The Mamba-2 + Jamba + DeepSeek-V3 MoE substrate (from File 1 §3) has an **affective router** as its load-bearing customization. Here's how the drive module wires into it:

### 8.1 Routing function

For each token in the wake stream, the router computes:
```
expert_logits = base_router(token) + drive_router(drive_state)
selected_experts = top_k(softmax(expert_logits), k=8)
```

`drive_router` is a small learned matrix mapping the drive-state vector (~hundreds of parameters) to expert-affinity scores. Trained auxiliary-loss-style: high SEEKING-state should route to exploration-tuned experts; high FEAR-state to threat-evaluation experts; etc.

### 8.2 What this gives you

- Drives become *real neural modules*, not philosophical labels. Panksepp's seven systems literally activate different parts of the substrate.
- The same affective state coherently steers (a) routing, (b) retrieval importance, (c) replay sampling, (d) planning. **This is the wiring no one else has.**
- The router is interpretable — you can see exactly which experts a drive activates and which it suppresses.

### 8.3 Training the affective router

Pre-train substrate without affective router (standard MoE training). Then fine-tune with the router on data where the drive-state is known (synthetic episodes generated by varying the drive parameters and recording the substrate's responses). Use DPO during sleep to refine: high-affect episodes that the agent's mimicked human would have responded to characteristically become preference pairs against generic responses.

---

## 9. Drives summary — one paragraph

xclov implements personality as a structured **drive module** exposing seven Pankseppian primitives (SEEKING/greed, RAGE, FEAR, LUST [v2 only], CARE, PANIC/grief, PLAY) and three OCEAN modulators (Extraversion, Neuroticism, Conscientiousness), where each drive is not a scalar but a parameterized object with both *magnitude* (gain) and *content* (objects, targets, status-axes, status-strategies, biases, time-discounts) extracted from a specific human's autobiography via a multi-pass pipeline. The three drives the user named as engines of human success — greed (8 params), ego (5 params), biases (3 params × N concept-classes) — are interlocking: greed without ego is hoarding without purpose; ego without greed is empty pride; both without biases is paralysis; the three together is the engine that built civilization. The architecture installs Tracy-Robins's authentic-vs-hubristic pride distinction as independent axes (collapsing them is the most expensive design error available), implements ego's narrative-coherence cost as a multiplicative gate on Me-touching belief updates (one equation generating Baumeister's ego-threat-→-aggression, Trivers's self-deception, and the Dunning-Kruger gap), and grounds biases in Error Management Theory and Gigerenzer's ecological rationality (biases are prior-strength settings of the unified Bayesian core, not a separate module). All drive parameters are interpretable and continuously monitored: 16 named pathology signatures (hoarding, narcissism inflation, tribalism, trauma loop, codependency, complicated grief, etc.) drive monitors that, when fired, force sleep-cycle DPO realignment rather than suppression — the substrate keeps the drive, consolidation realigns policy. Three killer experiments are unlocked by the parameterization: the **colony test** (100 agents with greed-gain swept across 0.0–2.0 in a shared resource environment, measuring Mandeville vs Sahlins predictions on production-vs-well-being), the **ego-threat battery** (200 prompts × 2D pride-space, falsifying or confirming Baumeister + Tracy-Robins curves), and the **calibrated-vs-miscalibrated bias study** (X1/X2/X3 three-arm, with the killer prediction that miscalibrated biases underperform no biases — instantiating the Gigerenzer ecological-rationality thesis inside an instrumentable agent for the first time). The drive module wires into the Mamba-2 + Jamba + DeepSeek-V3 MoE substrate via an **affective router** that steers expert selection by drive-state, simultaneously gating retrieval importance, replay sampling, and planning — the integration that no published agent system has, and the part of xclov that actually matters.
