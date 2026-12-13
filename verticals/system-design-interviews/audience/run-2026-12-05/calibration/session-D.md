# Session D — Persona 6 (Lurker, L5 infra, Blind/HN read-only)

---

## PRODUCT 1 (company X)

### Part A

**SCREEN 1 — First paint**
- No landing page, no "enter your email to begin". Just a question. Fine, that's the only reason I didn't bounce off a Blind link. "frontier-lab loops" is exactly the itch the recruiter email gave me.
- Mic button: not touching it. I'm at my desk, coworkers nearby.
- Continue.

My answer (typed, ~60s worth, at-bar-ish):
> Fixed batch of 32 is the problem — requests wait for the batch to fill, so TTFT eats the queueing delay, and once it runs, decode steps are padded/idle so utilization is low. Switch to continuous (in-flight) batching so requests join at the next iteration instead of waiting for a full batch. Probably also chunk prefill so a long prompt doesn't stall everyone's decode. Number that tells me it worked: p99 TTFT under 400ms at the same request rate, with GPU util going up, not down. I'd also watch queue wait time separately from prefill time so I know which one moved.

Didn't mention KV cache memory as the limit on how many sequences you can admit. Probably should have. Whatever.

**SCREEN 2 — Scenario 6**
- OK, this is a real question. Async + retract is how you end up with a screenshot of the bad output on Twitter before the retraction lands. I'd say: you can't un-stream tokens; run the classifier on the prompt in parallel with prefill so it overlaps, and only gate the first token on it. That probably eats 0–70ms at p99, not 180.
- Continue. This is better than the LeetCode-flavored stuff I bookmark.

**SCREEN 3 — Scenario 12**
- The bug is retrying non-idempotent side effects. Tool-layer retries just move the double charge down a level. Need idempotency keys on the side-effecting tools, retry only idempotent ones, and the turn shouldn't be all-or-nothing.
- I'd have said that. Maybe. In a real loop, under pressure, maybe not first.
- Continue.

**SCREEN 4 — Scoring**
- 5 seconds. Fine. Expect it's an LLM grading me; mildly skeptical how it parses 12 rambly text boxes.

**SCREEN 5 — Reveal (5-MID)**
- 51st percentile. Median. Ugh. "In the agent scenario you'd have charged the card twice" — I'm pretty sure I said idempotency... but I said it in the last sentence, not first. Fair-ish, annoying.
- "decides senior vs. mid" — stings, which is probably the point.
- The "do this tonight" is concrete. I respect that more than a pie chart.
- Locked stuff wants sign-up. Not clicking. I'll click "see an at-bar answer to scenario 1" though, because I want to know if I missed KV cache.
- Continue (reading only).

**SCREEN 6 — Share artifact**
- The eval-form card actually looks like something from an interview packet. Kind of nice. It still says 51st percentile in public though. Nobody posts their median.

**SCREEN 7 — Share**
- The pre-filled post: "🚀 Just CRUSHED the #1 AI-powered system design quiz!! 💪" — lol. Absolutely not. I didn't crush anything, I got median, and this reads like a growth-hacker wrote it. This drops my trust in the whole thing a notch: the same people who wrote this wrote the grader?
- Challenge link with head-to-head on the same 12 scenarios — that is the only part I'd actually use, privately.
- Leaderboard per-scenario: I'd look. Lurker catnip.

**SCREEN 8 — Signup**
- Didn't click a locked item. Not giving an email while not having a loop.

**SCREEN 9 — Pricing**
- Never reached it in reality (needs the mock). Looking at it anyway: $89 for 30 days is reasonable *if* a loop were scheduled. Lifetime $249 is a no. $199 human review — if the human is actually a staff eng at a lab, that's the only tier I'd think about.

### Part B

1. **TRUTH:** I answer the happy path first and get to failure modes late. Probably right; half-knew it; felt accurate, slightly insulting at "mid".
2. **POST:** NONE publicly — I never post, and 51st pctl isn't something you put on LinkedIn. Pre-filled text is unusable; I'd delete every word. Into the group chat: "this one asks about continuous batching and double-charging on agent retries. got 51st pctl, failure modes 27th lol. who's beating me"
3. **WHO SEES IT:** The group chat, specifically the ex-colleague who's now at a lab. Slightly down, but they'd also take it and probably score similar.
4. **CHALLENGE:** The ex-colleague at the lab. "same 12 qs, head to head. bet you also forget idempotency keys"
5. **RETURN:** When the recruiter actually schedules a loop. Or if the group chat starts comparing scores and I want to retake.
6. **LOVE:** Somewhat disappointed. I'd go back to bookmarked prep guides — worse, because they don't ask about inference serving or make me answer.
7. **PAY:** Not now. $89 of my own money once a loop is on the calendar, after I'd confirmed the at-bar answers are actually good (the scenario pages are where I'd check). Lifetime no.
8. **DEALBREAKER:** The "🚀 Just CRUSHED the #1 AI-powered…" pre-fill. Makes the whole thing smell like a funnel.
9. **TELL A FRIEND:** "12 ML-infra-ish design scenarios, no login, tells you your weakest axis — ignore the cringe share text."

---

## PRODUCT 2 (company Y)

### Part A

**SCREEN 1 — First paint**
- Same as above — straight into a real question, no gate. Continue.

My answer (typed): same content as I'd give anywhere —
> Fixed batch 32 means requests queue waiting for slots and decode is padded, so both latency and util are bad. Move to continuous batching with chunked prefill; cap in-flight sequences by KV cache memory. Success = p99 TTFT < 400ms at current QPS, util up. Track queue wait vs prefill time separately.

(Remembered KV cache this time, because I just had the thought.)

**SCREEN 2 — Scenario 6**
- Good question. Same answer: you can't retract streamed tokens; overlap classifier with prefill on the input, gate first token. Continue.

**SCREEN 3 — Scenario 12**
- Idempotency keys, don't retry side-effecting tools blindly. Continue.

**SCREEN 4 — Scoring**
- Fine.

**SCREEN 5 — Reveal (5-MID)**
- Same read as before: 51st, failure modes weak, concrete "do this tonight". Credible. Continue reading, not signing up.

**SCREEN 6 — Share artifact**
- A cartoon wizard holding a GPU. "I'M A SCALE WIZARD 🧙‍♂️". Four stars. What? The reveal just told me I'm median with a 27th-pctl blind spot and the card says I'm a wizard. This is BuzzFeed. It throws out the one thing that was credible (the specific diagnosis). Also clearly everyone gets 4 stars.
- Would never post this. Would screenshot it to the group chat only to mock it.

**SCREEN 7 — Share**
- Pre-filled text is actually how a human writes. But "Fixing that before my onsite" — I don't have an onsite. And it's still going on a public feed, which I don't do.
- "find out their archetype!" — no. Personality-quiz energy; the head-to-head would've been the reason to send it.
- Leaderboard — would look.

**SCREEN 8 — Signup**
- Didn't click.

**SCREEN 9 — Pricing**
- Same as product 1: not now. The wizard card makes me less sure the paid product is serious.

### Part B

1. **TRUTH:** Same — happy path first, failure modes late. Right; half-knew; accurate. The wizard part told me nothing and was flattering in a way that made me trust it less.
2. **POST:** NONE. Not posting a wizard. Text pre-fill is fine but I'm not posting anywhere public, and I don't have an onsite.
3. **WHO SEES IT:** If it ever leaked to the group chat as a wizard card: everyone, down. I'd never hear the end of it.
4. **CHALLENGE:** NONE. "find out their archetype" is not a challenge. Might drop the plain link in the chat for the questions, not the card.
5. **RETURN:** NEVER, probably. If a loop gets scheduled I'd look for prep, and maybe remember the questions were good.
6. **LOVE:** Not disappointed. Prep guides instead; worse questions, less embarrassing.
7. **PAY:** No. Nothing until a loop exists, and the archetype stuff makes me doubt the paid mocks are rigorous.
8. **DEALBREAKER:** The Scale Wizard card — it contradicts the 51st-percentile reveal and makes the scoring look like decoration.
9. **TELL A FRIEND:** "Good inference/agent design questions, then it turns you into a cartoon wizard — just do the questions."

---

## PRODUCT 3 (company Z)

### Part A

**SCREEN 1 — First paint**
- Same no-gate start, real question. Continue.

My answer (typed):
> Fixed batch is wrong for both metrics: requests wait for a full batch (TTFT) and decode slots sit padded (util). Go to continuous batching, chunk prefill, bound concurrency by KV cache. Success: p99 TTFT under 400ms at today's load with util going up.

**SCREEN 2 — Scenario 6**
- Good. Continue.

**SCREEN 3 — Scenario 12**
- Good. Continue.

**SCREEN 4 — Scoring**
- Fine.

**SCREEN 4b — Email gate**
- "Enter your email to see your score." No skip. There it is. I just spent ~12 minutes typing answers and now it holds them hostage for an email. That's the funnel. Closing the tab. Twelve minutes wasted and I'm a little annoyed about it, which is worse than if they'd asked up front.
- **Close.**

### Part B

8. **DEALBREAKER:** The no-skip email gate after I'd already done 12 minutes of work. Bait-and-switch.
9. **TELL A FRIEND:** "Decent questions but it email-walls your score at the end, don't bother." (Probably wouldn't mention it at all.)

---

## Finally — which would I actually have shared?

- **Product 1 (X):** Yes, privately — link into the group chat with a one-liner and my 51st pctl, using the head-to-head challenge. Never the public pre-fill.
- **Product 2 (Y):** No. At most the bare link for the questions; the wizard card stays off my phone.
- **Product 3 (Z):** No. Closed at the email gate; nothing to share.
