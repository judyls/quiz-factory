# Persona 2 — L5 ML-platform engineer, Hello Interview lifetime

## Part A — Walk-through

### SCREEN 1 — First paint

First thing: no landing page, no "unlock your potential" hero. Just a question. Good. And the question is actually my job — 70B on 4xH100, TTFT vs utilisation. This isn't "design Twitter," which is what Hello Interview already drilled into me. Continue.

My answer (typed, because I'm in a Discord tab at 11pm and not talking into a mic):

> ok so the fixed batch of 32 is the problem on both ends — requests are sitting in queue waiting for the batch to fill or waiting behind a long prefill, that's your TTFT, and then once decode starts sequences finish at different lengths so you've got dead slots in the batch, that's your 45%. So first change is continuous batching, iteration-level scheduling, vLLM or TGI style, so new requests join at the next decode step instead of waiting for the whole batch to drain. Probably also want chunked prefill so a big prompt doesn't block everyone's decode step, and paged KV cache so you're not reserving max-seq-len memory per slot, which is also probably why you're capped at 32 in the first place — 70B in fp16 is 140GB of weights across 4x80GB, so you've got maybe 150-160GB left for KV, which is a lot more than 32 sequences need unless contexts are huge. Also worth checking whether TP=4 is right or whether you'd do two TP=2 replicas with fp8... actually no, that's a second step. The number: p99 TTFT under 400ms at the same or higher request rate, and I'd watch queue wait time specifically as the leading indicator. GPU util is a bad metric honestly, I'd look at tokens/sec per GPU instead.

(That was more than 60 seconds. I know.)

### SCREEN 2 — Scenario 6 of 12

This one's a people question dressed as a latency question. 310 + 180 = 490, over budget, so the tech lead has a point on the numbers. My argument is that "retract after the fact" doesn't exist once tokens have streamed to a user's screen. I'd propose running it on the prompt in parallel with prefill so it overlaps, and gating only the first token. I'd probably take three minutes to say that. Continue. These are good questions, honestly better than the canned ones I paid for.

### SCREEN 3 — Scenario 12 of 12

The bug is that side-effecting tools aren't idempotent. Retrying anywhere, turn or tool, double-charges the card. You need idempotency keys and to separate safe-to-retry from not. Tool-layer retries just move the double charge somewhere else. Good scenario. Continue to scoring. I'm a little invested now.

### SCREEN 4 — Scoring

Five seconds to score 12 free-text answers against a 6-axis rubric. Fine, it's an LLM. My question is whether it's grading what I said or how much I said. Continue.

### SCREEN 5 — Reveal (5-HIGH)

84th percentile. Percentile among whom, though? You've existed for how long? I discount that number by half immediately.

Blind spot: tradeoff articulation, "you list pros and cons and stop." Hm. Half right. Look at my answer to scenario 1: I said "actually no, that's a second step" and never said what would flip it. But my real problem is that I ramble, and it didn't say Communication. Either it's in the locked breakdown or it graded the text and not the delivery. I typed, so of course it couldn't hear me ramble.

Strength: capacity estimation, 93rd. Yeah, I did the KV math unprompted. That's accurate, and I already knew it.

"DO THIS TONIGHT: re-answer with 'that flips if ___'". That's actually a usable instruction, and it's more specific than anything Hello Interview has told me.

Locked: 1 free AI mock. That's the thing I actually care about. A mock at 11pm. I'd click it. Continue.

### SCREEN 6 — Share artifact

Looks like an eval form. Kind of clever, it mimics the hiring packet. Still, it's a score card with my name near the word "blind spot." Not posting that anywhere my future manager might scroll. Continue, but only to get the mock.

### SCREEN 7 — Share

Not clicking Post to X or LinkedIn. The pre-filled text is fine, it reads like a person, but "Fixing that before my onsite" tells my current employer I'm interviewing. Hard no.

The challenge link is different. Two people in the Discord are interviewing at the same labs. A head-to-head on the same 12 is something we'd actually do, half competitive and half "is this tool any good." The leaderboard per scenario I'd peek at once.

### SCREEN 8 — Signup

Google, no card. Fine. I'll sign up for the mock. I'd use a personal Gmail, not work.

### SCREEN 9 — Pricing

Loop Sprint, $89 for 30 days of unlimited mocks. That's the exact gap I have, the 11pm mock. Compare to $120 for one human mock that books out a week. If the free mock is decent, $89 is an easy yes for a 6-week window. Maybe I'd do monthly twice instead, $78, and cancel.

Lifetime at $249 with Design Review Mode: no. I just bought a lifetime of something. I'm not doing that again for a product that's three months old.

$199 human review: no. I can get a full human mock for $120.

Scenario pages with at-bar answers: I'd read the one for scenario 1 to see whether their "at-bar" answer is better than mine. If it's generic, I lose trust fast.

---

## Part B

1. **TRUTH:** It says I don't close out my tradeoffs. That's partly right and slightly new: I knew I ramble, but not that the ramble is specifically me never committing. It felt accurate-ish and a bit flattering. 84th percentile is a vanity number until I know the denominator.

2. **POST:** NONE publicly. My employer can see LinkedIn, and I don't post scores. If someone asks on Blind "any good sys design tools besides HI?", I'd reply: "There's a 12-q diagnostic aimed at AI-lab loops that's actually ML-infra questions (batching, KV cache, agent retries), not 'design bitly'. Free, takes 12 min. Haven't decided on the paid mocks yet." That's a reply, not a post.

3. **WHO SEES IT:** Nobody, because I'm not posting. If I did, my current skip-level would see it, and it would go down: "oh, he's leaving."

4. **CHALLENGE:** The guy in the ML-infra Discord who's in the same Anthropic/OpenAI-type pipeline as me. Message: "did this, the questions are legit our actual job. same 12, run it and let's compare. bet you get dinged on the agent idempotency one."

5. **RETURN:** Tonight or tomorrow night, for the free mock. After that only if the mock is good. The trigger is wanting to practice at 11pm and having no human available.

6. **LOVE:** Right now somewhat disappointed, since the questions are the best I've seen for this niche. Instead I'd go back to Hello Interview content plus begging a friend for a mock. That's worse for practice, fine for concepts.

7. **PAY:** Probably yes to $89 (or $39 x2), with my own money, because no employer pays for job hunting. First, the free AI mock has to push back on me the way a real interviewer does: interrupt me when I ramble, ask "what flips that?", not just nod. If it's a chatbot that says "great point!", no. Lifetime: no.

8. **DEALBREAKER:** "84th percentile among engineers targeting frontier-lab loops" with no sample size. It's a number you can't have yet, and it makes me suspect the rest is made up too. Also, it scored my typed answers and still graded Communication. Communication from text?

9. **TELL A FRIEND:** "12-minute system design diagnostic with actual ML-infra questions, not the usual FAANG set. The free score is meh, but the questions and maybe the AI mocks are the point."
