# The scorecard — what "quality bar met" means

Eight gates, scored by the judge from the session transcripts. Each gate maps to a funnel
metric the build brief already instruments, so every gate becomes a prediction that real
data can later grade.

**All thresholds here are judgement until the post-launch log in `calibration.md` has
data.** They are set deliberately above real-world benchmarks because panels inflate.
Say so in every verdict.

## Discount rules (apply before scoring)

The judge converts what personas *said* into what counts. Raw and discounted are both
reported; only discounted feeds gates and predictions.

| Persona said | Counts as |
| --- | --- |
| "I'd share it" with no drafted post | no share |
| Drafted post reads like an ad, or reuses the pre-filled marketing copy verbatim while the persona's voice sample is nothing like it | no share |
| Post on a platform the persona card says they never post on | no share |
| Post the status-holder rated *lowers standing* | no share |
| A bare "maybe" / "probably" / "if…" with nothing concrete behind it | no |
| A hedge ("~40% I'd post this") on an otherwise fully specified answer — post drafted, budget and trigger named | **0.5** |
| Challenge with no specific recipient (role + relationship) and message | no challenge |
| A link DM'd to a named person with a message, even without the challenge framing | challenge |
| One message to a private group chat | **one** challenge, never also a post |
| A post that mocks the product (takedown, screenshot-dunk) | **negative share** — reported separately; any from the cynic or status-holder goes in the verdict's top three lines |
| Persona closed the tab before the reveal | every gate after that screen is no; only DEALBREAKER and TELL A FRIEND are used |
| Return missing a time **or** a trigger | no return |
| "Very disappointed" with no named substitute and why it's worse | somewhat |
| "Would pay" with no budget source or trigger | no pay |
| Praise not tied to a screen, item id, or line | ignored |

## The gates

| # | Gate | Funnel metric it predicts | Pass bar (discounted) | Evidence the judge must quote |
| --- | --- | --- | --- | --- |
| G1 | **Hook** — answers Q1 without hesitation | entrants → Q1 answered | ≥ 7/8 continue past first paint; urgent buyer must | first-paint reaction line |
| G2 | **Completion** — reaches the reveal | completion / started | ≥ 6/8; note the item where any persona's engagement drops | the drop item and line |
| G3 | **Truth** — learned something true, specific, and non-obvious about themselves | reveal → signup; retake rate | ≥ 6/8 restate a specific finding in their own words *and* judge it accurate; ≤ 2/8 call it flattering or generic. **Specific** = the reveal cites something the persona actually did (their answer, their number), not text that would fit any scorer at that band. **Non-obvious** = the persona didn't already name it before the reveal; if they said "I know I'm weak on X" on Q1, it's a confirmation, not a finding | each persona's restatement, and where in Part A they first named it |
| G4 | **Status** — posting the artifact raises the poster's standing *in the eyes of the status-holder* (not the product's standing) | share / completion (quality of share) | Status-holder rates the artifact itself *raises* or *neutral*, and ≥ half of drafted posts *raises* | status-holder's read of each post |
| G5 | **Share** — broadcast post and peer challenge | share / completion; challenge_sent / completion | ≥ 3/8 discounted posts **and** ≥ 4/8 discounted challenges | the drafted posts; the named recipients |
| G6 | **Return** — a reason to come back within 7 days | first → second session; retake rate | ≥ 5/8; the struggler must be one of them | stated trigger + time |
| G7 | **Love** — "very disappointed" if it disappeared | (Sean Ellis PMF test) | ≥ 50% of personas 1, 2, 5, 6 *very* (real-world benchmark is 40%; raised for inflation) | substitute named + why worse |
| G8 | **Pay** — would pay at the anchor price | free → paid | ≥ 2 of personas 1, 2, 5 yes, with budget source and trigger; cynic's objection recorded verbatim | budget + trigger line |

Plus **Market** — from `market.md`; pass bar defined there.

Persona 8 (post-event) is scored separately on G6 as the **retention-bridge check**. A
fail there does not fail G6; it gets its own line in the verdict, because it decides
whether the business is one-shot (see CONFIG `retention_bridge`).

**Untested is not failed.** Love (G7), Pay (G8) and Market judge the *product*. If the
rendered screens stop at the free diagnostic, and personas make love or pay conditional on
the paid product they never saw, score those gates **UNTESTED**, not fail. Report the
counts anyway. An UNTESTED gate blocks SHIP: certifying love needs a run that renders a
paid-product session (for example, a mock transcript and its report). The same applies to
Market, whose love_share comes from G7. Size the would-pay **ceiling** instead, and label
it as a ceiling.

**Unreliable.** If a gate's result is mainly an artifact of the panel rather than the quiz
(e.g. cards that told personas their own weakness), mark it UNRELIABLE, explain it, and
fix the cards before the re-run. An UNRELIABLE gate counts neither for nor against.

**Panel size.** Read every `n/8` as a fraction of the personas who ran. A panel smaller
than 8, or missing a persona a gate names, can **rank variants** (calibration) but cannot
return SHIP: the verdict is at best FIX with "panel incomplete".

## Hard fails — override everything

Any one of these makes the verdict KILL (Truth, Status, Market) or FIX-before-anything-else
(Share). Do not average them away.

1. **Truth:** ≥ 4/8 personas call the reveal or the artifact flattering, generic, or horoscope-like —
   *or* the cynic or struggler identifies a concrete factual error in their own finding.
   A diagnostic that's wrong about people is worse than none.
2. **Status:** the status-holder says a peer or candidate posting the artifact would
   *lower* their opinion of that person (Part B question 10). No copy fix rescues an embarrassing artifact; it has to be redesigned.
3. **Share zero:** zero discounted posts *and* zero discounted challenges. Layer 3 is
   broken.
4. **Market:** love market below the floor in `market.md`.

## Friction map

Separately from the gates, the judge produces one row per screen in `SCREENS.md`: which
personas hesitated or soured there, with the line. This is the most actionable output of
the whole run — it is where the fixes come from.

## Predictions

Convert discounted panel rates into predictions for `PREDICTIONS.md`:

```
predicted_real_rate = discounted_panel_rate × deflator
```

The **deflator starts at 0.25 for share and challenge, 0.5 for the others** — an
uncalibrated prior, chosen only because stated-vs-actual sharing is known to diverge
heavily. Replace it per metric as soon as the post-launch log has one data point. Always
print the deflator next to the prediction.

**Viral coefficient (rough):**

```
K ≈ share_rate × entrants_per_share  +  challenge_rate × challenge_accept_rate
```

`entrants_per_share` and `challenge_accept_rate` cannot come from the panel. Take them
from the prior quiz's teardown (`playbook/VIRALITY-TEARDOWN.md` A3). If none exists,
report K as a range across stated assumptions (e.g. entrants/share 0.1–0.5, accept
0.2–0.5) and say that K is the number the panel knows least about.

## Ranking fixes

Each failed gate or friction-map hotspot yields a fix. Rank them by expected effect on
**share rate first, then return rate** — those are the two the playbook's kill criteria
hinge on. A fix must name the screen and the change; "improve the reveal" is not a fix.
