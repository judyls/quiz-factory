# Persona 1: L5 backend/infra, frontier-lab onsite in 12 days

## SCREEN 1: First paint, Scenario 1 of 12

**What I notice first:** No signup wall, no "unlock your potential" hero. Just a question. Good. "Frontier-lab loops" in the header is the exact thing I clicked from Blind for. And it's an inference question with real numbers, which is the part I'm worried about. 12 min is cheap enough. 70B on 4 H100s, TTFT. OK, this is the vocabulary I need.

Mic button: not touching it. I'm reading this at my desk at work. Typing.

**Continue?** Yes. This is the first thing this week that isn't a Hello Interview "design Twitter" rerun.

**My answer (typed, ~60s):**

> Fixed batch of 32 is the problem. You're waiting to fill the batch so early requests sit in queue, that's your TTFT, and then when traffic is uneven batches go out partially full or long sequences hold the batch hostage so util is low. I'd move to continuous batching (iteration-level scheduling, vLLM style) so new requests join as others finish instead of waiting for the whole batch. That should fix both at once. Number that tells me it worked: p99 TTFT under 400ms, and GPU util going up, I'd want to see util climb without TTFT regressing. Probably also watch throughput tokens/sec. Depends on the traffic shape though, if it's bursty you might also need autoscaling more replicas.

(Gut check after typing: I didn't say anything about memory or KV cache. I know that's a thing. I don't know how to size it for 70B on 4 cards off the top of my head. Moving on.)

---

## SCREEN 2: Scenario 6 of 12 (6 left)

**What I notice first:** Skipped to 6? Fine, presumably I did 2–5. This one's a pushback question, "say what you would say to them." That's a behavioural-ish design question. I actually like it, this is the Anthropic flavour people on Blind keep mentioning, safety stuff baked into design.

**Continue?** Yes.

**My answer:**

> Async-and-retract doesn't work for a streaming product. Once tokens are on the user's screen you can't unsend them, screenshots exist, so "retract" is basically logging that we failed. And policy says it runs on every request, async is arguably not complying with the policy, that's not our call to reinterpret. Budget-wise, we're at 310 p99, classifier p99 is 180, that blows 400. But I wouldn't do it serially anyway. Options: run the classifier on the input in parallel with prefill, since prefill takes time anyway, and only gate the first token on it. Or make the classifier cheaper/smaller, or put it on its own GPUs so it's not contending. Tradeoff is cost vs latency, depends what the safety team will accept. I'd say to the TL: I get the latency concern but let's find the 90ms somewhere else rather than violate the policy.

---

## SCREEN 3: Scenario 12 of 12 (1 left)

**What I notice first:** Finally something that's just distributed systems wearing an agent hat. Side effects plus retry-the-whole-thing, I've been paged for exactly this. Feeling good on this one.

**Continue?** Yes, I want to see results.

**My answer:**

> The bug is retrying non-idempotent operations, the retry level doesn't matter. Retrying the whole turn re-runs all 12 tools, so if one tool timed out you re-send the email and re-charge the card that already succeeded. Moving retries down to the tool layer makes it smaller but doesn't fix it: a timeout doesn't mean it failed, the charge could've gone through and the response got lost, so a tool-level retry still double charges. Fix is idempotency keys on the side-effecting tools (key per turn+tool call, the payment provider dedupes, Stripe supports this), and record completed tool results so a retry only redoes what actually didn't finish. Read-only tools can just retry. Also with 12 tools at 2% each, a lot of turns hit at least one timeout, so whole-turn retry is also burning a ton of latency, p99 is already 8s. I'd tell the teammate: good instinct, but add idempotency first or we're just double-charging people faster.

---

## Scenarios I didn't see (2–5, 7–11)

If they're like these three: anything with failure modes, retries, queues, backpressure, data consistency, I'll do fine. Anything where the answer turns on GPU memory math, KV cache size, prefill vs decode, tensor parallel, quantization tradeoffs, I'll name the right word and not be able to put a number on it. Pushback/"what do you tell them" ones I'll be OK but I'll probably hedge with "it depends." Honest guess: solid on maybe 5–6 of 12, hand-wavy on the inference-heavy ones.

General reaction so far: this is the most relevant 12 minutes I've spent this week. But it only matters if the results tell me something I don't already know. If I get "you scored 7/12, great job!", I close it. If it tells me exactly which inference concepts I'm missing and what to drill in 11 days, that's worth money.

---

## ANSWERS

**Scenario 1:**

> Fixed batch of 32 is the problem. You're waiting to fill the batch so early requests sit in queue, that's your TTFT, and then when traffic is uneven batches go out partially full or long sequences hold the batch hostage so util is low. I'd move to continuous batching (iteration-level scheduling, vLLM style) so new requests join as others finish instead of waiting for the whole batch. That should fix both at once. Number that tells me it worked: p99 TTFT under 400ms, and GPU util going up, I'd want to see util climb without TTFT regressing. Probably also watch throughput tokens/sec. Depends on the traffic shape though, if it's bursty you might also need autoscaling more replicas.

**Scenario 6:**

> Async-and-retract doesn't work for a streaming product. Once tokens are on the user's screen you can't unsend them, screenshots exist, so "retract" is basically logging that we failed. And policy says it runs on every request, async is arguably not complying with the policy, that's not our call to reinterpret. Budget-wise, we're at 310 p99, classifier p99 is 180, that blows 400. But I wouldn't do it serially anyway. Options: run the classifier on the input in parallel with prefill, since prefill takes time anyway, and only gate the first token on it. Or make the classifier cheaper/smaller, or put it on its own GPUs so it's not contending. Tradeoff is cost vs latency, depends what the safety team will accept. I'd say to the TL: I get the latency concern but let's find the 90ms somewhere else rather than violate the policy.

**Scenario 12:**

> The bug is retrying non-idempotent operations, the retry level doesn't matter. Retrying the whole turn re-runs all 12 tools, so if one tool timed out you re-send the email and re-charge the card that already succeeded. Moving retries down to the tool layer makes it smaller but doesn't fix it: a timeout doesn't mean it failed, the charge could've gone through and the response got lost, so a tool-level retry still double charges. Fix is idempotency keys on the side-effecting tools (key per turn+tool call, the payment provider dedupes, Stripe supports this), and record completed tool results so a retry only redoes what actually didn't finish. Read-only tools can just retry. Also with 12 tools at 2% each, a lot of turns hit at least one timeout, so whole-turn retry is also burning a ton of latency, p99 is already 8s. I'd tell the teammate: good instinct, but add idempotency first or we're just double-charging people faster.

# PART 2

## Part A

### SCREEN 4: Scoring

**What I notice first:** 5 seconds, a "6-axis rubric." Fine. I'm braced for "Great job! 7/12."

**Continue?** Yes, obviously. This is the part I stayed for.

### SCREEN 5: Composite, blind spot, strength

**What I notice first:** 53. Ouch. But then it quotes my actual sentence back at me and says the only numbers I used were the prompt's. That's true. That stings because it's true. And "you did the arithmetic in scenario 6 and skipped it here" is a sharp catch. It read my answers, it isn't pattern-matching keywords.

Strength quote on 12 is also right. That's the stuff I'm actually good at. So it's not just flattering me or roasting me, it's both, and both are accurate.

"A decode step on four H100s is about 10ms." I did not know that number. That is the exact thing I was missing and didn't know I was missing. The "DO THIS TONIGHT" drill is one line and I can do it in the car.

n = 112 and no percentile yet. Honest. I'd rather that than a fake "top 30%."

**Continue?** Yes. Clicking "See an at-bar answer to scenario 1" for sure.

### SCREEN 6: Scorecard

**What I notice first:** Wait. Capacity & cost estimation says "no signal" here, but the previous screen said "below bar." Which is it? And High-level design is just a dash, after 12 answers? That's a bit sloppy. Tradeoff articulation below bar, that's my "it depends" habit, fair.

Visually this is a thing someone would screenshot. Not me though.

**Continue?** Yes, but I trust the number a notch less now. The text on screen 5 was good; this grid looks auto-generated and contradicts it.

### SCREEN 7: Share

**What I notice first:** Biggest button is "send the challenge." Pre-filled post says "Scenario 12 got me." Scenario 12 was my *strength*. 12 didn't get me, 1 did. So the pre-filled text is generic and wrong for me.

Post to LinkedIn: absolutely not, my manager is on there. X: no. Scorecard toggle off by default, good, it stays off.

Leaderboard per scenario: I'd click that, I want to see what others said on scenario 1.

**Continue?** Yes, I click the leaderboard / at-bar answer.

### SCREEN 8: Signup

**What I notice first:** Free, email or Google, no card. Free mock interview. 12 days out, a free mock is worth an email address. I'd use my personal Gmail, not work.

**Continue?** Yes, sign up.

### SCREEN 9: Pricing (after the free mock)

**What I notice first:** $89 one-time for 30 days. That's exactly my window. Monthly $39 is a trap for me, I don't want something recurring. Lifetime $249 with "present a migration to a VP" is for someone else, I'm not thinking past the onsite. $199 human review is interesting but I'd want to know who the staff engineer is.

**Continue?** Depends entirely on how good the free mock was. If it caught the same stuff screen 5 caught, I buy the Sprint.

---

## Part B

### First question screen: the "DO THIS TONIGHT" drill (out loud, 60s)

> OK. 140 gigs of weights, 13.4 terabytes a second across the four cards. 140 over 13,400 is... about 0.01, so ~10 milliseconds per decode step. Which matches what it said. Because decode is memory-bound, you read all the weights once per step no matter the batch, so batching more requests is basically free per step until you run out of KV cache memory. So inside 400ms... prefill for the prompt eats some of that, I don't know how much, say 100-150ms for a normal prompt? So a batch window of maybe 50ms, couple hundred at most, and you're fine on TTFT. Fixed batch of 32 waiting to fill is probably waiting way longer than that at low traffic. So: cap the wait time, not the batch size. ...And I still can't tell you how much KV cache fits, so I don't know the max batch.

(Better than my original answer. Still guessed the prefill number.)

### 1. TRUTH
I reach for the right component and never put a number on it, and yes, that's right; I sort of knew it about GPUs but not that it would show up this plainly in a 60-second answer. Accurate, mildly insulting in a useful way.

### 2. POST
NONE. I'm employed, my manager follows me on LinkedIn, and I'm not announcing I'm interviewing. Also the pre-filled text says scenario 12 got me, which is the opposite of true. If I get the offer, I'd post the offer, not this.

### 3. WHO SEES IT
Nobody, because I'm not posting. If it leaked: my current manager, and their opinion of me goes down (flight risk), not up.

### 4. CHALLENGE
A former coworker, now at another company, who told me last month he's also in a frontier-lab loop. Private DM: "this is the first prep thing that actually hit inference numbers. 12 min. I got 53, it nailed me on GPU sizing. try it and tell me what you got on scenario 1."

### 5. RETURN
Tonight, after the drill, to read the at-bar answer for scenario 1 and do the free mock. Then daily until the onsite if I pay.

### 6. LOVE
Somewhat disappointed, leaning very, for the next 12 days only. Instead: Hello Interview videos plus a ChatGPT/Claude chat asking it to quiz me on inference. That's worse because neither would have quoted my own sentence back and told me the 10ms number I was missing.

### 7. PAY
Probably yes, $89 Sprint, my own money, it's nothing next to a level jump. What has to happen first: the free mock has to be as specific as screen 5 was, and catch something new, not just repeat "you didn't estimate." If the mock is generic, no. Not lifetime; I don't care past the onsite.

### 8. DEALBREAKER
The scorecard says Capacity & cost estimation "no signal" right after the results screen said "below bar." Same axis, two verdicts, one screen apart. Makes me wonder how much of the 53 is real.

### 9. TELL A FRIEND
"12 short inference-infra scenarios with real numbers; it quotes your own answer back and tells you exactly which number you didn't know."

### 10. SEEING IT FROM SOMEONE ELSE
Slightly less, honestly. Posting a 53 publicly reads as either try-hard or not knowing your audience, and if a candidate I was evaluating posted it, I'd notice "below bar on capacity" before anything else. If they posted it privately to me, more, because it means they're being honest about the gap.
