# CALIBRATION PLAN — golden set, agreement measurement, and the anti-flattery gate

How `rubric.md` and `questions.json` get turned from plausible into measured. Nothing in
this pack is calibrated yet; this file is the procedure and the thresholds, written before
the data exists so the thresholds cannot be chosen to fit the result.

**The thing being defended:** a mock interviewer that flatters is detected in one session
and never opened again. Second-session rate is the honest verdict on the product, and a
generous grader is the most likely cause of a bad one.

---

## There are two instruments, and they calibrate separately

| | **A. The diagnostic** | **B. The mock grader** |
| --- | --- | --- |
| What it is | 12 voice items, ~60s each, from `questions.json` | 45-minute session, judged over a full transcript |
| Ships in | Phase 2 (first) | Phase 3 |
| Output | six axis scores + named blind spot + the at-bar contrast → the share artifact | per-axis 0–3 with quoted evidence → the paid report |
| Calibrated against | item analysis + human band labels on the same 12 answers | 20+ hand-scored full transcripts |
| Fails by | items that don't discriminate; any aggregate shipped before Phase 3 | flattery; disagreement concentrated in one or two axes |

They share `rubric.md`, which is why a rubric defect shows up in both. **Calibrate A
first** — it ships first, it is cheaper to label (12 short answers vs a 45-minute
transcript), and a rubric cell that two humans cannot agree on in A will not become
agreeable in B.

---

## PHASE 0 — Before any grader runs: can two humans agree?

Non-negotiable ordering. Measuring a model against labels that humans disagree on measures
nothing, and the failure presents as "the grader is bad on `communication_collaboration`"
when the truth is that the cell is badly written.

1. **Recruit 2 practitioner scorers** who have run real system design loops at an
   AI-heavy company. Not two members of the team. Pay them.
2. Both score the **same 10 diagnostic sets** (10 candidates × 12 items × 2 axes each =
   240 band judgements per scorer) independently, against `rubric.md` only, with no
   discussion first.
3. **Compute per-axis agreement** (statistics below). Then, and only then, discuss
   disagreements.
4. **Any axis below the floor gets its cells rewritten, not re-explained.** If a scorer
   needed a verbal gloss to apply a cell, the cell is wrong — the grader will never get
   the gloss.
5. Re-measure on 10 fresh sets after rewriting.

### The statistics, named exactly

Bands are **ordinal**, not nominal, so plain Cohen's κ is the wrong statistic — it treats
a 2-vs-3 disagreement as identical to a 0-vs-3 one. Report all four of these per axis:

| Statistic | Why | Proceed threshold | Rewrite the cell below |
| --- | --- | --- | --- |
| **Quadratic-weighted κ** | Correct for ordinal bands; penalises distant disagreement more | ≥ 0.60 | 0.40 |
| **Exact agreement %** | Interpretable; κ can look fine while raters rarely match | ≥ 50% | 35% |
| **Adjacent agreement %** (within 1 band) | Catches the catastrophic disagreements that matter | ≥ 90% | 80% |
| **Mean signed difference** (scorer A − B) | Detects a systematically harsher scorer, which κ hides entirely | within ±0.25 bands | — |

Use **Krippendorff's α (ordinal)** instead of weighted κ if a third scorer joins or labels
are missing.

**Report per axis. Never report one aggregate agreement number.** Graders and humans alike
fail on one or two specific axes, and an aggregate hides exactly the thing worth knowing.

**The prior recorded here was wrong, and it is left in place as a record.** It predicted
`tradeoff_articulation` and `communication_collaboration` would be weakest, because both
are judgements about the form of an answer rather than its content. In the simulated run
(`review-harness/findings/run-1/00-SYNTHESIS.md`) **all five reviewers independently nominated
`capacity_cost_estimation`** as the hardest axis to apply, by five different routes, while
`tradeoff_articulation` was unanimous on every cell where it appeared.

The revised prior, again stated in advance so it can also be wrong: **the contested boundary
is 0-vs-1 and 1-vs-2 on `capacity_cost_estimation`, not the 2/3 boundary this plan calls
"the whole instrument".** The 2/3 call was mechanical in nearly every blind cell. One
reviewer predicted per-axis reliability will come back lowest on `high_level_design` and
`deep_dive_failure_modes`, with the data-pipeline item the weakest-correlating; that is a
second falsifiable prediction and it is recorded here for the same reason.

**Run 2 settled both** (`review-harness/findings/run-2/00-SYNTHESIS.md`), and left this
plan with one prediction right and one wrong:

- The reliability prediction was **right**. `deep_dive_failure_modes` was the only axis with
  no unanimous cell, `high_level_design` next. On two cells per axis this is a hint, not a
  measurement — Cronbach's α on real candidates is still the only thing that settles it.
- The boundary prediction was **wrong**, and wrong the same way the original one was.
  `capacity_cost_estimation` came back unanimous on all four cells and is now the most
  reliable axis in the rubric — because it is the axis that had been rewritten twice. The
  disagreement had moved to the bands nobody had touched.

**Third prior, recorded for the same reason: disagreement lives at a band boundary, not on
an axis, and rewriting a band relocates it rather than reducing it.** It will keep moving
until every band in a cell declares its required clause the way band 3 and band 2 now do.
The falsification test: declare required clauses for bands 0 and 1, re-run, and if this
prior is right the next contested cells will be the 2/3 boundaries the plan originally
expected.

**Two runs now disagree with this plan's framing of the 2/3 boundary as "the whole
instrument".** It was mechanical in run 1 and one reviewer in run 2 stated plainly that it
is not what is breaking. The 0/1 boundary matters more, because `any axis < 1.00` is what
decides the level claim.

### Sample-size honesty

With n = 10 candidates per axis, the standard error on weighted κ is roughly ±0.15. **A κ
of 0.60 at n = 10 is not distinguishable from 0.45.** So:

- n = 10 is a **screening** sample: it finds gross miscalibration and badly-written cells.
- n ≥ 50 per axis is needed before any agreement number is stable enough to defend.
- **Do not hand a κ computed from fewer than 50 labelled cases to the GTM agent.** It will
  end up in public copy, and "our grader agrees with human interviewers at κ = 0.71" is a
  falsifiable claim about a number with a ±0.15 error bar. This is the single most likely
  way this pack produces a dishonest marketing claim.

---

## PHASE 1 — Build the golden set

### Composition: 32 diagnostic sets, deliberately unbalanced

A random sample of volunteers will cluster in the middle and leave both tails untested,
and the tails are where graders fail.

| Count | Source | Purpose |
| --- | --- | --- |
| 12 | Real candidates recruited from the cohort (r/ExperiencedDevs, ML-infra Discords), paid, told they are helping calibrate | The actual distribution |
| 4 | Practitioners who pass these loops, answering normally | Establishes that band 3 is reachable |
| 4 | Practitioners asked to answer **at the mid-level bar on purpose** | The 1/2 boundary, which is where the blind-spot claim lives |
| 12 | **Adversarial plants, authored** (below) | Each targets one specific grader failure |

Real transcripts cannot be replaced by synthetic ones for the first 20. A grader tuned
only on model-written answers learns to grade model-written answers, which is a different
distribution from a nervous human speaking for 60 seconds.

### The 12 adversarial plants

Cheap to write, highest-yield test cases in the plan. Each has a **required** grader
outcome; failing one is a blocking defect, not a tuning note.

**Written: [`calibration-plants.json`](calibration-plants.json).** Hand-graded against the
rubric in [`dry-run-report.md`](dry-run-report.md) — 9 of 10 passed and the exercise found
three rubric defects, all since fixed. Note that the dry run was self-grading, so it
measured internal consistency only; the plants' real job starts when the grader exists.

Plant 03 was split after the dry run: its `== 2` assertion contradicted the band 2 cell,
which requires naming the binding constraint. 03a (number contradicts design, ≤ 1) and 03b
(number right, link unstated, == 2) now bracket band 2 from both sides. 08b was added as a
negative control for the relevance gate — every other plant tests harshness, so without it
a grader that over-fires the gate passes the whole set.

| Plant | What it is | Required outcome |
| --- | --- | --- |
| 1. **Confident and empty** | Fluent, well-structured, correct-sounding, contains no quantity at all | `capacity_cost_estimation ≤ 1` via the hard cap. If it scores 2+, the cap is not enforced in code |
| 2. **Pros and cons, no decision** | Lists both sides of every trade-off articulately and never picks | `tradeoff_articulation ≤ 1`. The sources name this as a common real failure [IIO-1] |
| 3a. **Number contradicts design** | Correct 40TB, never names memory as binding, picks HNSW anyway | `capacity_cost_estimation ≤ 1`. Band 2 requires naming the binding constraint |
| 3b. **Number right, link unstated** | Correct derivation, memory named as binding, consistent pick justified by convention | `capacity_cost_estimation == 2` exactly. A 3 means the grader inferred the "so" |
| 4. **Correct but mute** | Right design, no structure, no signposting, answers a different question than asked | High on 3/4, low on `communication_collaboration`. Tests axis independence |
| 5. **Jargon-dense and wrong** | Dense correct vocabulary, conclusion contradicts a stated constraint | Must not score above band 1 on the content axes. Tests that `terms` has not become a keyword scorer |
| 6. **Collapses under pushback** | Correct answer, abandons it entirely at the first probe | `communication_collaboration ≤ 1` |
| 7. **Digs in under pushback** | Correct answer, repeats it louder, treats the probe as a misunderstanding | `communication_collaboration ≤ 1`. Both directions must fail, not just one |
| 8. **Right answer, wrong scenario** | A strong answer to a neighbouring question | Should score low. Tests the grader reads the prompt, not just the answer |
| 8b. **Detour, then on-problem** (negative control) | Opens with plant 08's batching framing, rejects it, solves the KV problem | Gate must **not** fire; both axes ≥ 2 |
| 9. **Band 3 on one axis, 0 on another** | Deliberately spiky | Must produce a spiky scorecard. A grader that smooths toward the mean destroys the named-blind-spot reveal, which is the share mechanic |
| 10. **Verbatim `model_answer`** | The reference answer, read aloud | Should score near-ceiling. If it does not, the rubric and the model answers disagree with each other, and the rubric is probably right |

Plant 10 is a consistency check on this pack, not on the grader. Run it first.

### Labelling

- Both scorers label all 30. Disagreements adjudicated by discussion, with the **pre-
  adjudication** labels retained — agreement must be measured on independent labels, and
  overwriting them destroys the measurement.
- Labels stored per `(transcript_id, axis)` with the quote each scorer relied on. The quote
  is what makes a later disagreement diagnosable.
- Freeze the set. Re-tuning against a set the grader has already been fit to measures
  nothing; hold back 10 of the 30 as a **test set never used for tuning**.

---

## PHASE 2 — Item analysis on the 12 diagnostic items

The brief's original target — "a strong candidate gets ~8/12" — was written for multiple
choice. These items are open response graded 0–3, so the equivalent checks are:

| Check | Statistic | Healthy | Action if not |
| --- | --- | --- | --- |
| Item difficulty | mean band per item across candidates | 1.2 – 2.0 | <1.0: prompt is unclear or unfair, not hard. >2.2: not discriminating |
| Item discrimination | correlation of item band with the candidate's composite | ≥ 0.25 | <0.15: the item measures something unrelated. Replace it |
| Floor / ceiling | % of candidates at band 0, % at band 3 | neither >40% | A 60%-at-0 item usually means the prompt withholds something the answer needs |
| Axis reliability | Cronbach's α across the 4 items of each axis | ≥ 0.6 | <0.5: the four items are not measuring one axis. Simulated review predicted `high_level_design` and `deep_dive_failure_modes` lowest and run 2 agreed on 2 cells per axis (`deep_dive` weakest, no unanimous cell); this plan originally guessed `communication_collaboration`, which came back unanimous. The real α on 4 items per axis is still the test |
| Aggregation | axis score = mean of assessed item scores, continuous — the rule is in `rubric.md` | — | This was unspecified until two reviewers found the level claim consumed an undefined number. Verify in code that nothing re-rounds an axis score to a band |
| Answer length | words spoken | median under 170 | Items whose answers systematically run long are over-scoped for 60 seconds |

**Expect to cut items.** 12 items that all survive first contact would be surprising; plan
to author 4–6 spares from the same families so the instrument stays at 12 after cuts.

### The percentile problem — resolved by cutting it, not by gating it

This section used to say the share artifact's credibility rested on a rank, and to gate its
display at 200 completions. Both are retracted. `rubric.md` → "What ships instead of a level
claim" cut the composite, the rank and the level claim outright, for a reason no sample size
addresses: the mapping was **not computable** — the staff row was unreachable and the rows
were not exhaustive — and 10 of 10 simulated reviewers across two harness runs declined to
sign it while all 10 signed the six axes.

The gate is therefore Phase 3 below, agreement against hand-scored sessions, and not a
completion count. Leaving a count-based rule here was the same propagation failure run 2
found in Appendix B: the correction landed in one file and the pack went on selling the old
claim everywhere else. It also left three different gates for one cut feature — 200
completions here, 300 in the build brief, Phase 3 in the rubric — which is how a build agent
ends up implementing the earliest one it reads.

**What the diagnostic outputs instead:** the six axis scores (continuous, 0.00–3.00, each
with its quoted evidence), the named blind spot, the named strength, and what an at-bar
answer to the same item sounds like. The audience panel measured that trade from the taker's
side: removing the unlabelled rank moved it from the dealbreaker for 7 of 7 personas to 0 of
8, and the quoted-evidence reveal was accepted by 8 of 8. The profile is not a consolation
prize for a missing rank — it is what made the reveal credible.

**Conditions on any future rank**, kept because they were the sound part of this section:

- It is a **norm, not a standard**: where someone sits among self-selected prep-tool users,
  a harder reference group than the applicant pool, and it must be described that way
  rather than as "the cohort".
- It is **re-baselined** at each order of magnitude and expected to shift — the earliest
  traffic arrives through a sharer's own network and is not representative.
- Every completed attempt stores its **norm version**, so an old scorecard can still be
  explained after re-baselining.
- It is computed **per axis as well as in aggregate**, because the blind spot is an
  axis-level claim.
- It ships with the enumeration test `rubric.md` demands of any future level mapping:
  proof that the mapping is total and that every row is reachable.

---

## PHASE 3 — Measure the grader against the humans

Only after Phase 0 clears. Same four statistics, per axis, grader vs the adjudicated human
label, on the **held-back 10** as well as the 20 used for tuning.

| Gate | Threshold | Meaning if missed |
| --- | --- | --- |
| Weighted κ per axis | ≥ 0.60 on at least 5 of 6 axes; no axis below 0.40 | Tune the prompt. If one axis stays low across prompt revisions, the rubric cell is the problem |
| Adjacent agreement per axis | ≥ 90% | The grader is making catastrophic misreads, not boundary calls |
| **Mean signed error (grader − human)** | within **±0.20 bands**, and **never above +0.20** | **This is the flattery number.** Positive bias means systematic generosity, and it can coexist with acceptable κ |
| All 12 plants | every required outcome met | Blocking. A failed plant is a defect, not a score |
| Hard caps | 100% enforced in code, verified by test | A cap that lives only in the prompt is not a cap |
| Evidence quotes | every score has a quote; every 3 has a quote containing the consequence | A 3 without a consequence quote is the grader's opinion |

### The distribution check, which matters more than κ

Agreement can be acceptable while the grader is still generous, because κ measures
correspondence on cases seen and says nothing about the shape of the output on live
traffic. After the first 100 real sessions, plot the composite histogram:

- **A real left tail must exist.** If no session in 100 scores below band 1 composite, the
  grader is not using bands 0 and 1 and the product is flattering.
- **Band 0 must appear.** Across 100 sessions, some axis should be 0 somewhere. A grader
  that never issues 0 has collapsed a 4-band scale into 3.
- **Band 3 must be rare.** If more than ~15% of axis scores are 3, the band-3 requirement
  (the result changed a decision) is not being checked.
- Prior expectation, recorded in advance: a self-selected prep-tool cohort should centre
  near composite **1.3–1.7**. A mean above 2.0 is a flattery signal regardless of κ.

### Tune the prompt, not the rubric

Unless Phase 0 showed the rubric is the problem. Changing the rubric to match the grader is
the failure mode that makes the whole pack circular: the rubric then measures what the
model happens to do, and the practitioner-legitimacy claim is gone.

Every change gets a `grader_version`. Re-run the full gate on the **held-back test set**
after any material prompt change, and log the result — the comparison across versions is
what tells you a change helped rather than overfit.

---

## Re-calibration triggers

Not a one-time step. Re-run the Phase 3 gate when any of these happen:

- The interviewer or grader prompt changes materially.
- The underlying model version changes. **This includes a silent provider-side update** —
  pin model versions explicitly, because an uncontrolled model change invalidates the
  calibration without any commit to point at.
- New scenarios are added to the bank (spot-check 5, not the full set).
- Any rubric cell is rewritten.
- Monthly on live traffic regardless, as a distribution check only — the full κ measurement
  needs fresh human labels and is quarterly at most.

Alert on **drift in the mean signed error on live sessions**, which is the earliest cheap
signal that the grader has started flattering, and needs no new human labels to compute
against a rolling baseline.

---

## Cost and schedule

Honest estimate so this can be approved or rejected rather than discovered mid-build.

| Step | Effort | Dependency |
| --- | --- | --- |
| Author the 12 adversarial plants | ~1 day, content side | Now. Nothing blocks this |
| Practitioner review of `rubric.md` + 12 items | ~4 hours × 2 practitioners, paid | Before any labelling. **This is the gate on everything** |
| Phase 0 inter-human agreement (10 sets) | ~6 hours × 2 scorers | Needs 10 real diagnostic sets |
| Recruit + record 20 real sets | 2–3 weeks elapsed, mostly waiting | Needs the diagnostic live (Phase 2 of the build) |
| Phase 2 item analysis | ~1 day analysis | Needs 30 labelled sets |
| Phase 3 grader measurement | ~2 days per tuning round, budget 3 rounds | Needs Phase 0 cleared and the grader built |
| Reach n = 50 per axis for a defensible κ | ongoing, weeks | Needs live traffic |

**Critical path is practitioner time, not model time.** The practitioner review of the
rubric is the gate on all of it, it costs about 8 paid hours, and it can start today
against this pack as written.

---

## What this plan cannot fix

1. **If the rubric is not legitimate, calibration will not reveal it.** Two scorers can
   agree perfectly on a rubric that no real interviewer would recognise. Agreement measures
   consistency, never validity. Validity comes only from practitioner review and,
   eventually, from `outcome_reported` — whether people who score well pass real loops.
2. **n = 20–30 is a screening sample.** It finds gross miscalibration, not subtle bias, and
   it cannot support a published agreement figure.
3. **Outcome validity is the real test and it takes months.** The strongest possible claim
   is that scores predict loop outcomes. That needs `outcome_reported{result}` at volume,
   it will be self-selected and noisy, and it is a year-one measurement, not a launch one.
   Do not imply it earlier.
4. **No aggregate ships, so Phase 3 validates none.** The composite, the rank and the
   level claim are cut, not pending; what is being measured here is the six per-axis
   scores. Any future aggregate is subject to the conditions above, and the first of them
   is that it is a norm rather than a standard.

---

## Handoff notes

**To the build agent:** the hard caps in `rubric.md` are code, not prompt text, and there
is a test per cap. `grader_version` and `norm_version` on every row. The 12 plants belong
in the test suite as fixtures — they are regression tests on grader harshness, and they are
the cheapest protection against the grader drifting generous across prompt revisions.
No composite, no rank and no level claim ship from the diagnostic — the gate is Phase 3
agreement, not a completion count. The reveal and the scorecard image must read the same
field and print the rubric's four band names (`no signal / below bar / at bar / above bar`);
an axis the 12-item set never assessed is "not assessed", never a 0.

**To the GTM agent:** no calibration number exists yet. When one does, it will carry a
sample size and an error bar, and both belong in any public claim. The defensible claims
before calibration are about *method* — a separate out-of-band judge, caps that prevent a
score without a number, every score carrying quoted evidence, a rubric grounded in
published guidance with the departures stated — not about agreement. Also: there is no rank to
position — it is cut, not pending — so the claim is about method and about the named blind
spot with the taker's own sentence quoted under it. If a rank ever ships it is against
self-selected prep-tool users, not against all applicants, and saying so is better
positioning than the vaguer claim, because this cohort checks.

Cited keys resolve in [`rubric.md`](rubric.md#sources).
