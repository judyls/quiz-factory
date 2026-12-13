---
name: audience-panel
description: Emulate a quiz's target audience as an evidence-grounded, adversarial synthetic panel and return a SHIP / FIX / KILL verdict on whether the quiz clears the quality bar — will the cohort finish it, learn something true, share it, send the challenge link, come back, love it enough to pay — and whether the people who love it form a large enough market. Use when a quiz-factory vertical has a CONFIG plus questions, reveal copy, and share-artifact spec (or a live URL), and someone asks "will this go viral", "will the audience love it", "is the quality bar met", "run the audience panel", "audience test", "would they share this", or before any vertical enters Phase 2 (launch of the free diagnostic). Also use after launch to grade the panel's predictions against real numbers.
---

# Audience Panel

**The one-line model:** a synthetic audience can reliably tell you why a quiz *won't*
spread. It cannot prove that it will. LLM personas are agreeable, over-state intent, and
agree with each other. So this skill is a **falsification gate with priced predictions**:
it kills or fixes weak quizzes cheaply before launch, makes numeric predictions, and gets
graded against real launch data so it improves.

Every design choice below is a counter to one of those three biases:

| Bias | Counter |
| --- | --- |
| **Agreeable** (sycophancy) | Default answer is no. Personas include a cynic and a status-holder whose job is to judge, not enjoy. Calibration plants the panel *must* fail. |
| **Intent inflation** (says "I'd share" and wouldn't) | No ratings, only costly behaviours: the exact post text, the named person who gets the challenge link, whose money pays. Judge discounts anything not concrete. |
| **Herding** (one model, one opinion) | Each persona runs in its own subagent, sees only its own card and the quiz. A separate judge scores. Same rule as the factory's counterpart/grader split. |

---

## When to stop before starting

- **No reveal copy or share-artifact spec exists** → stop. Report that layer 2/3 is
  missing; that *is* the finding. The panel cannot judge virality of a quiz with no
  artifact.
- **No CONFIG with a named cohort** → stop. A panel built for "engineers" is noise.

## Inputs

Read from `verticals/<slug>/`: `CONFIG.md`, the question bank, the rubric, the reveal and
artifact sections of the build brief, `RESEARCH-NOTES.md`, and the GTM brief's pricing.
If a live URL exists, walk it in the built-in browser and capture every screen as text;
the live product overrides the spec wherever they differ.

## Workflow

Outputs go in `verticals/<slug>/audience/`. Steps 4 and 5 use subagents.

1. **Render the quiz as screens** → `audience/SCREENS.md`. The exact sequence a cold user
   sees: first paint, Q1, a mid item, the last item, the reveal, the share artifact
   (described as the image would render at 400px in a feed), the pre-filled share text,
   the challenge flow, the signup ask, the paywall. Write **three reveal variants** — a
   low, middle and high scorer — rendered strictly from the spec. Do not improve the copy
   while rendering; the panel tests what was designed, not what you'd prefer.
2. **Build the panel** → `audience/PANEL.md`. 8 personas, evidence-grounded. Follow
   `references/panel.md`. Each persona is assigned the reveal variant their skill implies.
3. **Calibrate** → follow `references/calibration.md`. Build the degraded variants of this
   quiz and run them through the same panel. If the panel cannot rank the plants below
   the real quiz on the gate each plant targets, **its verdict on the real quiz is noise**:
   fix the persona cards and re-run before going on. Never skip this on a vertical's first
   run.
4. **Run sessions** — one subagent per persona, prompts in `references/prompts.md`.
   Launch all 8 in one message so they run in parallel. Each sees only: its persona card,
   `SCREENS.md` with its assigned reveal, and the session protocol. **Never** the
   playbook, CONFIG rationale, rubric doc, or this skill — a panelist who knows the
   intent grades the intent. Save transcripts to `audience/sessions/<persona>.md`.
   **If the reveal depends on answers (open response), run two phases.** Phase 1: personas
   actually answer 3 items that cover the scored axes. A separate **grader** subagent,
   which sees only the answers, the rubric and the reveal spec (never the cards), writes
   each person's reveal. Phase 2: resume each persona with `SendMessage` and show the rest
   of the screens with their own reveal. Don't ask personas to predict how they did; that
   turns findings into confirmations. A pre-rendered reveal tests the template, not the
   product; run 1 on 2026-12-05 learned this.
5. **Judge** — one fresh subagent with the judge prompt, all transcripts, `SCREENS.md`,
   and `references/scorecard.md`. It scores gates with quoted evidence and applies the
   intent discounts. It never played a persona.
6. **Size the love market** → `references/market.md`. Who loved it × how many of them
   exist × how reachable they are. Every number sourced or marked as an estimate.
7. **Write the verdict** → `audience/VERDICT-<YYYY-MM-DD>.md` from
   `templates/VERDICT.template.md`, and append the numeric predictions to
   `audience/PREDICTIONS.md`.
8. **After launch** — when real funnel numbers exist (`METRICS.md`), fill the actuals
   column in `PREDICTIONS.md` and record the miss. A gate the panel keeps mis-predicting
   gets its threshold or persona mix corrected; write the correction into
   `references/calibration.md` § Post-launch log so the next vertical inherits it.

## Hard rules

1. **No 1–10 ratings.** "How much would you like this?" measures politeness. Ask only for
   behaviours with a cost: the post they'd write, the person they'd send it to, the time
   they'd come back, the budget that pays.
2. **Default is no.** Personas are told most people who finish a quiz share nothing. A
   share counts only if it comes with the drafted post *and* the status-holder would not
   think less of the poster.
3. **Every finding quotes the quiz.** Screen, item id, or exact line. "The reveal is too
   harsh" is not a finding; "the band-1 line 'this is where you'd lose the room' reads as
   an insult to the struggler, who closed the tab" is.
4. **Report raw and discounted.** Raw = what personas said. Discounted = what survives the
   judge. Predictions use discounted only.
5. **The verdict names its own falsifier.** End with the cheapest real-world test that
   would prove the verdict wrong — usually five real cohort members walking the quiz, or
   the artifact posted once in the watering hole. Synthetic panels narrow the bet; they
   don't place it.
6. **Do not fix while judging.** The verdict lists the fixes ranked by expected effect on
   share rate. Applying them is a separate step, then re-run the panel (sessions + judge
   only; reuse `PANEL.md` unless the cohort changed).

## Verdict logic

From `references/scorecard.md`:

- **SHIP** — every gate passes, no hard fail, calibration passed.
- **FIX** — no hard fail, ≤ 3 gates fail, each failure has a named fix. Re-run after.
  With 4+ failed gates and no hard fail, allow **one** FIX re-run; still 4+ after it → KILL.
- **KILL** — any hard fail on **Truth** or **Status**, or a *tested* love market below
  the floor.
- **UNTESTED / UNRELIABLE** gates (see `scorecard.md`) block SHIP but don't count as
  fails. A run on the free diagnostic alone can never SHIP. Love needs the paid product
  rendered. Echo the playbook: if both share and return are weak, the vertical failed
  factory gate 2 (status) or 3 (credible rubric). Say so plainly rather than proposing
  copy tweaks.

## Reference files

| File | Read when |
| --- | --- |
| `references/panel.md` | Step 2: the 8 required archetypes, persona card format, evidence rules |
| `references/calibration.md` | Step 3: the plants, pass bar, post-launch log |
| `references/prompts.md` | Steps 4–5: persona session prompt, judge prompt |
| `references/scorecard.md` | Step 5: the 8 gates, thresholds, hard fails, K estimate |
| `references/market.md` | Step 6: sizing the love market |
| `templates/VERDICT.template.md` | Step 7 |
