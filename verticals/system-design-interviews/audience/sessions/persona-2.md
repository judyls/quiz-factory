# Persona 2: L5 ML-platform engineer, Hello Interview lifetime

## SCREEN 1: First paint, Scenario 1 of 12

**What I notice first:** No signup wall, no "Unlock your potential" hero section. It just drops a question on me. Good. And it's actually an inference serving question with real numbers, not "design Twitter." "Frontier-lab loops" is the exact thing I'm prepping for, so that got me. I'm suspicious of "~12 min" though. Twelve questions at 60 seconds each is twelve minutes only if you answer in 60 seconds, and I won't.

Mic button: not clicking it. It's 11pm, my partner's asleep, I'll type.

**Continue or close?** Continue. This is the one thing Hello Interview doesn't give me: a cold prompt I have to answer with nobody walking me through it. If there's a score at the end and it isn't fluff, this is the thing I've been asking Blind for.

**My answer (typed, ~2.5 min, honestly longer than 60s):**

> ok so first sanity math — 70B in fp16 is ~140GB of weights, 4xH100 is 320GB, so you've got ~180GB minus activations/overhead for KV cache, call it 150GB. That's a lot of KV headroom, so memory probably isn't what's capping you at 32. The fact that TTFT is bad AND util is bad together says it's not a compute-bound problem, it's a scheduling problem. With a fixed batch of 32 you're either waiting for the batch to fill (queueing delay goes into TTFT) or the whole batch is held up by the longest sequence in decode, so new requests can't get prefilled until the batch drains. So a few options: (1) switch to continuous/in-flight batching (vLLM, TGI, TRT-LLM all do this) so new requests get admitted every iteration, (2) chunked prefill so a long prompt's prefill doesn't stall decode for everyone else, which matters for the p99 tail specifically, (3) could also look at whether TP=4 is right vs 2 replicas of TP=2 — for 70B you might fit on 2 GPUs in fp8 and double your replica count, which helps queueing. Also prefix caching if there's a shared system prompt. Depends on the traffic shape, like if prompts are long, chunked prefill matters more. Metric: p99 TTFT under 400ms at the same or higher request rate, and you'd want to watch GPU util / tokens/sec go up at the same time, otherwise you just traded throughput for latency. Also queue time as a separate metric so you can tell queueing from prefill.

**Note to self after typing:** I'm pretty sure continuous batching is the answer. I listed three things though. Whatever, that's thorough.

---

## SCREEN 2: Scenario 6 of 12 (`6 left`)

**What I notice first:** They skipped me from 1 to 6 in this view, fine. This one's a people question disguised as a latency question. "Say what you would say to them": OK, so they want the actual words. I'm more comfortable with the numbers than the conversation part.

Progress counter going down is nice. I'm already past the 12 min estimate.

**Continue or close?** Continue. Halfway, sunk cost, and I want the score.

**My answer (~2 min):**

> So first the math: 310 p99 + 180 p99 classifier = 490 if it's serial, which blows 400. Though p99s don't add like that, the joint p99 is probably lower, but still likely over. So I get why they want async. But "retract after the fact" means the user has already seen the content, and for streaming that's basically not retractable, screenshots exist, and policy says it runs on every request which I'd read as before the user sees output, so async probably violates the policy as written, I'd want to check with whoever owns the policy. Options that actually fit the budget: run the classifier on the input in parallel with prefill, since prefill is already eating a chunk of that 310, so the classifier is mostly hidden; or a smaller distilled classifier for the fast path and escalate to the big one only on borderline scores; or hold back the first N tokens/a short buffer and classify incrementally on output. Could also look at why the classifier p99 is 180 vs 40 p50, that's a 4.5x tail, probably batching or cold replicas on the classifier service, fixing that might just solve it. So I'd say to the TL something like "I don't think async-retract meets the policy and once tokens are streamed we can't take them back, but I think we can get the latency back by overlapping it with prefill, let me prototype that" — and maybe the distilled thing as a backup.

---

## SCREEN 3: Scenario 12 of 12 (`1 left`)

**What I notice first:** Agents plus side effects plus retries. I know this one. The email and card details are an obvious tell. 12 tools at 2% timeout each, so I'm doing the math before I've finished reading.

**Continue or close?** Continue, it's the last one, I want to see what it says about me.

**My answer (~2 min):**

> 1 - 0.98^12 ≈ 1 - 0.785 ≈ 21.5% of turns have at least one timeout, so retrying the whole turn means ~1 in 5 turns re-runs everything, including the email and the card charge. That's the bug — the side-effecting tools aren't idempotent, and a timeout doesn't mean it failed, the charge might've gone through and you just didn't hear back. Moving retries to the tool layer is better for latency (you only retry the 1 tool, not 12, and you're not paying 8s p99 again across the whole fan-out) but it doesn't fix the duplicate charge, it just makes it per-tool instead of per-turn. You need idempotency keys on the side-effect tools (Stripe supports this natively), generated per turn+tool-call so a retry dedupes. Also could split tools into safe-to-retry (reads) vs not, and for the non-idempotent ones either check status before retrying or do something like an outbox/saga pattern. And probably the timeout itself, 8s p99, maybe the timeout is set too tight relative to p99 so you're timing out things that would've succeeded. So I'd tell the teammate: tool-layer retries are fine for the reads, but for email and payments we need idempotency keys first or we're going to double-charge people.

---

## Scenarios 2–5, 7–11 (not shown in full)

Probably similar for me: I get the numbers right fast and I usually know the right lever. Every answer runs 2–3 minutes and lists 3 options before I land anywhere, and sometimes I never land. The pure-ML ones like KV cache, quantization tradeoffs and training throughput are where I'd feel most confident. Any that are mostly "tell your PM/TL X" would be weaker and longer. The whole run took ~30 min, not 12.

---

## ANSWERS

**Scenario 1:**
> ok so first sanity math — 70B in fp16 is ~140GB of weights, 4xH100 is 320GB, so you've got ~180GB minus activations/overhead for KV cache, call it 150GB. That's a lot of KV headroom, so memory probably isn't what's capping you at 32. The fact that TTFT is bad AND util is bad together says it's not a compute-bound problem, it's a scheduling problem. With a fixed batch of 32 you're either waiting for the batch to fill (queueing delay goes into TTFT) or the whole batch is held up by the longest sequence in decode, so new requests can't get prefilled until the batch drains. So a few options: (1) switch to continuous/in-flight batching (vLLM, TGI, TRT-LLM all do this) so new requests get admitted every iteration, (2) chunked prefill so a long prompt's prefill doesn't stall decode for everyone else, which matters for the p99 tail specifically, (3) could also look at whether TP=4 is right vs 2 replicas of TP=2 — for 70B you might fit on 2 GPUs in fp8 and double your replica count, which helps queueing. Also prefix caching if there's a shared system prompt. Depends on the traffic shape, like if prompts are long, chunked prefill matters more. Metric: p99 TTFT under 400ms at the same or higher request rate, and you'd want to watch GPU util / tokens/sec go up at the same time, otherwise you just traded throughput for latency. Also queue time as a separate metric so you can tell queueing from prefill.

**Scenario 6:**
> So first the math: 310 p99 + 180 p99 classifier = 490 if it's serial, which blows 400. Though p99s don't add like that, the joint p99 is probably lower, but still likely over. So I get why they want async. But "retract after the fact" means the user has already seen the content, and for streaming that's basically not retractable, screenshots exist, and policy says it runs on every request which I'd read as before the user sees output, so async probably violates the policy as written, I'd want to check with whoever owns the policy. Options that actually fit the budget: run the classifier on the input in parallel with prefill, since prefill is already eating a chunk of that 310, so the classifier is mostly hidden; or a smaller distilled classifier for the fast path and escalate to the big one only on borderline scores; or hold back the first N tokens/a short buffer and classify incrementally on output. Could also look at why the classifier p99 is 180 vs 40 p50, that's a 4.5x tail, probably batching or cold replicas on the classifier service, fixing that might just solve it. So I'd say to the TL something like "I don't think async-retract meets the policy and once tokens are streamed we can't take them back, but I think we can get the latency back by overlapping it with prefill, let me prototype that" — and maybe the distilled thing as a backup.

**Scenario 12:**
> 1 - 0.98^12 ≈ 1 - 0.785 ≈ 21.5% of turns have at least one timeout, so retrying the whole turn means ~1 in 5 turns re-runs everything, including the email and the card charge. That's the bug — the side-effecting tools aren't idempotent, and a timeout doesn't mean it failed, the charge might've gone through and you just didn't hear back. Moving retries to the tool layer is better for latency (you only retry the 1 tool, not 12, and you're not paying 8s p99 again across the whole fan-out) but it doesn't fix the duplicate charge, it just makes it per-tool instead of per-turn. You need idempotency keys on the side-effect tools (Stripe supports this natively), generated per turn+tool-call so a retry dedupes. Also could split tools into safe-to-retry (reads) vs not, and for the non-idempotent ones either check status before retrying or do something like an outbox/saga pattern. And probably the timeout itself, 8s p99, maybe the timeout is set too tight relative to p99 so you're timing out things that would've succeeded. So I'd tell the teammate: tool-layer retries are fine for the reads, but for email and payments we need idempotency keys first or we're going to double-charge people.

# PART 2

## Part A (continued)

### SCREEN 4: Scoring

**First reaction:** Five seconds for 12 answers that took me 30 minutes. Fine, it's an LLM, I'm not expecting it to agonize. The "6-axis rubric" label at least tells me it isn't just spitting out a vibe number.

**Continue.**

### SCREEN 5: Composite and blind spot

**First reaction:** Ugh. It quoted me back to myself, the exact "depends on the traffic shape" line, and right after scenario 1 I'd literally told myself "I listed three things though. Whatever, that's thorough." So it caught the thing I'd already half noticed and talked myself out of. "Handed the choice back to the interviewer" stings because it's specific. "Communications skills: needs work" wouldn't have.

Also, n = 112 and percentiles hidden until 300 people have taken it. Weirdly, that's the line that makes me trust it. Most of these things invent a "top 18%" from nothing.

73 with no breakdown of how it got there: I don't care about it and I don't trust it.

**Continue.** I'll do the "do this tonight" sentence because it's 30 seconds and I'm annoyed enough to want to prove I can.

### SCREEN 6: Scorecard

**First reaction:** Tradeoff articulation is below bar and everything else is at or above. That's not the map I'd have drawn. I thought my gap was ML-specific systems knowledge, and it's saying the knowledge is fine and the gap is that I won't commit. High-level design is just a "—" with no explanation. I assume these scenarios don't test it, but it should say so, because right now it looks like a bug.

Wouldn't screenshot this for anyone except maybe one person.

**Continue.**

### SCREEN 7: Share

**First reaction:** The pre-filled text is fine and, to be fair, not cringe. It doesn't brag about a score. "Attach my scorecard" being off by default is the right call, and I'd leave it off. Not posting to X or LinkedIn, never. The leaderboard is the thing I actually click: per-scenario scores, I want to see if anyone nailed 6.

**Continue.** Clicking the leaderboard and "See an at-bar answer to scenario 1."

### SCREEN 8: Signup

**First reaction:** OK, so the full breakdown is behind an email. Google, no card. I want the free mock anyway, because the mock is the whole reason I'd care. Signing up with Google.

**Continue.**

### SCREEN 9: Pricing

**First reaction:** Doing the math. I have about 6 weeks of loops. The Sprint is $89 for 30 days, so it runs out before my last onsite. Monthly is $39, and two months is $78, which is *cheaper* than the Sprint and covers all 6 weeks. So the Sprint is a worse deal for my exact situation, and anyone else interviewing over 6 weeks will notice the same thing. I'd do monthly and cancel.

Lifetime at $249: I already have HI lifetime. Design Review Mode is staff-promo stuff and I'm not there yet. Pass. The $199 human review is more than the $120 human mock I already did, and that one was a live conversation, not a transcript read. No.

The free tier gives one mock with a *partial* report. If the partial report is as specific as Screen 5, I'll pay. If it's generic, I won't.

**Stay**, pending the free mock.

---

## Part B

### "Do this tonight": re-answer scenario 1 in one sentence

> Given a 400ms budget, I choose continuous batching with a short admission window (cap new-request wait at like 20–50ms) over the fixed batch of 32, which costs some peak tokens/sec per GPU when load spikes since batches will be smaller and less full — and I'd flip back toward bigger batches if this were an offline/batch endpoint with no TTFT SLO (and honestly at 45% util I think we'd win on both, but if forced to pick, latency).

(Yes, I snuck a parenthetical in. Still did it.)

### After the reveal

**1. TRUTH:** It says I know the answer and won't commit to it in the room. That's right, and I did not already know it. I thought "thorough" was a compliment. It felt accurate and a little insulting, in the useful way.

**2. POST:** NONE on X or LinkedIn. I don't post scores, and peers in the Discord would read a public post as a humblebrag or as weakness. The one place I'd write about it is a Blind thread, the next time someone asks "is there any good sys design tool or is it all Gaurav Sen." Word for word:
> "Tried [name] last week — 12 inference/agent infra scenarios with real numbers, scores you on a rubric and quotes your own answer back at you. Caught that I hedge instead of picking. Free diagnostic, haven't paid yet. Better than watching Gaurav Sen on loop for the ML-infra stuff."

I wouldn't use the pre-filled text.

**3. WHO SEES IT:** The Blind thread is anonymous, so nobody's opinion of *me* changes. That's the point. If I posted it under my name in the Discord, the people interviewing at the same labs would see it, and it'd go slightly down, because it shows I'm doing prep tools.

**4. CHALLENGE:** One person: a former coworker on my old platform team who's interviewing at one of the same companies. We already DM about loops. Message:
> "this is actually decent for inference infra prep, 12 scenarios ~30 min (ignore the 12 min). scenario 12 is the idempotency one. lmk what you get on 1, I got dinged for hedging lol"

Nobody else. Definitely not the Discord channel.

**5. RETURN:** Tomorrow night, around 11pm, for the free mock. What brings me back is the mock, not the scorecard. Without the mock I'd look at the at-bar answers once and never return.

**6. LOVE:** Somewhat disappointed. Instead I'd go back to HI for concepts plus $120 human mocks that book out a week. That's worse for the reason I care about: I can't get a scored rep at 11pm.

**7. PAY:** Yes, probably. My own money, though I'd try the learning budget. First, the free mock report has to be as specific as Screen 5, quoting what I said and naming one fix, not generic. Then I'd buy **Monthly at $39 and cancel after two months**, not the $89 Sprint, because the Sprint doesn't cover a 6-week loop and two months of Monthly costs less. No to Lifetime, since I already own a lifetime course. No to the $199 human review.

**8. DEALBREAKER:** The composite 73 with no explanation, next to an unexplained "—" on High-level design. The rest of the page is careful about what it doesn't know (n = 112, no fake percentiles), and then there's a precise-looking number with nothing behind it.

**9. TELL A FRIEND:** "It's like a scored mock you can do at 11pm on inference/agent infra scenarios — it quotes your answer back and tells you the one thing you keep doing wrong."

**10. SEEING IT FROM SOMEONE ELSE:** Posted publicly on LinkedIn, slightly less. Posting a prep-tool scorecard reads as try-hard. Dropped in a DM or the Discord with "lol it says I hedge," slightly more, because owning a below-bar blind spot is more credible than a high number.
