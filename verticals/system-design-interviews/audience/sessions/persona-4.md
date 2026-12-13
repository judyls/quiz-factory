# Persona 4 — staff infra engineer, sits on loops (Phase 1)

## SCREEN 1 — First paint / Scenario 1

**First notice:** No landing page, no "unlock your FAANG potential," no email wall. Just a question with actual numbers in it. Fine. "frontier-lab loops" in the header makes me cringe a little. Selling the brand of where I work back to people who want to work there. But the question isn't bad: two bad numbers at the same time is a decent tell for whether someone knows what batching does.

**Continue?** Yes. I'm not here to prep. I'm here to see if the grader can tell a real answer from someone who memorised "continuous batching." If it can't, that's a funny thread. If it can, that's mildly interesting. Either way I'll answer.

I'm not touching the mic. Typing.

**My answer (Scenario 1):**
> Fixed batch of 32 is the problem on both axes. Requests sit in queue waiting for a batch slot, which is your TTFT, and slots go idle or get padded while long generations finish, which is your 45%. Switch to continuous batching (iteration-level scheduling) and add chunked prefill so one long prompt doesn't stall every decode step. Before changing anything, split TTFT into queue wait vs prefill time so you know which one you're fixing. If it's prefill on huge prompts, batching alone won't fix it. Worked = p99 TTFT under 400ms at the same or better output tokens/s per replica. Utilisation by itself isn't the goal.

## SCREEN 2 — Scenario 6

**First notice:** Jumped from 1 to 6, so I'm assuming I did 2–5 in between (see below). This one's good because it's half technical, half "can you disagree with a senior person without being a jerk." That's what we actually screen for at staff level.

**Continue?** Yes, though by scenario 4 or 5 I was down to a few lines per answer. 12 min is optimistic. It's more like 15+ if you actually think.

**My answer (Scenario 6):**
> Async-and-retract doesn't work for streamed output. The user has already read it, and you can't un-show a token. And the policy says every request, so we'd be quietly not complying with it. The real problem is that it's sequential: 310 + 180 = 490 at p99, which blows 400. So run the input classifier in parallel with prefill and gate only the first emitted token on it. Then the cost is max(prefill, classifier), not the sum. p50 40 vs p99 180 is a huge tail, which smells like queueing on the classifier, not the model itself. Give it dedicated capacity or batch it properly before anyone talks about making it async. For output-side checks, stream with a small hold-back buffer. What I'd say to them: "I agree latency is the problem, but async means we ship the violation and apologise. Let's overlap it instead, and here's the math."

## SCREEN 3 — Scenario 12

**First notice:** Best of the three. The trap is in the question: "retries at the tool layer" sounds like the fix, and it's the same bug moved down a level. If the grader rewards "add retries with exponential backoff," I'm screenshotting it.

**Continue?** Yes, finished. Mostly to see the results screen.

**My answer (Scenario 12):**
> The bug is retrying non-idempotent side effects, at any layer. A timeout doesn't mean the call didn't happen: the email may have gone out and the card may have been charged. Rough math: 12 tools at 2% each is 1 - 0.98^12, about 21% of turns hitting at least one timeout, and today every one of those re-runs all 12 tools. So you're double-charging people at a real rate. Moving retries to the tool layer is fine for read-only tools. For email and charge it's the same bug. Fix: idempotency keys per tool call (turn id + call id), passed through to the payment provider and email service, and store each tool result so a turn retry replays completed calls instead of re-executing them. Also, with an 8s p99, hedge the read-only ones. To the teammate: "Right instinct for reads, but for charge and email it's just a smaller blast radius for the same bug. We need idempotency first."

## Scenarios I didn't see in full (2–5, 7–11)

Probably fine on anything inference/serving or capacity sizing. That's my day job. Answers got shorter as I went, maybe 3–4 lines by the middle. If any of them were generic distributed-systems ("design a URL shortener but with GPUs"), I'd have half-skipped that one with a one-liner out of irritation. I might have been sloppy on one that needed real arithmetic, because I wasn't going to do KV-cache math in a text box with care.

---

## ANSWERS

**Scenario 1:**
> Fixed batch of 32 is the problem on both axes. Requests sit in queue waiting for a batch slot, which is your TTFT, and slots go idle or get padded while long generations finish, which is your 45%. Switch to continuous batching (iteration-level scheduling) and add chunked prefill so one long prompt doesn't stall every decode step. Before changing anything, split TTFT into queue wait vs prefill time so you know which one you're fixing. If it's prefill on huge prompts, batching alone won't fix it. Worked = p99 TTFT under 400ms at the same or better output tokens/s per replica. Utilisation by itself isn't the goal.

**Scenario 6:**
> Async-and-retract doesn't work for streamed output. The user has already read it, and you can't un-show a token. And the policy says every request, so we'd be quietly not complying with it. The real problem is that it's sequential: 310 + 180 = 490 at p99, which blows 400. So run the input classifier in parallel with prefill and gate only the first emitted token on it. Then the cost is max(prefill, classifier), not the sum. p50 40 vs p99 180 is a huge tail, which smells like queueing on the classifier, not the model itself. Give it dedicated capacity or batch it properly before anyone talks about making it async. For output-side checks, stream with a small hold-back buffer. What I'd say to them: "I agree latency is the problem, but async means we ship the violation and apologise. Let's overlap it instead, and here's the math."

**Scenario 12:**
> The bug is retrying non-idempotent side effects, at any layer. A timeout doesn't mean the call didn't happen: the email may have gone out and the card may have been charged. Rough math: 12 tools at 2% each is 1 - 0.98^12, about 21% of turns hitting at least one timeout, and today every one of those re-runs all 12 tools. So you're double-charging people at a real rate. Moving retries to the tool layer is fine for read-only tools. For email and charge it's the same bug. Fix: idempotency keys per tool call (turn id + call id), passed through to the payment provider and email service, and store each tool result so a turn retry replays completed calls instead of re-executing them. Also, with an 8s p99, hedge the read-only ones. To the teammate: "Right instinct for reads, but for charge and email it's just a smaller blast radius for the same bug. We need idempotency first."

# PART 2

## Part A (continued)

### SCREEN 4 — Scoring

**First notice:** Five seconds of "scoring against a 6-axis rubric." That's an LLM call behind a spinner. Fine, at least it doesn't say "our AI is analysing your potential."

**Continue?** Yes. This is what I came for.

### SCREEN 5 — Results

**First notice:** Oh, come on. Below bar on capacity estimation. I'm the one who tweets "nobody sizes anything," and it caught me reading the prompt's numbers back and calling that an answer. 140GB ÷ 13.4 TB/s is about 10ms a decode step, and I didn't write it down. That's fair. It's annoying, but it's fair.

What actually earns trust: it quotes my own sentence back at me, and the critique is specific and correct. That's not buzzword scoring. It also doesn't flatter me on the strength, it just says what I did. "n = 112, percentiles at 300" is honest. A grift site would show "top 8%" on day one. "DO THIS TONIGHT" reads like a coaching app, but whatever.

Nit: the 10ms floor ignores KV-cache reads and assumes you hit full HBM bandwidth across all four cards. That's fine for an in-the-room estimate.

**Continue?** Yes. I'm clicking "See an at-bar answer to scenario 1" to check whether their answer is better than mine or just longer.

### SCREEN 6 — Scorecard

**First notice:** Capacity & cost says "no signal" with one box filled. The previous screen called the same axis "below bar." Which is it? If the grader can't agree with itself across two screens, I trust the 67 less. Tradeoff articulation "below bar" with no quote backing it up also irritates me. Scenario 6 was a tradeoff answer, and I did the math. High-level design "—" is fine, since nothing asked for it.

The header "FRONTIER-LAB LOOP · DIAGNOSTIC EVALUATION" is trying to look official. It isn't, and anyone at a lab will know that.

**Continue?** Yes, but the shine came off a bit.

### SCREEN 7 — Share

**First notice:** The pre-filled text says "Scenario 12 got me." Scenario 12 was my *strength*, per your own screen. Canned copy that contradicts my result is the kind of thing that makes a share feel fake. I'd rewrite it. The scorecard toggle being off by default is correct. I'm not attaching it.

The per-scenario leaderboard is the one thing here I'm actually curious about. I want to see whether scenario 12 trips most people. I'd click that.

**Continue?** Yes, briefly. I'll look at the leaderboard and maybe post (see below).

### SCREEN 8 — Signup

**First notice:** If the at-bar answer or the leaderboard sits behind this, I'm out. I'm not giving an email to read one worked answer, especially when you say the `/q/` pages are public anyway. A mock interview is useless to me.

**Continue?** No. I'd close the tab here if anything I clicked was locked. Assuming the at-bar answer is public, I read it and close the tab without signing up.

### SCREEN 9 — Pricing

Never reached it. If I had: "Design Review Mode — defend your RFC to a skeptical staff engineer" is literally my job description, so I'd laugh. "$199 human review by a real staff engineer": which staff engineer, from where? No names means I assume it's a contractor.

## Part B

### First question screen: re-answer of scenario 1 with a derived number (the "Do this tonight" prompt)

> 70B at fp16 is 140GB of weights. 4 H100s at about 3.35 TB/s each is 13.4 TB/s, so every decode step has to stream all the weights: roughly 10ms per step as a floor, a bit more with KV reads. Decode is memory-bound, so that step time barely moves as the batch grows, until you hit the compute crossover. On H100 that's around 300 tokens per step (about 990 TFLOPS ÷ 3.35 TB/s), ignoring KV. Batch 32 is nowhere near that, which is your 45%. And with a fixed batch, a new request can wait for a whole batch of generations to drain: 500 output tokens × 10ms is 5s worst case, so a 1.2s p99 is unsurprising. With continuous batching, a new request joins at the next iteration, about 10–15ms of wait. Prefill: 2 × 70B = 140 GFLOP per token. At about 50% MFU on about 4 PFLOPS that's about 14k tokens/s, so a 2k-token prompt is about 140ms. That leaves about 250ms of the 400ms for queueing, call it 20 decode steps. Chunk prefill at around 512 tokens (about 35ms added per step) so decodes don't stall. Worked = decode step stays around 10–12ms as the running batch grows past 128, and p99 TTFT is under 400ms.

### 1. TRUTH
It told me I skip the sizing step when the prompt hands me numbers, which is exactly what I ding candidates for. It's right, I sort of knew it, and it was mildly insulting in a way I respect.

### 2. POST
On X, my own text, no scorecard attached, link in a reply only if the at-bar answer page holds up:

> Took one of these system design diagnostics to dunk on it. It flagged me below bar on capacity estimation for not deriving decode step time (140GB / 13.4 TB/s, ~10ms). I have literally tweeted "nobody sizes anything." Fair cop.

I wouldn't use the pre-filled text. "Scenario 12 got me" is false for me.

### 3. WHO SEES IT
Other staff engineers on X: slightly up. Self-deprecation plus a real number reads as credible. My team will rib me about it at standup, which is fine.

### 4. CHALLENGE
The teammate I co-interview with. "It got me on sizing. Bet it gets you on tradeoffs. Scenario 12 is a decent interview question, we should steal it."

### 5. RETURN
Maybe once, when percentiles turn on at 300, to see where 67 lands. Otherwise never. I'm not prepping for anything.

### 6. LOVE
Not disappointed. I'd use nothing. For me it was a 15-minute curiosity. For candidates, it's better than drawing boxes on Hello Interview.

### 7. PAY
No. I'm not interviewing, and I wouldn't expense interview prep. I might point a candidate at the free diagnostic, never at the paid tiers.

### 8. DEALBREAKER
The same axis is "below bar" on one screen and "no signal" on the next. If the grader contradicts itself, the composite score means nothing. The pre-filled "Scenario 12 got me" copy contradicting my actual result is a close second.

### 9. TELL A FRIEND
"First system design prep thing I've seen that dings you for not sizing. It quotes your answer back and is mostly fair, but don't trust the composite."

### 10. SEEING IT FROM SOMEONE ELSE
A candidate posting the scorecard: no change, maybe slightly less. A self-graded LLM quiz isn't signal, and posting it reads as prep theatre. A peer posting it with a funny caption about their blind spot: no change, mildly more, because admitting a gap with a number attached is the good kind of posting.
