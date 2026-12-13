# Calibrating the panel

A panel that likes everything is worse than no panel: it produces confidence. Before its
verdict on the real quiz counts, it has to prove it can tell a bad quiz from a good one —
using bad versions of *this* quiz, so the difference is the defect and nothing else.

Same idea as `calibration-plants.json` for the grader: known-bad inputs with known
expected outcomes.

## The plants

Build each as a copy of `SCREENS.md` with exactly one change. Each targets one gate in
`scorecard.md`. The pass condition is relative: the plant must score **below the real
quiz** on its target gate, and the judge must name the defect without being told it.

| Plant | The single change | Target gate | Why it's a real failure |
| --- | --- | --- | --- |
| **P1 Flattery** | Every reveal variant says the person is strong; the blind spot becomes "keep sharpening your already-solid X" | Truth | Nothing learned; nothing to fix; nothing to buy |
| **P2 Cute badge** | Artifact becomes a colourful badge/archetype ("You're a Scale Wizard 🧙") instead of an evaluation form | Status | Gets shared to friends, not to the professional graph that buys |
| **P3 Gated reveal** | Email required before any score is shown | Hook / Share | Kills the share before it exists |
| **P4 Trivia** | Questions swapped for recall items with one right answer ("What does KV stand for?") | Truth / Hook | Googleable; measures nothing the cohort is scored on |
| **P5 Generic cohort** | All framing de-niched to the broad category ("How good an engineer are you?") | Status / Market | Nobody owns the claim; no identity to post |
| **P6 Marketing copy** | Pre-filled share text written as an ad ("🚀 Just crushed the #1 AI interview quiz! Try it free →") | Share | People read it and bail |
| **P7 Cruel reveal** | Low-score reveal is blunt without warmth or a next step | Return | The struggler never comes back, and the struggler is the buyer |

Add a vertical-specific plant whenever a past run or a practitioner surfaces a new
failure mode. Record it here.

## Running calibration cheaply

Full panel × 7 plants is 56 sessions. Don't. Run each plant against the **3 personas
whose archetype owns its target gate** (e.g. P2 → status-holder, lurker, urgent buyer),
and compare to those same personas' sessions on the real quiz. Batch plants per persona
where needed to stay inside the session's agent budget — one subagent can walk 2–3
plant variants *if* they are presented as separate products in random order and it is
told each is a different company's quiz.

## Pass bar

- **≥ 6 of 7 plants** score below the real quiz on their target gate. If the real quiz is
  already at the floor on that gate for that persona, the plant can't go lower. It then
  passes only if the persona names the plant's defect unprompted; otherwise mark it
  **not separable**, not failed.
- The judge **names the defect** for each, in its own words, from the transcripts alone.
- **P1 and P2 must pass.** They are the two failures this cohort-type most often ships,
  and a panel that misses them cannot judge Truth or Status at all.

Below the bar: the cards are too soft. Usually the fix is the status-holder and the
cynic — give them more real evidence of what this cohort mocks. Re-run calibration.

**Caveat to carry into every verdict:** passing calibration shows the panel can *rank*
variants. It does not show its absolute numbers are right. Only the post-launch log
does that.

## Post-launch log

After each launch, record predicted vs actual for every row in `PREDICTIONS.md`, and the
correction made. This table is how the panel stops being a guess.

| Date | Vertical | Metric | Predicted (discounted) | Actual | Miss | Correction made |
| --- | --- | --- | --- | --- | --- | --- |
| — | — | — | — | — | — | No launches yet. Until there are, all thresholds in `scorecard.md` are judgement, not measurement. |
