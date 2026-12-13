# Persona 3 — Category cynic (senior SRE)

## Part A — Walk-through

### SCREEN 1 — First paint

No landing page, no "Ace your FAANG interview 🚀", no email gate. A question straight away. Fine, that's one point in its favour. "Frontier-lab loops" gets an eyeroll. That's positioning copy, not a fact about the questions.

The question itself is better than I expected. It has real numbers and a real contradiction: high latency *and* low utilisation means the batching policy is wrong, not the hardware. Someone who has run inference wrote this. Or someone who read a vLLM blog post. I'll find out which.

**Continue.** Mostly so I have material for a teardown.

**My answer (typed, the way I'd say it):**

> Fixed batch of 32 is the problem. Both numbers being bad at once tells you that. Requests sit in the queue waiting for a batch to form or for the current batch to finish decoding, which kills TTFT. Meanwhile, as sequences in the batch finish at different lengths, the slots go idle until the whole batch drains, so the GPUs sit at 45%. I'd move to continuous batching, iteration-level scheduling, so new requests join at the next decode step. And chunked prefill, so a long prompt doesn't stall everyone else's decode. Cap on tokens in flight bounded by KV cache memory, not a request count. Number that tells me it worked: p99 TTFT under 400ms at the *same offered load*. Queue wait time is the component I'd actually watch, plus tokens/sec per GPU going up, not down. If TTFT drops but throughput drops too, I just bought latency with money. Oh, and check you're not KV-cache bound at 70B across 4 cards before anything, because then batch size isn't really your lever.

(Rambly at the end. The KV point should have come first. That's on brand for me.)

### SCREEN 2 — Scenario 6 of 12

Also good. Async safety with retract-after-the-fact is a real argument I've watched people have. The numbers settle it: 310 + 180 at p99 blows the budget, so the tech lead has a point on latency and is wrong about everything else. You can't un-stream tokens a user already read.

Answered in about four lines: you can't retract what's been displayed, so run the classifier on the prompt in parallel with prefill, not after the output. Stream with a small hold-back buffer gated by the classifier. Find the 180ms p99 tail and fix it, since that's the actual problem. I didn't say what I'd *tell* the lead in a sentence they'd accept, which I guess is the point of the question.

**Continue.**

### SCREEN 3 — Scenario 12 of 12

Best one so far. The bug is that retries aren't idempotent. Retrying the whole turn re-charges the card, and moving retries to the tool layer re-charges it closer to the card. You need idempotency keys per side-effecting call and a split between safe-to-retry and must-not-retry tools. Also, with 12 tools at 2% timeout each, about 22% of turns hit at least one timeout, so turn-level retry is also why the p99 is awful.

Honestly, for scenarios 7 to 11 I did what I always do with these tools. I gave one answer as pure keyword salad: "consistent hashing, circuit breaker, backpressure, idempotency, CAP," no reasoning. I want to see if it gets rewarded.

**Continue.** Now the part that matters: how it grades.

### SCREEN 4 — Scoring

"6-axis rubric," five seconds. Spinner theatre. Fine. Let's see.

### SCREEN 5 — Reveal (5-HIGH)

The first line loses me: "84th percentile among engineers targeting frontier-lab loops." Among *whom*? How many? You launched this week. That number is made up, or it's computed against your own synthetic answers, which is worse. "38th percentile" and "93rd percentile" on the axes are the same problem, three times over.

Then the body text is annoyingly decent. "Picked the right design 10 times out of 12 and said why only 4 times" is a count, not a vibe. "Name the condition that would flip it" is real Staff-bar feedback, and it lines up with what I already know: I go deep and I don't land the plane. "Capacity & cost: derived the deciding number before choosing in 9 of 12" also matches. My batching answer did that.

But I can't tell what it did with my keyword-salad answer. If that counted as one of the "right design 10 of 12," the whole thing is bingo with better copywriting. It doesn't show per-answer evidence unless I sign up, and that's exactly where I'd need it.

"Locked: full 6-axis breakdown." So you graded me on six axes and showed me two. Typical.

**I stop here on the main flow.** I won't sign up. I will click the at-bar answer link, because that's free and it's where they'd show whether they know the material.

(At-bar answer page for scenario 1: it's competent. It mentions continuous batching, chunked prefill and KV cache headroom, and it gives a flip condition. No fluff. That page is the most credible thing in the product.)

### SCREEN 6 — Share artifact

An "interview evaluation form" with filled boxes. It looks like a real hiring packet, which is the point and also the problem. I'd never post something designed to look like I was graded by a hiring committee when I was graded by a prompt. The "84th percentile" in the footer is the made-up number again, now made portable.

**Not sharing.** Skipped.

### SCREEN 7 — Share

The pre-filled "Fixing that before my onsite" is a lie for me. I have no onsite. Even for someone who does, it reads like a growth team wrote it, because one did. The challenge link and the leaderboard: "anonymous per-scenario percentiles" from a few hundred people who clicked an HN link isn't a population.

**Closed the tab.**

---

## Part B

1. **TRUTH:** It said I pick the right design but don't commit to a tradeoff and name what would flip it. That's right, I already knew it, and it was the least flattering accurate thing an AI tool has told me, which counts for something. The percentiles wrapped around it were noise.

2. **POST:** Not the pre-filled text, and not on X or LinkedIn. One HN comment in the thread where I found it:
   > Tried it. The scenarios are genuinely good: real numbers, real tradeoffs, and #12 (agent retries with side effects) is a question I'd steal for actual interviews. The free at-bar answers are worth reading on their own. The grading I don't trust yet: it gave me "84th percentile" on launch week, which can only be made up, and I couldn't see whether my deliberately keyword-stuffed answer got credit. Show per-answer evidence and drop the percentiles and I'd take it seriously.

   That's as close to approval as I post.

3. **WHO SEES IT:** The other skeptics in the thread who've read my takedowns. It moves their opinion of the *tool* up a bit, because I didn't trash it. My standing with them stays flat, as long as I name the percentile problem.

4. **CHALLENGE:** NONE via the challenge link. I might DM a former teammate who's interviewing at an inference shop: "Ignore the score, do scenarios 1, 6 and 12 out loud and read the at-bar answers." That's the `/q/` pages, not the head-to-head.

5. **RETURN:** NEVER for the quiz. I'd come back only if someone posts that the grading now shows per-answer evidence and survives a keyword-stuffing test, and then only to write about it.

6. **LOVE:** Not disappointed. I'd lose the scenario pages, which were the good part. Instead I'd do what I tell everyone: pick a problem, answer out loud, record it, listen back. For me that isn't worse. For someone who can't judge their own answer, it probably is.

7. **PAY:** No. I'm not interviewing, and I wouldn't pay $89 to be graded by something that invents percentiles. If I were interviewing: $199 human review, maybe, because a real staff engineer is the only grader I'd believe. The "Design Review Mode" behind $249 is the one feature that sounds novel, and they hid it in the tier nobody buys.

8. **DEALBREAKER:** "84th percentile among engineers targeting frontier-lab loops" on a product with no real population. It's a number nobody can have, so it made me distrust the actually good feedback underneath it.

9. **TELL A FRIEND:** "The scenarios and worked answers are legit good practice material; ignore the score."
