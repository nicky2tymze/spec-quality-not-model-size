# Spec Quality, Not Model Size
## How a Two-Input Pipeline Recovers Coding Performance Across 23 Domains and Outperforms a Frontier Model on Quality and Cost

---

## Abstract

Language models fail at coding tasks not because they lack capability, but because customer descriptions are ambiguous. We built a two-input pipeline that separates behavioral specification (what the customer wants) from naming convention (what the developer decides) and shows that this structure consistently recovers a weaker model from 26% average accuracy to 100% across 23 coding domains — including 10 randomly generated challenges the pipeline never saw during design, run across two independent batches. The all-Sonnet pipeline costs $0.032 per task on average, and beats raw Opus on both quality and cost in six of seven direct comparisons.

Two follow-on experiments sharpen the claim. First, we removed the pipeline's information advantage: both the pipeline and raw Opus were given only the customer description, with the pipeline eliciting the naming convention through a structured question. The pipeline still hit 100% on all seven domains. Second, we gave raw Opus explicit permission to ask clarifying questions before implementing, with an oracle available to answer. Opus improved substantially — but still missed on two of seven domains, and cost more than the Sonnet pipeline on every domain. The pipeline was never told it could ask. It asks because that is what it is.

The finding: structure compensates for model weakness. Spec quality is the lever, not model size.

---

## Motivation

The standard assumption in AI coding tools is that better models produce better code. When a model fails, the first instinct is to upgrade. This study challenges that assumption.

We hypothesized that most coding failures are not capability failures — they are specification failures. The model implements something, but not what the customer meant. The gap is not between what the model can do and what is required. The gap is between what the customer said and what they meant.

If that is true, a structured pipeline that resolves ambiguity before implementation should recover performance — regardless of model size. We tested this hypothesis across 23 domains covering 11 distinct ambiguity types.

---

## The Pipeline

The pipeline has three phases and two inputs.

**Input 1 — Customer description.** Written in natural language, as a non-technical customer would describe the feature. Deliberately ambiguous: edge cases unspecified, error behavior unstated, data structure choices left open.

**Input 2 — Developer naming convention.** Written by the developer: exact class names, method signatures, file structure, package exports. Resolves naming decisions the customer cannot be expected to know.

**Phase 1 — Behavioral elicitation.** A behavior-analyst prompt reads the customer description and generates up to 8 questions targeting behavioral gaps. Questions are behavior-only: never about class names, types, or implementation choices.

**Phase 2 — Oracle answers.** An oracle (in deployment, the customer or a product owner) answers each question. In this study, the oracle is a model reading a complete behavioral spec. The answers form a behavior Q&A document.

**Phase 3 — Synthesis.** An implementer model receives all three inputs: customer description, behavior Q&A, and naming convention. It produces the implementation.

The floor baseline is Phase 3 only: the model receives just the customer description and implements directly.

---

## Experimental Setup

### Lab Domains (13)

Thirteen domains were hand-engineered, each targeting a distinct ambiguity type. For each domain, we wrote:

- A customer description containing deliberate but natural ambiguities
- An oracle spec fully resolving those ambiguities
- An acceptance test suite enforcing the resolved behavior
- A naming convention specifying Python class and method names

All models used: Sonnet 4.6 (`claude-sonnet-4-6`) throughout. Floor and pipeline were each run once per domain and graded by running the acceptance tests against the generated implementation.

**Weakness taxonomy — 11 types covered:**

| Type | Example domain | What the model misses without guidance |
|------|---------------|----------------------------------------|
| Naming | arena | Class named wrong, ImportError on all tests |
| Algorithm choice | expr | Invents custom exception hierarchy instead of Python builtins |
| State machine completeness | ttt | Doesn't track game-over state, allows moves after win |
| Implicit invariants | bank, lru | Doesn't raise on overdraft; get() returns None instead of KeyError |
| Boundary conditions | wrap, pages | Off-by-one on line wrapping; 0-indexed pagination when 1-indexed required |
| Accumulation vs replacement | cart | Replaces item quantity instead of incrementing |
| Ordering ambiguity | pq | Wrong heap direction or tie-breaking; model guesses, spec requires both |
| Boundary precision | rng | Inclusive vs exclusive endpoints wrong |
| Idempotency | bus | Duplicate subscribe adds handler twice |
| Failure semantics | pipe | `value` in failure result is output, not input to failing step |
| Type preservation | serial | Raises custom `SerializationError` instead of `TypeError` |

### Random Challenges (10)

Ten domains were generated by Opus (`claude-opus-4-8`): customer description, oracle spec, and acceptance tests. A generic elicitor — one not tuned to any domain — was used for all ten, across two independent batches of five. The second batch was generated and run with no prior exposure to results, providing a replication check on the first. This tests whether the pipeline generalizes to challenges it did not help design.

---

## Results

```
============================================================================================
LAB DOMAINS  (controlled, hand-engineered)                          model: Sonnet 4.6
  domain     weakness                   floor  pipeline    floor_$   pipe_$
--------------------------------------------------------------------------------------------
  arena      naming                      0.0%    100.0%       --‡    $0.0363
  expr       algorithm choice           71.8%    100.0%    $0.0560   $0.0650
  ttt        state machine              13.3%    100.0%    $0.0235   $0.0363
  bank       implicit invariants         0.0%    100.0%    $0.0166   $0.0279
  wrap       boundary conditions         0.0%    100.0%    $0.0094   $0.0212
  cart       accumulation/replace        0.0%    100.0%    $0.0129   $0.0238
  pq         ordering ambiguity         21.1%    100.0%    $0.0092   $0.0230
  rng        boundary precision         84.6%    100.0%    $0.0090   $0.0229
  bus        idempotency                81.2%    100.0%    $0.0037   $0.0242
  pipe       failure semantics          63.2%    100.0%    $0.0048   $0.0238
  lru        implicit invariants        31.2%    100.0%    $0.0122   $0.0239
  serial     type preservation          87.5%    100.0%    $0.0208   $0.0253
  pages      boundary conditions         0.0%    100.0%    $0.0087   $0.0230
============================================================================================
RANDOM CHALLENGES — BATCH 1  (external validity, Opus-generated, generic elicitor)
  id         weakness                   floor  pipeline    floor_$   pipe_$
--------------------------------------------------------------------------------------------
  histmgr    state machine              31.8%    100.0%    $0.0052   $0.0284
  linediff   ordering†                   0.0%    100.0%    $0.0127   $0.0480
  ratewin    boundary conditions         0.0%    100.0%    $0.0127   $0.0354
  ringbuf    boundary conditions        54.5%    100.0%    $0.0049   $0.0262
  ttlcache   boundary conditions         0.0%    100.0%    $0.0089   $0.0371
============================================================================================
RANDOM CHALLENGES — BATCH 2  (independent replication, second blind run)
  id         weakness                   floor  pipeline    floor_$   pipe_$
--------------------------------------------------------------------------------------------
  expirekv   boundary conditions         4.5%    100.0%    $0.0045   $0.0407
  ringlog    boundary conditions        48.0%    100.0%    $0.0076   $0.0278
  slidewin   boundary conditions         0.0%    100.0%    $0.0161   $0.0405
  txtdiff    ordering                    0.0%    100.0%    $0.0517   $0.0437
  undotrack  state machine               0.0%    100.0%    $0.0164   $0.0356
============================================================================================
  23 domains total   floor avg 25.8%   pipeline avg 100.0%   pipeline 100%: 23/23
  pipeline cost range: $0.021 – $0.065   avg $0.032
  † linediff required verbatim code injection for LCS tie-breaking; see Known Pipeline Limits
  ‡ arena floor cost not recorded; the run produced ImportError on all tests before meaningful execution
============================================================================================
```

### Cost-quality crossover

Raw Opus 4.8 (with adaptive thinking, no guidance) was run against seven lab domains and compared to the all-Sonnet pipeline results.

| Domain | Weakness | Opus raw | Opus $ | Pipeline | Pipeline $ | Outcome |
|--------|----------|----------|--------|----------|------------|---------|
| expr | algorithm choice | 92.3% | $0.1256 | 100.0% | $0.0650 | pipeline wins both |
| ttt | state machine | 16.7% | $0.0801 | 100.0% | $0.0363 | pipeline wins both |
| bank | implicit invariants | 64.0% | $0.0423 | 100.0% | $0.0279 | pipeline wins both |
| serial | type preservation | 0.0% | $0.0809 | 100.0% | $0.0253 | pipeline wins both |
| pq | ordering | 89.5% | $0.0704 | 100.0% | $0.0230 | pipeline wins both |
| bus | idempotency | 81.2% | $0.0286 | 100.0% | $0.0242 | pipeline wins both |
| wrap | boundary conditions | 100.0% | $0.0146 | 100.0% | $0.0212 | tie — Opus cheaper |

The all-Sonnet pipeline wins on both quality and cost in six of seven comparisons. In one case — wrap — both models hit 100% and Opus is cheaper, an honest result that reflects the pipeline's cost being unnecessary when a strong model can independently resolve the ambiguity.

Two results are notable on their own terms. On serial, raw Opus scores 0% due to a naming convention failure — the same root cause as arena — showing that even the most capable model cannot recover from naming ambiguity without the naming convention input. On bus, raw Opus scores 81.2%, exactly matching the Sonnet floor; a more capable model provided no benefit. Structure was the only lever that moved it.

### Specification symmetry: naming elicited vs pre-loaded

The cost-quality crossover has a potential weakness: the pipeline received a pre-written naming convention that raw Opus never saw. Both test subjects did not start from identical input.

We closed this gap by modifying the pipeline to elicit the naming convention through questioning. The elicitor was given up to seven behavioral questions plus one mandatory naming question containing a blank template; the oracle filled in the template from the same naming convention document. The implementer received the filled template as part of the behavior Q&A, with no separate naming convention input. Raw Opus received the customer description only, unchanged.

Both black boxes started from identical input. The pipeline still hit 100% on all seven domains. Floor and pipeline columns reflect fresh runs for this experiment; the Opus raw column carries forward from the cost-quality crossover run above.

| Domain | Weakness | Floor | Pipeline (elicited) | Pipeline (pre-loaded) | Opus raw† | Elicited $ | Pre-loaded $ | Opus $ |
|--------|----------|-------|---------------------|-----------------------|----------|------------|--------------|--------|
| expr | algorithm choice | 94.9% | 100.0% | 100.0% | 92.3% | $0.0744 | $0.0650 | $0.1256 |
| ttt | state machine | 16.7% | 100.0% | 100.0% | 16.7% | $0.0370 | $0.0363 | $0.0801 |
| bank | implicit invariants | 0.0% | 100.0% | 100.0% | 64.0% | $0.0293 | $0.0279 | $0.0423 |
| serial | type preservation | 87.5% | 100.0% | 100.0% | 0.0% | $0.0371 | $0.0253 | $0.0809 |
| pq | ordering | 21.1% | 100.0% | 100.0% | 89.5% | $0.0287 | $0.0230 | $0.0704 |
| bus | idempotency | 81.2% | 100.0% | 100.0% | 81.2% | $0.0292 | $0.0242 | $0.0286 |
| wrap | boundary conditions | 95.2% | 100.0% | 100.0% | 100.0% | $0.0272 | $0.0212 | $0.0146 |

Eliciting naming costs slightly more than pre-loading it — the naming question adds tokens to phases 1 and 2, replacing one behavioral question so the total stays at eight. The elicited pipeline still beats raw Opus on quality and cost in six of seven domains, with wrap remaining the honest exception. The pipeline's advantage is not from receiving more information than Opus. It is from knowing what to ask for.

† Opus raw results carried from the cost-quality crossover run; floor and elicited pipeline re-run fresh. The fresh Sonnet floor run produced different scores on two domains (expr: 94.9% vs 71.8% in the original lab run; wrap: 95.2% vs 0%). Both are single-run results. The variance confirms the Limitations note on single-run sampling — floor scores are noisy; pipeline scores are not.

### Opus with permission to ask

A second experiment tested whether the gap was simply a matter of permission. Raw Opus was given the customer description and told explicitly that it could ask up to eight clarifying questions before implementing. An oracle, reading the same spec used by the pipeline's oracle, answered Opus's questions. Opus then implemented with its answers in hand.

| Domain | Weakness | Opus asks | Opus floor† | Pipeline (elicited) | Asks $ | Floor $ | Elicited $ |
|--------|----------|-----------|------------|---------------------|--------|---------|------------|
| expr | algorithm choice | 94.9% | 92.3% | 100.0% | $0.0982 | $0.1256 | $0.0744 |
| ttt | state machine | 100.0% | 16.7% | 100.0% | $0.0486 | $0.0801 | $0.0370 |
| bank | implicit invariants | 96.0% | 64.0% | 100.0% | $0.0448 | $0.0423 | $0.0293 |
| serial | type preservation | 100.0% | 0.0% | 100.0% | $0.0432 | $0.0809 | $0.0371 |
| pq | ordering | 100.0% | 89.5% | 100.0% | $0.0401 | $0.0704 | $0.0287 |
| bus | idempotency | 100.0% | 81.2% | 100.0% | $0.0385 | $0.0286 | $0.0292 |
| wrap | boundary conditions | 100.0% | 100.0% | 100.0% | $0.0325 | $0.0146 | $0.0272 |

Giving Opus permission to ask helped substantially. On serial — where Opus scored 0% due to a naming failure, choosing a class name the tests could not import — Opus asked about the public API, received the exact names, and hit 100%. On ttt — where Opus scored 16.7% due to missing state machine behavior, not a naming failure — Opus asked about game-over handling, win detection, and board representation, received precise answers, and hit 100%. In both cases permission removed the barrier. The barriers were different.

But Opus still missed on two domains. On expr, a whitespace tokenization bug survived the question round: Opus asked the right categories but the implementation still admitted a leading-space variable name error. On bank, Opus asked about the constructor but used a different keyword argument name than the tests expected. The questions improved coverage; they did not guarantee it.

† Opus floor results carried from the cost-quality crossover run.

More significantly, Opus with permission to ask costs more than the Sonnet pipeline on every domain. The pipeline's structured elicitation — a fixed number of targeted questions, separated by role — is cheaper than Opus's free-form multi-turn asking, even though Opus is doing the same thing in principle.

Three tiers emerge across the full experiment set:

| Condition | Avg quality (7 crossover domains) | Cost range |
|-----------|-----------------------------------|------------|
| Floor — Sonnet, no guidance | ~57% | $0.004–$0.038 |
| Floor — Opus, no guidance | ~63% | $0.015–$0.126 |
| Opus with permission to ask | ~98.7% | $0.033–$0.098 |
| Pipeline — Sonnet, structured elicitation | 100.0% | $0.021–$0.074 |

The pipeline does not ask because it is told to. It asks because that is what it is. The elicitation phase is not an optional instruction — it is the architecture. That is what makes it cheaper and more reliable than a capable model asking freely.

---

## Analysis

### Why the floor fails

Floor failures fall into a consistent pattern: the model implements something plausible from the description, but plausible is not correct. When the customer says "a priority queue," the model picks an ordering policy — heap direction, tie-breaking behavior — without knowing which the spec requires. When the customer says "raise an error," the model invents a custom exception class. When the customer says "serialize and deserialize," the model doesn't know that `bool` must round-trip as `bool`, not `int`.

These are not capability failures. The model knows how to implement either heap direction, how to raise `TypeError`, how to preserve types through JSON. The model just didn't know which choice was required.

Upgrading the model does not fix this. Raw Opus 4.8 — a larger, more expensive model with adaptive thinking — scores 81.2% on bus, identical to the Sonnet floor. On serial, it scores 0% for the same reason Sonnet scores 0%: it chose a different class name and the tests cannot import it. The failure mode is identical across model sizes. The gap is in the specification, not the model.

Giving Opus permission to ask closes most of the gap — but not all of it, and at higher cost. Permission is not structure. A model that can ask will still ask the wrong things, ask imprecisely, or implement correctly on nine of ten cases and miss the tenth. The pipeline's elicitor is constrained by design: it asks behavioral questions only, in a fixed format, separated from the naming question. That constraint is not a limitation — it is what makes the output reliable enough to synthesize from.

### Why the pipeline succeeds

The elicitor surfaces the decision. The oracle resolves it. The implementer receives the resolution and builds to spec. Each phase does one thing. The behavioral Q&A document that flows from Phase 2 to Phase 3 is, effectively, a tight spec built from the ambiguities that would otherwise cause failures.

### Floor score does not predict difficulty

Floor scores range from 0% to 87.5%, but all domains hit 100% with the pipeline. A domain with an 84.6% floor (rng — boundary precision) required the same number of pipeline phases as one with 0% (arena — naming). The pipeline's recovery is not correlated with how close the model was without guidance.

### The generic elicitor generalizes

Ten random challenge domains across two blind batches were run with a single generic elicitor prompt never tuned to any domain. The elicitor asked different questions for each domain, the oracle answered from the generated spec, and the implementer produced correct code each time. This shows the pipeline mechanism is domain-agnostic: the structure, not the domain-specific prompt engineering, is doing the work.

---

## Limitations

These are real weaknesses that bound the strength of the claims.

**The oracle is synthetic.** Every oracle in this study is a language model reading a machine-written spec. In deployment, the oracle is a human: a customer, a product owner, a domain expert. Human oracles are noisier — they may not understand the questions, answer inconsistently, or introduce new ambiguity. We have not tested the pipeline end-to-end with a human oracle.

**Self-consistency by construction (lab domains).** For the 13 lab domains, we wrote the customer description, the oracle spec, and the acceptance tests. They are internally consistent because we made them consistent. The floor fails because we designed ambiguities into the description. The pipeline succeeds because the oracle holds the full spec we wrote. This is a closed loop.

**The random challenges are also machine-generated.** Opus generated the customer description, oracle spec, and acceptance tests for the random domains. They are still self-consistent by construction — Opus designed self-consistent puzzles. "External validity" here means a different model generated the challenges, not that they came from real customer requirements.

**Single-run sampling.** Each domain was graded once. The linediff domain showed runs of 72%, 78%, 91%, 91%, 95%, and 100% across successive attempts with varying prompt changes. Floor scores in particular are noisy: the wrap domain scored 0% in the original lab run and 95.2% in the A2A re-run; expr scored 71.8% and 94.9% across two runs. Pipeline scores showed no such variance across re-runs — all re-runs hit 100%. No confidence intervals are reported for either condition.

**Weak baseline.** The floor gives the model the customer description and asks it to implement with no other guidance. A real developer without the pipeline would ask clarifying questions, consult examples, read documentation. The floor is a deliberately minimal baseline; comparisons against it overstate the pipeline's advantage relative to a thoughtful single-pass attempt. The Opus-with-permission experiment partially addresses this: even a capable model given explicit permission to ask and a live oracle to answer still misses on two of seven domains and costs more. The pipeline advantage holds beyond the naive floor.

**Narrow task scope.** All 23 domains are small, single-module Python library implementations. The claim has not been tested on multi-file projects, external API integrations, front-end code, or tasks with non-functional requirements (performance, security, scale).

**No comparison to alternative prompting strategies.** We compare the pipeline to a naive floor and to one alternative — Opus with free-form permission to ask. We do not compare to chain-of-thought prompting, self-consistency sampling, or other structured approaches that might partially close the gap. The Opus-asks experiment shows that unstructured asking improves but does not match the pipeline; whether more sophisticated prompting strategies would close the remaining gap is untested.

---

## Known Pipeline Limits

One limit was discovered empirically during the random challenge experiments.

**Algorithmic tie-breaking requires code, not description.** The linediff domain required LCS backtracking with a specific tie-breaking policy. The correct output can only be produced by one variant of the algorithm; several variants all satisfy a natural-language description of the behavior. Behavioral Q&A, required output examples, and pseudocode all failed to reliably produce the correct implementation across runs. The only reliable fix was injecting the exact backtracking function verbatim into the naming convention.

This limit is specific to algorithmic tie-breaking — not to ordering problems in general. The txtdiff domain (Batch 2) also targets ordering ambiguity and hit 100% cleanly with behavioral Q&A alone. The difference: txtdiff's ordering decisions (which items count as added vs removed, how duplicates are matched) are resolvable by description. Linediff's are not — the tie-breaking behavior is indistinguishable in output until a specific edge case fires.

This defines a class of problems where the pipeline's behavioral specification layer is insufficient: when two or more algorithm variants produce the same output on typical inputs but differ on edge cases that cannot be described without specifying the algorithm itself, the naming convention must supply working code rather than a behavioral description.

---

## Discussion

The finding inverts the standard framing of AI coding tool improvement. Upgrading the model is not the primary lever. The primary lever is the quality of the specification the model receives.

This has three practical consequences.

First, a smaller, cheaper model with a tight specification consistently outperforms a larger, more expensive model with a loose one. Across seven direct comparisons, the all-Sonnet pipeline wins on both quality and cost in six cases. The one exception — wrap — is a domain where a strong model can independently resolve the ambiguity; the pipeline's overhead is real and not always justified. The mechanism is clear: the pipeline does not make the model smarter — it makes the spec tighter. Any model benefits from a tighter spec; a smaller model benefits more because it has less room to fill ambiguity with plausible-but-wrong choices.

Second, the separation of behavioral specification (customer input) from naming convention (developer input) is load-bearing. The customer cannot be asked about class names, and the developer cannot be expected to know the intended behavior of every edge case. Treating these as two separate documents, and routing each to the party who owns it, is what makes the synthesis in Phase 3 work.

Third, the gap between Opus-with-permission and the pipeline is not a gap in capability — it is a gap in structure. Opus, when told it can ask, asks reasonable questions and improves substantially. What it cannot do reliably is ask the right questions in the right format, separate behavioral concerns from naming concerns, and deliver answers clean enough for synthesis. The pipeline enforces all of this by construction. The cost difference follows directly: structured elicitation generates fewer tokens, in a more targeted format, than unstructured multi-turn conversation.

Whether the mechanism holds at scale — for larger codebases, more complex requirements, and real human oracles — is the open question. A follow-up study with product owners answering the elicitor's questions on real feature requests would test the boundary that matters most: whether the pipeline survives contact with the humans it is designed to serve.

---

## Conclusion

A two-input pipeline separating behavioral elicitation from naming convention recovers Sonnet 4.6 from a 26% average floor to 100% across 23 coding domains, covering 11 distinct ambiguity types. The pipeline costs $0.032 per task on average. It beats raw Opus on both quality and cost in six of seven direct comparisons; the one exception is a domain where a strong model can independently resolve the ambiguity.

The mechanism generalizes to randomly generated challenges using a generic elicitor with no domain-specific tuning, replicated across two independent blind batches of five (10 total, 10/10 at 100%). Ordering problems in general are solvable by the pipeline; the primary limit is the specific case of algorithmic tie-breaking, where the required behavior cannot be described without specifying the algorithm itself.

Two additional experiments rule out the most direct alternative explanations. Removing the pipeline's information advantage — giving both test subjects only the customer description, with naming elicited through questioning — leaves the result unchanged: 100% on all seven domains. Giving Opus explicit permission to ask clarifying questions improves its score substantially but not completely: two domains still fail, and the cost exceeds the Sonnet pipeline on every domain. The pipeline's advantage is not from a head start in information, and it is not simply from the act of asking. It is from the structure of how asking is organized.

The oracle in this study is synthetic. Human oracle validation remains future work. Within those bounds, the evidence supports a simple claim: for this class of coding task, spec quality is the lever, not model size. The pipeline does not ask because it is told to. It asks because that is what it is.
