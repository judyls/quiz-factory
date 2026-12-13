# Persona 8 — post-offer L5, starts at the lab in 2 weeks

## SCREEN 1 — First paint

First thing I see: "frontier-lab loops." My gut says close it. I'm done with this, and I've muted three Hello Interview retargeting ads this month.

What stops me: there's no landing page and no "sign up to see your score". There's just an actual problem, and it's a serving problem, the kind I'll probably be paged on in a month. Also, someone posted this under MY offer post, and four people have DMed me asking how to prep. If it's good I can point them here and stop typing the same advice. If it's slop I'll know in two questions.

So I keep going, but only to vet it for other people. 12 minutes is my limit. If it drags, I'm gone.

The mic button is nice because it doesn't ask for permission upfront. I'm still typing, though. I'm on my couch.

**Scenario 1, my answer (typed):**

> Static batch of 32 is the problem. Requests sit waiting for the batch to form/drain so TTFT blows up, and GPUs idle on padding + stragglers so util is low. Both bad at once = scheduling problem, not capacity.
> Quick size: 70B fp16 ~140GB, 4x80 = 320GB, so ~180GB left for KV. With GQA (80 layers, 8 kv heads, 128 dim) that's roughly 0.3MB/token, so ~500k tokens of KV. 32 seqs is nowhere near memory-bound, you're leaving most of the box empty.
> Change: continuous batching (in-flight, iteration-level), and chunked prefill so long prompts don't stall decodes. Don't touch hardware yet.
> Number: p99 TTFT under 400ms at the same request rate, and tokens/s per GPU going up, not down. If TTFT drops but throughput drops too, you just shrank the batch, you didn't fix anything.

Continue: yes. Honestly that was a good question. The "both bad at the same time" line is the giveaway, and you have to notice it.

## SCREEN 2 — Scenario 6 (`6 left`)

OK, it jumped to 6. Fine. I did 2–5 at about the same pace. A couple were serving and infra ones I was comfortable with. One was more training or data-pipeline flavoured, and I was vaguer on it, gave a reasonable answer but didn't really size it.

This one is a people question dressed up as a systems question. I like that, because that's what the actual job is.

**Scenario 6, my answer:**

> "Async-and-retract doesn't work for streamed output — once tokens hit the user's screen you can't unsee them. Retraction is a UI fiction, and policy says every request, so it's not really our call to skip it.
> But I agree we can't just add it serially: 310 + 180 at p99 is ~490, over 400.
> So run the input classifier in parallel with prefill and gate the first token on it. Cost becomes max(prefill, classifier), not the sum. If prefill p99 is most of that 310, 180 hides under it and we stay around where we are.
> For output, classify in chunks with a small holdback buffer rather than per-token.
> What would flip me: if the classifier p99 tail is longer than prefill p99, then we work on the classifier (distill it, batch it on its own GPUs) rather than relax the gate."

Continue: yes, but I'm skimming the question text faster now. Around "8 left" I nearly bailed because I'd already decided it's good enough to recommend. I'll finish the last one because the counter says I'm close.

## SCREEN 3 — Scenario 12 (`1 left`)

Side effects plus retries. Classic. I've seen this go wrong at my current job, with a double-charged customer.

**Scenario 12, my answer:**

> The bug isn't where the retry lives, it's that the side-effecting tools aren't idempotent. Retrying the whole turn re-sends the email and re-charges the card. Moving retries to the tool layer still double-charges, just more locally.
> Also a timeout isn't a failure — the charge may have gone through and you just didn't hear back.
> Math for why this hurts: 12 tools at 2% each, 1 - 0.98^12 ≈ 21% of turns hit at least one timeout, so whole-turn retry is replaying side effects on ~1 in 5 turns.
> Fix: idempotency key per tool call, minted when the plan is made and reused on every retry; side-effecting tools dedupe on it (or you query status before retrying). Then tool-level retries are fine — for the read-only ones, just retry; for email/card, retry only with the key.
> To the teammate: "Right instinct, wrong layer. Retry at the tool, yes — but only after the tools can tell a retry from a new request."

Scenarios 7–11: probably answered similarly. I'd guess I'm solid on anything latency, sizing or failure-mode shaped, and shakier on anything that wants specific training-infra or eval-pipeline knowledge I never needed.

Where I'm at: I finished, which surprised me. I'm not here for a score, because I already got the only score that mattered. I'm here to decide whether to link it to the people DMing me. If the results screen tries to sell me a prep course, I close it and don't link it. If it tells me something real about how I reason, I might look twice.

---

## ANSWERS

**Scenario 1:**

> Static batch of 32 is the problem. Requests sit waiting for the batch to form/drain so TTFT blows up, and GPUs idle on padding + stragglers so util is low. Both bad at once = scheduling problem, not capacity.
> Quick size: 70B fp16 ~140GB, 4x80 = 320GB, so ~180GB left for KV. With GQA (80 layers, 8 kv heads, 128 dim) that's roughly 0.3MB/token, so ~500k tokens of KV. 32 seqs is nowhere near memory-bound, you're leaving most of the box empty.
> Change: continuous batching (in-flight, iteration-level), and chunked prefill so long prompts don't stall decodes. Don't touch hardware yet.
> Number: p99 TTFT under 400ms at the same request rate, and tokens/s per GPU going up, not down. If TTFT drops but throughput drops too, you just shrank the batch, you didn't fix anything.

**Scenario 6:**

> "Async-and-retract doesn't work for streamed output — once tokens hit the user's screen you can't unsee them. Retraction is a UI fiction, and policy says every request, so it's not really our call to skip it.
> But I agree we can't just add it serially: 310 + 180 at p99 is ~490, over 400.
> So run the input classifier in parallel with prefill and gate the first token on it. Cost becomes max(prefill, classifier), not the sum. If prefill p99 is most of that 310, 180 hides under it and we stay around where we are.
> For output, classify in chunks with a small holdback buffer rather than per-token.
> What would flip me: if the classifier p99 tail is longer than prefill p99, then we work on the classifier (distill it, batch it on its own GPUs) rather than relax the gate."

**Scenario 12:**

> The bug isn't where the retry lives, it's that the side-effecting tools aren't idempotent. Retrying the whole turn re-sends the email and re-charges the card. Moving retries to the tool layer still double-charges, just more locally.
> Also a timeout isn't a failure — the charge may have gone through and you just didn't hear back.
> Math for why this hurts: 12 tools at 2% each, 1 - 0.98^12 ≈ 21% of turns hit at least one timeout, so whole-turn retry is replaying side effects on ~1 in 5 turns.
> Fix: idempotency key per tool call, minted when the plan is made and reused on every retry; side-effecting tools dedupe on it (or you query status before retrying). Then tool-level retries are fine — for the read-only ones, just retry; for email/card, retry only with the key.
> To the teammate: "Right instinct, wrong layer. Retry at the tool, yes — but only after the tools can tell a retry from a new request."

# PART 2

## Part A (continued)

### SCREEN 4 — Scoring

5 seconds of "scoring against a 6-axis rubric." Fine, at least it's short. I'm half expecting an email gate next, and if one shows up I'm gone.

Continue.

### SCREEN 5 — Result

No gate. Good. 80/100 doesn't mean much to me without a reference point, but "percentiles once 300 people, n = 112" is honest. I respect that more than a fake "top 8%."

Then the blind spot quotes me back, and my first reaction is irritation. I wrote that line on purpose. Second read: they're right that I named the axis and then declined to pick a point on it. In the room I'd have said a number. On my couch I didn't bother. So it's a fair hit, and it's specific to what I actually typed. That's the first time a tool like this has done that for me.

The strength is accurate too. Sizing is the thing I'm actually good at, and it's what I told people on LinkedIn mattered.

Continue. I'll click "see an at-bar answer" because I want to see if their answer is actually better than mine or just longer.

### SCREEN 6 — Scorecard

Clean. The dash on "High-level design" makes sense since none of these were "draw the boxes" questions. Shows they aren't inventing a score. Tradeoff at 2/4 stings a little given my own voice sample says "name the tradeoff."

The design is fine. I'd never post it, though. I already have an offer, so posting a score now just reads as needy.

Continue, but I'm in "deciding whether to recommend it" mode, not "me" mode.

### SCREEN 7 — Share

The pre-filled text says "Scenario 12 got me." It didn't. 12 was my cleanest answer. So I'd have to edit it, and that tells me the copy is canned, not built from my results. Small thing, but noticeable.

The scorecard toggle being off by default is correct. I'm leaving it off.

"Send the challenge" is actually the useful button for me. I have a list of people who asked for advice. The leaderboard I don't care about.

Continue. I hover the challenge button, and I'd use it for one person (see below).

### SCREEN 8 — Signup

I clicked the at-bar answer link and it wants signup "to take your first mock interview." No. I don't want a mock interview, I want the answer. I'd back out. If the scenario page `/q/<slug>` is public, I'd get it from there instead. Not signing up.

Close the signup; I'd stop here. I never see Screen 9 organically. Reacting to it anyway since it's in front of me:

### SCREEN 9 — Pricing (seen secondhand)

Everything here is interview prep except one line: "Design Review Mode — defend your RFC to a skeptical staff engineer." That's the only thing on this page I'd want, and it's locked inside a $249 "lifetime" bundle with 40 interview scenarios I'll never touch. Wrong packaging for me.

## Part B

**First question screen — the "do this tonight" sentence, since that's the thing it actually asked me to do:**

> At 400ms I set the admission window to ~20ms, which costs maybe 10–15% of peak tokens/s versus letting batches fill, and I'd widen it if p99 TTFT sits under ~300ms for a sustained hour, i.e. we have headroom to buy throughput back.

(Rough numbers. I'd want to measure the throughput cost, not assert it. But yes, that's the sentence I should've written.)

1. **TRUTH:** I'll identify a tradeoff and then refuse to commit to a point on it unless someone pushes me. It's right, I half-knew it, and it felt accurate and a little annoying, not insulting.

2. **POST:** No scorecard post. I might do a LinkedIn advice post, eventually, maybe a week out:
   > "People keep asking how I prepped for the lab loop. Short version: size it before you design it, and when you name a tradeoff, pick a number on it. I didn't do the second one consistently. A diagnostic I tried this week called me out on exactly that. If you're prepping, scenario 1 here is a good test: [link to the /q/ page]."

   I'd link a public scenario page, not the challenge or my score. I wouldn't use the pre-filled text at all. "Scenario 12 got me" isn't true.

3. **WHO SEES IT:** The ex-coworker prepping for a lab loop who DMed me last week. Slightly up, since I'm admitting a weakness while giving useful advice. My future teammates won't see it or care.

4. **CHALLENGE:** That same ex-coworker. Message: "Try this, 12 min, real numbers. It actually tells you which axis you're weak on. I scored low on tradeoffs, tell me yours." Yes, I'd actually send this one.

5. **RETURN:** Never, for myself, for interviews. If Design Review Mode existed standalone and someone at the lab mentioned it, maybe before my first RFC review. Otherwise no.

6. **LOVE:** Not disappointed, for me. For the people I'd send it to, somewhat. Instead they'd use Hello Interview plus peer mocks, which are slower and never quote your own words back at you.

7. **PAY:** No to the $89 Sprint, since I'm not interviewing. No to $249 lifetime either, because I'd be paying for 40 interview scenarios to get one feature. I'd consider Design Review Mode alone at ~$20–30/mo, or more likely expense it from the new job's learning budget if a teammate vouched for it. It would have to prove it behaves like a real skeptical staff engineer on an actual RFC, not a rubric bot.

8. **DEALBREAKER:** The pre-filled post said "Scenario 12 got me" when 12 was my best answer. That's canned copy pretending to know me, right after the result screen had earned my trust by quoting me accurately. The second biggest was the at-bar answer sitting behind a "take your first mock interview" signup.

9. **TELL A FRIEND:** "12-minute inference-infra system design check with real numbers. It quotes your own answer back at you and tells you which axis you're weak on. Worth it if you're prepping, skip it if you're not."

10. **SEEING IT FROM SOMEONE ELSE:** If a candidate posted it while prepping, it would be neutral to slightly more: shows they're working on it, and the blind spot is honest. If a peer who already has an offer posted it, slightly less, since it reads as fishing. The score itself means nothing to me at n=112.
