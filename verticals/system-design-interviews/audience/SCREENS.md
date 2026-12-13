# SCREENS — system design diagnostic, as a cold user sees it (v2)

**Rendered 2026-12-12 from the fixed spec** (`01-BUILD-AGENT.md` layers 1–3 after the
three panel fixes; `03-GTM-AGENT.md` pricing; `questions.json` v0.1.0). Previous version:
`SCREENS-2026-12-05.md`. Copy choices the spec doesn't fix are marked `[rendered]`.

**Changed from v1:** (1) share text and challenge-first share screen; (2) no unlabelled
percentile; at launch n < 300, so bands are shown; (3) the reveal quotes the user's own
sentence.

**How the run works:** panelists actually answer scenarios 1, 6 and 12 (phase 1). A
separate grader agent, which never plays a persona, then writes each panelist's screen 5
and 6 from their real answers, using `rubric.md` and the spec (phase 2). Truth now tests
specificity against real answers, though the grader is still an agent imitating the
product's grader.

---

## PHASE 1

### SCREEN 1 — First paint (no landing page, no login, no start button)

Small header: `System design diagnostic · frontier-lab loops · 12 scenarios · ~12 min`
Progress: `12 left`

**Scenario 1 of 12** — shown immediately with a text box. A mic button sits beside it;
mic permission is never requested before the user clicks it.

> We serve a 70-billion-parameter model on replicas of four H100s. Our p99
> time-to-first-token target is 400 milliseconds. Right now we use a fixed batch size of
> 32: p99 time-to-first-token is sitting at 1.2 seconds, and the GPUs are only 45 percent
> utilised. Both numbers are bad at the same time. What do you change first, and what
> number tells you it worked?

Under the box: `Answer like you would out loud in the room. ~60 seconds.` `[rendered]`

### SCREEN 2 — Scenario 6 of 12 (`6 left`)

> Policy says a safety classifier runs on every request. It costs 40 milliseconds at p50
> and 180 at p99. Our time-to-first-token budget is 400 milliseconds and we are already
> at 310 at p99. Your tech lead says: just run it asynchronously and retract anything bad
> after the fact. You disagree. Say what you would say to them.

### SCREEN 3 — Scenario 12 of 12 (`1 left`)

> An agent fans out to 12 tools per turn. Some have side effects — one sends email, one
> charges a card. p99 tool latency is 8 seconds and each tool times out about 2 percent of
> the time. Today, when any tool times out, the orchestrator retries the whole turn. A
> teammate's fix is to add retries at the tool layer instead. Where is the actual bug, and
> what do you say to them?

(Scenarios 2–5 and 7–11 follow the same format: one stated situation with hard numbers,
one decision plus reason, ~60 seconds each.)

---

## PHASE 2

### SCREEN 4 — Scoring

`Scoring your 12 answers against a 6-axis system design rubric…` (about 5 seconds)

### SCREEN 5 — Reveal (no login)

**Written per user by the grader** in this shape:

```
Composite <score> / 100
Percentiles appear once 300 people have taken it (n = 112 so far).

BLIND SPOT — <axis> · <below bar | at bar>
Scenario <n>, you said: "<the user's own sentence, quoted exactly>"
<one or two sentences: what that shows, and what it costs in a real loop>

STRENGTH — <axis> · <at bar | above bar>
Scenario <n>, you said: "<the user's own sentence>"
<one sentence>

DO THIS TONIGHT
<one concrete 60-second action tied to the blind spot>

See an at-bar answer to scenario <n> →
```

Under it: `Locked: full 6-axis breakdown · drill plan · retake & track progress · 1 free
AI mock interview — [Sign up free]`

### SCREEN 6 — Scorecard image (only shown in a post if the user turns it on)

Styled as an interview evaluation form. Dark theme, monospace labels, thin rules.
Header: `SYSTEM DESIGN · FRONTIER-LAB LOOP · DIAGNOSTIC EVALUATION`
Six rows, each with four boxes, one filled (`0 no signal / 1 below bar / 2 at bar / 3 above
bar`): Requirements scoping · Capacity & cost estimation · High-level design · Deep dive &
failure modes · Tradeoff articulation · Communication
Footer: `Blind spot: <axis>` · `Strength: <axis>` · `n = 112 takers` · wordmark and URL.
No percentile.

### SCREEN 7 — Share

Primary, largest button first:
`[Send the challenge]` — "Send to someone prepping: same 12 scenarios, compare after."

Secondary, smaller: `[Post to X]` `[Post to LinkedIn]`
Pre-filled post text:
> 12 system design scenarios on inference infra, with real numbers, not "design bitly".
> Scenario 12 got me.

Toggle under it, **off by default**: `☐ Attach my scorecard`

Also visible: `Leaderboard — see how everyone scored on each scenario →`

### SCREEN 8 — Signup (only if they click a locked item)

`Sign up free to see the full breakdown and take your first mock interview.`
Email or Google. No card.

### SCREEN 9 — Pricing (shown after the free mock's report)

| Plan | Price | What you get |
| --- | --- | --- |
| Free | $0 | Diagnostic, full reveal, scorecard, 1 AI mock with partial report |
| **Loop Sprint** | **$89 one-time** | 30 days unlimited AI mock system design interviews, all 40 scenarios, drills, progress tracking |
| Monthly | $39/mo | Same, recurring |
| Lifetime | $249 | Everything + **Design Review Mode** (defend your RFC to a skeptical staff engineer, run a design review, present a migration to a VP) + new scenarios forever |
| Human review | $199 | A real staff engineer reviews one session transcript |

Scenario pages (`/q/<slug>`): each scenario has a public page with the problem, the
tradeoff space, and a worked at-bar answer.
