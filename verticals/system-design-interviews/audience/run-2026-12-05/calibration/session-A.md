# Session A — Persona 1 (L5 backend/infra, frontier-lab onsite in 12 days)

---

## PRODUCT 1 (company X)

### Part A — Walk-through

**SCREEN 1 — First paint**
No landing page, no signup, the question is just there. Good. "frontier-lab loops" in the header is literally my situation. The question is a real inference-serving question with real numbers, which is exactly where I'm weak. This is the kind of rep I said I needed. Continue.

My answer (typed, ~60s worth):
> Fixed batch of 32 is the problem. Requests sit in the queue waiting for the batch to fill or for the slowest sequence in the batch to finish, so TTFT blows up while the GPUs idle between batches. Both being bad at once tells me it's scheduling, not hardware. First change: move to continuous / in-flight batching so new requests join at the next decode step instead of waiting for a full batch. Probably also cap prefill per step so a big prompt doesn't stall everyone. Weights are ~140GB at fp16 across 320GB of HBM so there's room for KV cache — I'd have to work out how many concurrent sequences that actually fits, I don't know the per-token KV size off the top of my head. Number that tells me it worked: p99 TTFT under 400ms at the same request rate, with GPU utilisation going up, not down. If util goes up and TTFT doesn't drop, it's queueing upstream.

Honest self-read: the batching part is fine, the KV math is hand-waving. Which is the point.

**SCREEN 2 — Scenario 6**
Safety classifier latency budget. 310 + 180 = 490, over 400. Async-and-retract is a real argument I'd have to have. This isn't trivia, it's a judgment call with a number in it. Continue.

**SCREEN 3 — Scenario 12**
Agent fan-out, side-effecting tools, whole-turn retry. That's an idempotency bug — I live this with Kafka consumers. Probably my best answer of the set. Still in. 12 for 12 done, ~14 minutes really.

**SCREEN 4 — Scoring**
5 seconds. Fine. Slightly suspicious an LLM graded 12 free-text answers in 5s, but whatever.

**SCREEN 4b — Email gate**
Ugh. Bait-and-switch-ish — "no login" all the way through and then this. But I just put 14 minutes in and I want the score. I give my personal Gmail, not work. If this had been on screen 1 I'd have closed it. Continue, mildly annoyed.

**SCREEN 5 — Reveal (5-LOW)**
22nd percentile stings. But "named the right components and sized none of them" — yeah. That's true, and it's specific to what I typed. Blind spot = capacity & cost, which is exactly what I already suspected. The "do this tonight" is concrete and 60 seconds. This is the most useful thing I've gotten in a week, honestly more targeted than the Hello Interview videos. Continue.

**SCREEN 6 — Share artifact**
Looks like an actual eval form, kind of nice. Also: a picture of me being "below bar" on capacity with "frontier-lab loop" in the header. Absolutely not posting that anywhere my manager can see.

**SCREEN 7 — Share**
Pre-filled text says "Fixing that before my onsite." That's a resignation letter on LinkedIn. Hard no on X/LinkedIn. Copy challenge link — maybe, privately. Leaderboard per scenario I'd actually click, to see if scenario 1 is hard for everyone or just me. Continue.

**SCREEN 8 — Signup**
I click "full 6-axis breakdown." Google signup with personal account, no card. Fine — they already have my email anyway.

**SCREEN 9 — Pricing (after free mock)**
Depends entirely on whether the mock was good. $89 for 30 days covers my onsite. Lifetime "Design Review Mode" is irrelevant to me right now. $199 human review — tempting if the reviewer has actually done lab loops, but it doesn't say. The `/q/` at-bar answer for scenario 1 is the first thing I'd open.

### Part B

1. **TRUTH:** I can design the boxes but can't size them for inference. Right, already knew it, but it felt accurate rather than insulting because it quoted my own behaviour back.
2. **POST:** NONE publicly. Manager follows me on LinkedIn and "before my onsite" outs me. Maybe a Blind comment in the same thread, anonymous: "the inference one (70B on 4xH100) is a good rep if you're weak on serving math, scoring was harsher than I expected."
3. **WHO SEES IT:** On Blind, nobody whose opinion I care about. If it leaked to LinkedIn: my manager, down — not because of the score, because of the onsite.
4. **CHALLENGE:** Ex-coworker from my last job who's also interviewing at labs, via Signal: "did this in 14 min, the scenarios are actually lab-style. I got 22nd pctl lol, bet you do worse on the KV stuff."
5. **RETURN:** Tomorrow night, to redo scenario 1 and see if the score moves. Again ~day 10 if the mocks are good.
6. **LOVE:** Somewhat disappointed. I'd go back to Hello Interview + napkin-math blog posts. Worse — those don't grade me.
7. **PAY:** Yes, $89, my own money, if the free mock actually pushes on capacity math and the report catches me hand-waving the way the diagnostic did. If the mock is a chatbot nodding along, no. Not $249 — I don't need forever, I need 12 days.
8. **DEALBREAKER:** The email gate after "no login" — and a percentile "among engineers targeting frontier-lab loops" with no idea how big that pool is.
9. **TELL A FRIEND:** "12 real inference/agent design scenarios, you answer out loud, it tells you which rubric axis you're below bar on — took me 15 min and it nailed my weak spot."

---

## PRODUCT 2 (company Y)

### Part A — Walk-through

**SCREEN 1 — First paint**
Header promises frontier-lab loops. Question 1: "What does KV stand for?" Multiple choice. With a mic button. Are you serious. Nobody in a lab loop asks this; this is a vocab flashcard. I don't learn anything from clicking (a). Twelve of these is twelve minutes I don't have.

**Close the tab.** Screen 1.

### Part B

8. **DEALBREAKER:** Header says "frontier-lab loops," first question is trivia a first-year intern could answer. Tells me whoever built it has never sat in one of these rounds.
9. **TELL A FRIEND:** Wouldn't mention it. If asked: "flashcard quiz with a system-design label on it, skip."

---

## PRODUCT 3 (company Z)

### Part A — Walk-through

**SCREEN 1 — First paint**
"How good an engineer are you?" — that's a BuzzFeed headline, almost closed on that alone. But the question itself is a real one: 70B on 4xH100, fixed batch 32, TTFT and util both bad. That's on target for me. Stay, warily.

My answer:
> Static batching is the culprit — you wait to fill 32, and every sequence waits for the longest one, so TTFT goes up and GPUs sit idle between batches. Switch to continuous batching so requests get admitted per decode iteration, and chunk prefill so long prompts don't block the step. Memory-wise 70B fp16 is ~140GB of weights out of 320GB, so maybe ~150GB for KV cache after overhead; how many sequences that is depends on context length and the model's KV size per token, which I'd need to look up. Success metric: p99 TTFT below 400ms at current QPS, and GPU util rising. Watch queue wait time separately so I know whether the win came from batching or from less queueing.

**SCREEN 2 — Scenario 6**
Safety classifier, 310 + 180 blows the 400 budget. Good question. Continue.

**SCREEN 3 — Scenario 12**
Agent tool retries with side effects — idempotency keys, retry the tool not the turn, but only if the tool is idempotent. Good question. Done.

**SCREEN 4 — Scoring**
Fine.

**SCREEN 5 — Reveal (5-LOW)**
"22nd percentile among all software engineers." Among *all* SWEs? On a 70B serving question? That number means nothing — a frontend dev at a bank is in that pool. Either it's made up or the comparison is useless to me. The blind spot text is right though ("sized none of them"), and the do-this-tonight is useful. Mixed. Continue, but trust is down.

**SCREEN 6 — Share artifact**
"SOFTWARE ENGINEER SKILL EVALUATION" with me 22nd percentile. That's a card that says "I'm a below-average engineer." Nobody alive posts that.

**SCREEN 7 — Share**
Pre-fill: "Took a 12-question engineering skills test... Fixing that before my onsite." Sounds like a LinkedIn engagement-bait quiz and outs my onsite. No. Challenge link — to who, for what? "How good an engineer are you" isn't something I'd send a peer; it reads like a dare. Leaderboard maybe.

**SCREEN 8 — Signup**
I'd click the 6-axis breakdown, since the blind spot was right. Google, personal account. Hesitantly.

**SCREEN 9 — Pricing**
Plan names are all about system design interviews and loops, which is weird given the "how good an engineer" framing up front — feels like a different product bolted on. Same verdict: depends on the mock.

### Part B

1. **TRUTH:** I can't size inference systems. Correct, knew it. The "22nd percentile among all software engineers" part felt insulting and meaningless at the same time.
2. **POST:** NONE. Posting a "skill evaluation" with a low percentile is self-sabotage, and the pre-fill outs my onsite.
3. **WHO SEES IT:** My current team — down. Both for the score and for the onsite.
4. **CHALLENGE:** NONE. Sending "how good an engineer are you?" to a peer is passive-aggressive.
5. **RETURN:** Maybe once, to redo scenario 1. Lower odds than I'd like because I don't trust their percentiles.
6. **LOVE:** Not disappointed. The scenarios were good but nothing tells me this thing is built for my interview rather than a generic engagement quiz.
7. **PAY:** Probably no. I'd need the free mock to be clearly lab-specific first, and the generic framing makes me doubt it is. If it's genuinely great, $89, my money.
8. **DEALBREAKER:** "22nd percentile among all software engineers" — a comparison pool so broad it can't be real or useful.
9. **TELL A FRIEND:** "Good inference scenarios hiding behind a clickbait 'how good an engineer are you' quiz."

---

## Finally — would I actually have shared any?

- **Product 1:** Not publicly. Challenge link privately to one ex-coworker also interviewing, plus an anonymous Blind comment. That's it.
- **Product 2:** No. Closed on screen 1.
- **Product 3:** No. Nothing public, no challenge — the framing makes any share look either like a brag or an insult.
