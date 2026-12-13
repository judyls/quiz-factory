# Persona 1 — L5 backend/infra, frontier-lab onsite in 12 days

## Part A — Walk-through

### SCREEN 1 — First paint, Scenario 1 of 12

First thing I see: no landing page, no "unlock your potential" hero, just a question with real numbers in it. 70B on 4xH100, 400ms TTFT, batch 32, 45% util. That's the exact flavor of question I'm scared of. "~12 min" is affordable. Mic button, no thanks, I'm on a work laptop in an open floor plan. I type.

**Continue.**

My answer (typed, ~60s, roughly how I'd say it):

> Fixed batch of 32 is the problem. Requests sit in the queue waiting for the batch to fill, so TTFT eats the wait time, and then once a batch is running nothing new can join until the whole batch finishes, so the GPUs idle at the tail when short sequences finish early. That's why both numbers are bad at once. First change: move to continuous batching (iteration-level scheduling, vLLM-style), so new requests join at the next decode step instead of waiting for a full batch. Probably also cap the batch by tokens instead of request count, and maybe chunk long prefills so one big prompt doesn't block everyone's first token. Number that tells me it worked: p99 TTFT under 400ms at the same request rate, with utilization going up, not down. If util goes up and TTFT doesn't drop, the bottleneck is prefill and I'd look at splitting prefill and decode.

(Honest note: I said "cap by tokens" and I couldn't tell you what the cap should be. I don't know how much KV cache memory a 70B model takes per token on 4 H100s, so I can't tell you how many concurrent sequences fit. I'm vibing on that.)

### SCREEN 2 — Scenario 6 of 12

Okay, this one I can do. It's a "push back on your tech lead" question with a latency budget. 310 + 180 at p99 blows 400, so I see why the TL wants async. But "retract after the fact" on a streamed response means the user already saw it. Answer in my head: run it in parallel with prefill, not after, since prefill takes time anyway; gate the first streamed token on the classifier result; and if it still blows the budget, that's a conversation about a smaller/faster classifier or budget, not about violating policy. Also p99s don't add linearly, which I'd mention.

Scenarios 2–5 in between: a couple I nailed, one about tokens/sec capacity I basically guessed on. That's two now where I guessed the number.

**Continue.** The time is passing fast because they're short.

### SCREEN 3 — Scenario 12 of 12

This is my home turf. Retrying the whole turn re-runs the email and the card charge. Tool-layer retries don't fix it, they just make duplicates more frequent at a different layer. Actual bug: side-effecting tools aren't idempotent. Idempotency key per (turn, tool call), dedupe on the tool side, retry only the failed call, and separate side-effecting tools from read-only ones. Also: 12 tools at 2% timeout each = ~22% of turns have at least one timeout, which is why whole-turn retry is so destructive. That's Kafka exactly-once 101.

**Continue.**

### SCREEN 4 — Scoring

5 seconds to "score against a 6-axis rubric." Fast enough that I'm wondering if it's real or just keyword matching. Fine, I'll see.

### SCREEN 5 — Reveal (5-LOW)

22nd percentile. Ouch, but... yeah. "You named the right components in most answers and sized none of them." That's the most accurate sentence anyone has said about my prep. It's literally my voice note from last week.

What I immediately distrust: "22nd percentile among engineers targeting frontier-lab loops." Among how many? This product clearly just launched. If n=80 people from a Blind thread, fine, say that. Unlabeled percentiles read like a growth hack.

"Requirements scoping 58th" as the strength — meh, faint praise, but it's not wrong.

"DO THIS TONIGHT: say one number before you name any component" — that's actually useful and concrete. I would do it.

I click `See an at-bar answer to scenario 1 →` before anything else. That page decides it for me: if it actually derives the KV cache per token and how many sequences fit, I'm in. If it says "consider continuous batching for improved throughput," I'm out.

**Continue** (assuming the at-bar answer has real arithmetic).

### SCREEN 6 — Share artifact

Looks nice, like a real eval form. Also looks exactly like evidence that I'm interviewing. Nope. Not going anywhere public.

### SCREEN 7 — Share

Pre-filled text says "Fixing that before my onsite." Absolutely not. My manager follows me on LinkedIn. Whoever wrote that default doesn't know who's taking this test: everyone taking it is employed and prepping quietly.

Challenge link: maybe. Not public, but there's one person I'd DM.

Leaderboard per scenario: I'd click this. I want to know if scenario 1 is hard for everyone or just me.

### SCREEN 8 — Signup

I click "1 free AI mock interview." Sign up with my personal Gmail, never work Google. No card, fine.

**Continue.**

### SCREEN 9 — Pricing (after the free mock)

$89 for 30 days of unlimited mocks lands perfectly on my 12-day window. $39/mo is pointless for me; nobody pays monthly for a deadline. Lifetime $249 with "present a migration to a VP" sounds like a different product; I don't care right now. $199 human review is the interesting one, but only if I know the staff engineer has actually done inference work.

## Part B — After the reveal

1. **TRUTH:** I hand-wave capacity math on inference questions; it's right, I already knew it, and it was mildly insulting only because 22nd percentile stings. But it's the first thing that put a number on what I already suspected.

2. **POST:** NONE. Anything that reads "prepping for an onsite" is a no while I'm employed and my manager follows me. The pre-filled text is the worst possible version for me. If I get the offer, I'll post the offer, not the quiz.

3. **WHO SEES IT:** My current manager, and down. That's exactly why it won't exist.

4. **CHALLENGE:** A former teammate from my last job who's in the same loop at a different lab. Signal DM: "this is the first thing I've found that actually asks inference sizing questions with numbers. I got smoked on capacity. do it and tell me your score on #1." That's it, one person.

5. **RETURN:** Tonight, to redo scenario 1 out loud like it says. Then daily for the next 12 days if the mocks are good. After the onsite: never, unless I'm prepping again.

6. **LOVE:** Somewhat disappointed today; very disappointed if the paid mocks turn out to be good. Instead I'd go back to Hello Interview videos plus reading vLLM/serving blog posts and doing the KV-cache math myself on paper. That's worse: it's still videos, and nobody grades me.

7. **PAY:** Yes on $89, my own money, without thinking hard, as long as two things happen first: (a) the at-bar answer for scenario 1 has real derived numbers (KV cache per token, sequences that fit, what the batch cap should be), and (b) the free mock pushes back on me when I hand-wave a number, instead of letting it go. No on $249 lifetime: I'm buying for a deadline, not a hobby. Maybe the $199 human review a few days before the onsite, if the reviewer is credibly inference-experienced.

8. **DEALBREAKER:** "22nd percentile among engineers targeting frontier-lab loops" with no sample size, on a product that obviously just launched, scored in 5 seconds. It makes me wonder what else is made up. Close second: a share text that assumes I'd publicly announce my onsite.

9. **TELL A FRIEND:** "12-minute system design diagnostic with actual inference numbers in it. It'll tell you you can't size a KV cache, which is true, and the free mock is worth a look before you pay for anything."
