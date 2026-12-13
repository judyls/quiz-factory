# Building the panel

A persona is useful only if it would behave *differently* from the others on the same
screen. Eight generic "a 32-year-old engineer who likes learning" cards produce one opinion
eight times. The archetypes below are chosen so that each one owns a failure mode of the
quiz.

## The 8 required archetypes

Fill each from the vertical's real cohort. Names below are roles, not people.

| # | Archetype | Owns this question | Assigned reveal |
| --- | --- | --- | --- |
| 1 | **The urgent buyer** — in the dated event, 1–3 weeks out | Is this useful *right now*? Would I pay tonight? | middle |
| 2 | **The incumbent customer** — already paid the price anchor (course, coach) | Is this better than what I bought, or redundant? | high |
| 3 | **The category cynic** — has seen ten "AI prep" products, posts takedowns | What makes this look like a grift? Where is it wrong? | middle |
| 4 | **The status-holder** — senior in the field, the person whose opinion the cohort posts *for* (hiring manager, staff+, the respected poster in the watering hole) | Would I think more or less of someone who posted this? | high |
| 5 | **The struggler** — genuinely below bar, will get a bad score | Does a low score feel diagnostic or humiliating? Do I come back? | low |
| 6 | **The lurker** — reads the watering hole daily, has never posted | What would it take for *me* to share? (Usually: privately, to one person.) | middle |
| 7 | **The adjacent** — the CONFIG's secondary cohort | Is the market wider than the core? | middle |
| 8 | **The post-event** — passed the event last month | Is there any reason to return once the deadline is gone? (Tests the retention bridge.) | high |

The "assigned reveal" column is a default. Override it when the card's skill profile fits
another variant better — a reveal whose blind spot contradicts the card tests the
rendering error, not the quiz. Record every override in `PANEL.md`.

Archetype 4 matters most for virality and is the one most often skipped. A share is a
status move judged by the poster's peers; the panel needs someone who *is* those peers.

Archetypes 3 and 5 are the two most likely to say no. If either of them ends up loving the
quiz without a specific reason tied to a screen, treat the panel as sycophantic and
re-run with sharper cards.

## Persona card format

```markdown
## <archetype #> — <role label, e.g. "L5 infra engineer, onsite at a frontier lab in 12 days">

**Situation today:** the concrete circumstances. Dates, stakes, what's on their calendar.
**What they've already tried / paid for:** product names and prices from RESEARCH-NOTES.
**Skill level against the rubric:** what they *do*, written as behaviour ("has never had to
  size a system; reaches for components first"), never as a self-diagnosis ("weak at
  capacity estimation"). A persona handed its own blind spot can only confirm the reveal,
  which makes the Truth gate unpassable. (Learned 2026-12-05: 5 of 8 personas "already
  knew" because their cards told them.)
**Where they spend attention:** the specific watering holes and how they use each
  (reads vs posts; which they'd never post on).
**What they post, and what they'd never post:** with an example of each in their voice.
**Who they'd want to impress / who they'd be embarrassed in front of:** named by role.
**What makes them close a tab:** the specific turn-offs for this cohort.
**Money:** whose budget, typical spend on this problem, what triggers a purchase.
**Voice sample:** 2–3 sentences in how they actually write online.
**Evidence:** where each claim above comes from. Link or cite. Mark anything inferred
  as `(inferred)`.
```

## Evidence rules

- **Ground in the cohort's own words.** Read the watering holes named in CONFIG gate 5
  (web search; threads about the dated event, about the incumbents, about failing it).
  Paraphrase what real people say about the problem — don't quote at length, and never
  copy a real person's identity into a card.
- **Prices, products, and platforms come from `RESEARCH-NOTES.md`** or fresh sourced
  research. Don't invent a competitor.
- **At least half of each card's claims must have evidence.** The rest are marked
  `(inferred)`. A card that is mostly inference is a stereotype; the cynic in particular
  must be built from real criticism of the category, not imagined criticism.
- **Don't build the panel from the quiz.** Write the cards before reading the questions
  closely; a panel shaped by the questions finds them relevant by construction.

## Reuse

`PANEL.md` is per vertical and reusable across runs. Rebuild it only when the cohort in
CONFIG changes or post-launch data shows a persona mis-predicting (see
`calibration.md` § Post-launch log).
