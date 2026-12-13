# Persona 3: the category cynic (senior SRE)

## SCREEN 1: First paint, Scenario 1 of 12

**First thing I notice:** no landing page, no "unlock your potential", no signup wall, no emoji. You get a question with real numbers in it. That's already more than the $25/mo thing I cancelled. "frontier-lab loops" in the header is a bit try-hard. The mic button not asking for permission until I click it is the right call, and I did notice.

The question itself is good. Two bad numbers at once is the point: you can't fix it by just turning one knob, so a keyword-dropper is going to say "add more GPUs" and look dumb. Fine. I'll bite.

**Continue?** Yes, for now. I want to see how it scores this before I decide what I think.

**My answer (typed, not spoken; I'm not talking to my laptop):**

> Fixed batch of 32 means requests sit in the queue waiting for the batch to fill (or waiting behind a batch that's still decoding), so you get high latency AND idle GPUs. Static batching is the bug. Move to continuous/in-flight batching so new requests join at the next iteration instead of waiting for the whole batch to finish. Probably chunk the prefill too so long prompts don't stall everyone. Number: queue wait time per request, broken out from prefill time. If p99 queue wait drops and TTFT goes with it, it worked. Util going up is nice but it's not the success metric. If TTFT is still bad after that, you're compute-bound on prefill and it's a capacity problem, not a batching problem.

## SCREEN 2: Scenario 6 of 12 (`6 left`)

**First thing I notice:** it skipped me from 1 to 6, so I'm seeing a sample. Whatever. This is a people question wearing an infra costume, and that's actually how these things go in real life. "Retract after the fact" is the kind of thing a tech lead says right before an incident review.

**Continue?** Yes.

**My answer:**

> Retraction isn't a thing. Once the tokens are streamed, the user has them: screenshot, copy-paste, whatever. "Async and retract" means the policy is violated on every bad response and we pretend it isn't. Also the math doesn't work the other way either: 310 + 180 is 490, over budget. So don't run it after, run it alongside. Kick off the classifier on the input in parallel with prefill and hold the first token until it returns. You only pay for the part of the classifier that's longer than prefill, not the full 180. If that still blows p99, then we go back to whoever owns the policy and talk about a cheaper classifier or a different budget. We don't quietly ship something that breaks the policy.

(I didn't say anything about checking the output side. I know. 60 seconds.)

## SCREEN 3: Scenario 12 of 12 (`1 left`)

**First thing I notice:** finally one in my lane. Email and card charge in the same fan-out, whole-turn retry. I've been paged for this exact bug. If the scorer gives full marks for saying "exponential backoff" I'm closing the tab and writing the post.

**Continue?** Yes, to see the result. That's the only reason anyone finishes these.

**My answer:**

> The bug is retrying things with side effects without idempotency. Whole-turn retry re-runs the 11 tools that succeeded, so you double-send the email and double-charge the card. And with 12 tools at 2% each, about 1 in 5 turns hits a timeout, so that's happening constantly, not rarely. Moving retries to the tool layer doesn't fix it. A timeout doesn't mean it failed. The charge may have gone through and you just didn't hear back. Retry that and you charge twice anyway. Fix: idempotency key per tool call, generated once per turn and passed down, so the downstream dedups. For anything that can't take a key, at-most-once plus reconcile and check status before you retry. Then sure, retry the reads at the tool layer, they're free. Tell the teammate: right layer, wrong fix; retries are only safe on idempotent calls.

## Scenarios I didn't see in full (2–5, 7–11)

Assuming they're all like these (one situation, hard numbers, pick one): I'd do well on anything about reliability, retries, failover, or capacity, and worse on ML-specific serving stuff like KV cache sizing, speculative decoding, or quantization tradeoffs. On those I'd get the direction right and miss a step. I'd also probably skip some requirements framing on every one, because I always do.

**Where I am now:** still here, arms crossed. The questions are better than the category average. Real numbers, an actual decision, no "design Twitter." The whole verdict depends on the results screen. If it gives me a percentile against "engineers like you" or tells me I'm "Staff-ready!" I'm screenshotting it for the thread.

---

## ANSWERS

**Scenario 1:**

> Fixed batch of 32 means requests sit in the queue waiting for the batch to fill (or waiting behind a batch that's still decoding), so you get high latency AND idle GPUs. Static batching is the bug. Move to continuous/in-flight batching so new requests join at the next iteration instead of waiting for the whole batch to finish. Probably chunk the prefill too so long prompts don't stall everyone. Number: queue wait time per request, broken out from prefill time. If p99 queue wait drops and TTFT goes with it, it worked. Util going up is nice but it's not the success metric. If TTFT is still bad after that, you're compute-bound on prefill and it's a capacity problem, not a batching problem.

**Scenario 6:**

> Retraction isn't a thing. Once the tokens are streamed, the user has them: screenshot, copy-paste, whatever. "Async and retract" means the policy is violated on every bad response and we pretend it isn't. Also the math doesn't work the other way either: 310 + 180 is 490, over budget. So don't run it after, run it alongside. Kick off the classifier on the input in parallel with prefill and hold the first token until it returns. You only pay for the part of the classifier that's longer than prefill, not the full 180. If that still blows p99, then we go back to whoever owns the policy and talk about a cheaper classifier or a different budget. We don't quietly ship something that breaks the policy.

**Scenario 12:**

> The bug is retrying things with side effects without idempotency. Whole-turn retry re-runs the 11 tools that succeeded, so you double-send the email and double-charge the card. And with 12 tools at 2% each, about 1 in 5 turns hits a timeout, so that's happening constantly, not rarely. Moving retries to the tool layer doesn't fix it. A timeout doesn't mean it failed. The charge may have gone through and you just didn't hear back. Retry that and you charge twice anyway. Fix: idempotency key per tool call, generated once per turn and passed down, so the downstream dedups. For anything that can't take a key, at-most-once plus reconcile and check status before you retry. Then sure, retry the reads at the tool layer, they're free. Tell the teammate: right layer, wrong fix; retries are only safe on idempotent calls.

# PART 2

## Part A (continued)

### SCREEN 4: Scoring

"6-axis rubric." Five seconds of fake spinner. If an LLM is doing the scoring, just say so. I'll wait and see.
**Continue?** Yes, this is the whole reason I finished.

### SCREEN 5

**First thing I notice:** "Percentiles appear once 300 people have taken it (n = 112 so far)." Huh. That's the thing I was ready to screenshot, and they just... didn't make one up. That surprised me.

Next: it quoted me back. It didn't say "you mentioned consistent hashing ✓". It took my actual sentence and said why it falls short. And the blind spot is right, which is annoying. I said "it's compute-bound on prefill" and never did the arithmetic. 140 GB of weights over ~13 TB/s is about 10 ms a step. I know that. I didn't say it. The strength callout picked out the one line in my scenario 12 answer I'd actually defend in a review. That's not bingo.

47/100 stings a bit. I'll get over it.
**Continue?** Yes.

### SCREEN 6

**First thing I notice:** it contradicts itself. Screen 5 said Capacity was "below bar." This one says "no signal" and puts it in the bottom box. Pick one. "No signal" and "below bar" mean different things, and the difference is the whole point of a diagnostic.

Second: Requirements scoping "at bar." I skipped requirements on all three. I said so myself. So either it's being generous or it's grading something I didn't do. Communication "below bar": fair, I'm curt, I know. Tradeoff "below bar" after my scenario 6 answer? Arguable, but fine.

High-level design "—" with no explanation. Fine I guess, if the scenarios just don't test it, but tell me that.
**Continue?** Yes, but I trust it less than I did one screen ago.

### SCREEN 7: Share

**First thing I notice:** the pre-filled text says "Scenario 12 got me." Scenario 12 was my *strength*, the product just told me so. Canned copy that ignores my own result is the exact sloppiness I write about. Scorecard attach off by default is right. "Leaderboard" right after "no percentiles until n=300" feels like the growth team overruling the honest person.
**Continue?** I'm not clicking any share button. I'll look around.

### SCREEN 8: Signup

I click "See an at-bar answer to scenario 1." If that's what's locked, I'm out: no email. Then I'd notice the scenarios have public /q/ pages and just read the at-bar answer there. So the gate doesn't catch me, and good, it shouldn't.
**Continue?** Not signing up. Closing at the signup wall.

### SCREEN 9: Pricing

Didn't reach it organically. Saw it on the site later. Lifetime's "defend your RFC to a skeptical staff engineer" made me laugh. I am that skeptical staff engineer, and I do it for free. $199 human review is the only honest-looking line there.

## Part B

### First question screen (I did their "do this tonight" drill anyway, because I have to prove the point)

> 70B at fp16 is ~140 GB. Four H100s at ~3.35 TB/s each is ~13.4 TB/s aggregate. 140 / 13.4 ≈ 10.5 ms per decode step, and that barely moves going from batch 1 to batch 32 because decode is memory-bound. So decode compute is not where 1.2 s of TTFT is coming from. That's queueing plus prefill. It rules out "buy more GPUs" as the first move and confirms the batching fix. Fine. That's what I meant, I just didn't say the number.

### 1. TRUTH
I skip the arithmetic and assume people will trust my conclusion. That's right, I half knew it, and it's the first one of these that's ever felt accurate rather than flattering. Mildly insulting in the useful way.

### 2. POST
No standalone post. An HN comment in whatever thread this shows up in, word for word:

> Tried it. Better than the category: real numbers, no fake percentiles (they actually hold them until n=300), and the feedback quotes your answer back instead of checking for "consistent hashing." It correctly caught me waving at "compute-bound" without doing the 10ms decode math. Two problems: the scorecard says Capacity is "below bar" on one screen and "no signal" on the next, and it rated my requirements scoping "at bar" when I skipped requirements entirely. Also the canned share text says "Scenario 12 got me" when scenario 12 was my strength. Closer than anything else I've used, still not something I'd trust as a grader.

No pre-filled text. No scorecard.

### 3. WHO SEES IT
The HN regulars who reply to my teardowns. Up slightly: they'll see I can give a tool credit when it earns it, which makes the next teardown land harder.

### 4. CHALLENGE
An ex-teammate who's interviewing at labs right now. Message: "the scenarios are decent, ignore the scorecard, do #1 and #12 and tell me what you'd say." Not via their challenge button. Plain link.

### 5. RETURN
Never, unless I'm interviewing. Maybe once more to read the /q/ page for scenario 1 and see if their at-bar answer is actually at bar.

### 6. LOVE
Not disappointed. I'd use a whiteboard, a timer, and a friend who's done the loop. That's better for me, but worse for people who don't have that friend.

### 7. PAY
No. Not interviewing. If I were going for a lab loop, maybe $89 out of my own pocket for the scenarios, never the $39/mo. And only after they fix the scorecard contradictions, because a grader that disagrees with itself across two screens isn't worth paying for.

### 8. DEALBREAKER
Capacity listed as "below bar" on screen 5 and "no signal" on screen 6. Two screens, same axis, different verdicts.

### 9. TELL A FRIEND
"Good scenario bank with real numbers. The feedback actually reads your answer, but don't take the scorecard as gospel."

### 10. SEEING IT FROM SOMEONE ELSE
Slightly less, if they posted the scorecard as a brag. A 6-axis scorecard from a 12-minute quiz isn't a credential. If they posted it to say "it caught my blind spot," neutral to slightly more. Owning a 47 is more honest than most of LinkedIn.
