# Persona 5 — L4 backend, first frontier-lab onsite in 3 weeks

## SCREEN 1 — Scenario 1 of 12

**First notice:** Ok no signup, no email wall, good. Then "70-billion-parameter model on four H100s" and my stomach drops a bit. This is literally the thing I'm scared of. Header says 12 scenarios, 12 min. I can do 12 min.

Mic button: no. I'm at my desk, my partner is in the next room, I'm not talking out loud to a website. Typing.

My instinct is to ask a clarifying question first (what's the traffic pattern? are requests similar length?) but there's nobody to ask, it's just a box. That's kind of uncomfortable. I'd probably type the question into the answer anyway.

**Continue or close?** Continue. Not because I'm confident, but because it's free and it's exactly what the Blind thread said they ask. If I can't do it here I definitely can't do it in the room. But if the next 3 are all like this and I'm blanking on every one, I'm gone.

**My answer (typed, ~60s):**
> First I'd want to clarify what the traffic looks like, is it bursty or steady, and are the prompts similar sizes. Assuming its steady-ish: the batch size of 32 seems like the problem since its fixed. If requests wait for the batch to fill up thats adding latency. I'd try making the batch size smaller or adding a timeout so it doesn't wait for 32. Also maybe add more replicas behind the load balancer to spread the load. I'm not sure why utilization would be low though if latency is high, maybe the bottleneck is somewhere else like the request queue or network. Number: p99 TTFT going under 400ms.

(Honestly I'm guessing on the GPU part. I know "smaller batch = less waiting" from queue work but I can feel that smaller batch makes utilisation worse, not better, and I don't know how to fix both. I'd be googling "dynamic batching" after this.)

## SCREEN 2 — Scenario 6 of 12

**First notice:** Phew, this one I can actually parse. It's a latency budget and a disagreement with a tech lead. That's a normal work thing. 310 + up to 180 = 490, over 400. I can do that much math.

Also noticing I skipped from 1 to 6 in what I'm shown, but in the real thing I'd have done 2–5. By now I'd be a bit tired and a bit demoralised from the GPU ones.

**Continue or close?** Continue. This one gives me a little confidence back.

**My answer:**
> I'd push back because if we run it async then the bad content already went to the user before we retract it, and for a safety policy that's kind of the whole point, retracting after the fact doesn't really undo it. Policy says every request so async probably doesn't satisfy the policy anyway. But I get the latency concern, 310 + 180 at p99 puts us at ~490 which blows the 400 budget. Options: run the classifier in parallel with the model starting up instead of before it, so it overlaps instead of adding. Or make the classifier faster, cache results for repeated inputs, or scale it out so the p99 comes down. I'd say lets measure where the 310 is going first before deciding.

## SCREEN 3 — Scenario 12 of 12

**First notice:** Oh nice, "charges a card" and "retries the whole turn." This is queues and retries, I've been burned by this exact thing at work with a webhook that double-sent. I feel like I actually know something here.

**Continue or close?** I'm at the end, so yes I'd finish. Mostly I want to see what it says about me now.

**My answer:**
> The actual bug is that retrying the whole turn re-runs every tool, including the ones with side effects, so if the email tool succeeded but some other tool timed out we send the email again and charge the card again. Moving retries to the tool layer is better because you only retry the one that failed, but it doesn't fully fix it, because a timeout doesn't mean it didn't happen. The charge might have gone through and just been slow. So the tools with side effects need idempotency keys, like a request id per tool call, so a retry with the same key doesn't charge twice. I'd tell my teammate tool-level retries are good but only safe if the side-effect tools are idempotent, and I'd also add timeouts that make sense since 8s p99 is long.

## Scenarios I didn't see in full (2–5, 7–11)

Going by the format, my guess is roughly half are GPU/inference-specific (KV cache, batching, memory, throughput) and half are more normal distributed-systems tradeoffs. On the GPU ones I'd write something vague with a load balancer, a cache, or "add replicas," and I'd know it was weak. On the normal backend ones (retries, queues, budgets, rollouts) I'd do ok, maybe not great on the numbers since I've never had to size anything. Realistically the risk point is scenarios 2–5: if those were four GPU ones in a row after scenario 1, I'd probably have closed the tab around 4 with "yeah I'm cooked" and gone back to YouTube. If one of them was something familiar, I keep going.

---

## ANSWERS

**Scenario 1:**
> First I'd want to clarify what the traffic looks like, is it bursty or steady, and are the prompts similar sizes. Assuming its steady-ish: the batch size of 32 seems like the problem since its fixed. If requests wait for the batch to fill up thats adding latency. I'd try making the batch size smaller or adding a timeout so it doesn't wait for 32. Also maybe add more replicas behind the load balancer to spread the load. I'm not sure why utilization would be low though if latency is high, maybe the bottleneck is somewhere else like the request queue or network. Number: p99 TTFT going under 400ms.

**Scenario 6:**
> I'd push back because if we run it async then the bad content already went to the user before we retract it, and for a safety policy that's kind of the whole point, retracting after the fact doesn't really undo it. Policy says every request so async probably doesn't satisfy the policy anyway. But I get the latency concern, 310 + 180 at p99 puts us at ~490 which blows the 400 budget. Options: run the classifier in parallel with the model starting up instead of before it, so it overlaps instead of adding. Or make the classifier faster, cache results for repeated inputs, or scale it out so the p99 comes down. I'd say lets measure where the 310 is going first before deciding.

**Scenario 12:**
> The actual bug is that retrying the whole turn re-runs every tool, including the ones with side effects, so if the email tool succeeded but some other tool timed out we send the email again and charge the card again. Moving retries to the tool layer is better because you only retry the one that failed, but it doesn't fully fix it, because a timeout doesn't mean it didn't happen. The charge might have gone through and just been slow. So the tools with side effects need idempotency keys, like a request id per tool call, so a retry with the same key doesn't charge twice. I'd tell my teammate tool-level retries are good but only safe if the side-effect tools are idempotent, and I'd also add timeouts that make sense since 8s p99 is long.

# PART 2

## Part A

### SCREEN 4 — Scoring
**First notice:** 5 seconds of "scoring against a 6-axis rubric." Bracing for it. Part of me wants to close before the number shows up, but I'm curious and nobody else sees this.
**Continue or close?** Continue.

### SCREEN 5 — Result
**First notice:** 47/100. Oof. But then it quotes my actual sentence back to me, the "I'm not sure why utilization would be low" line, and tells me that's exactly the question. That stings, but it's fair, I literally wrote that I didn't know. "Requests wait for the batch to fill while the GPUs sit idle" is a short explanation I actually get. It's queue stuff! It's the same as a batch job waiting for N messages. I could have reasoned that out and I didn't.

The strength part matters more than I expected. It quotes my scenario 12 line and says most people miss it. Ok, so I'm not totally cooked. It's not just "you're bad at AI," it's one thing I can work on.

"Do this tonight" is a real, small task. Out loud, though... I'd probably do it in my head or type it.

I'd click "See an at-bar answer to scenario 1." Yes, right away.

**Continue or close?** Continue. This is the first time in two weeks of YouTube that something told me what I specifically got wrong.

### SCREEN 6 — Scorecard
**First notice:** Wait. Screen 5 said Capacity & cost estimation was "below bar," and here it says "no signal," with the box in the lowest slot. So which one? I did give an answer, a bad one, but I gave numbers (p99 under 400). "No signal" reads like I said nothing. That makes me trust the scoring a bit less. And High-level design is just a dash, no explanation. Did I get scored on it or not?

Also "n = 112 takers" printed on the card. That's small. It's fine for me, but it reminds me this is something new.

I would never post this card. "Below bar" in tradeoffs, "no signal" in capacity, with my name near it? No.

**Continue or close?** Continue. I want the at-bar answer.

### SCREEN 7 — Share
**First notice:** Good that "attach my scorecard" is off by default. If it were on I'd be nervous about clicking anything. I'm not posting to LinkedIn, my manager follows me there. X I don't really use. "Send the challenge" is the only one I'd even think about, and only to one person.

The leaderboard link: I'd click it to see how others did on scenario 1, as long as I'm not on it by name.

**Continue or close?** Continue. I don't share anything publicly.

### SCREEN 8 — Signup
**First notice:** Fine. Free, no card, and they already showed me something real before asking. A free AI mock is honestly what I want with 3 weeks to go. I'd use Google, or a personal email, definitely not my work one.
**Continue or close?** Sign up. I'd do the free mock that night or the next.

### SCREEN 9 — Pricing
**First notice:** $89 one-time for 30 days fits my onsite window exactly, and it's not a subscription I'll forget to cancel. It costs more than Hello Interview's ~$47, so it has to be clearly more targeted to AI-lab loops. 40 scenarios sounds decent. Lifetime at $249 and "Design Review Mode, present a migration to a VP": not for me, I just need to pass one onsite. $199 for a human review of one session is a lot. Maybe if I bomb the mocks.
**Continue or close?** Depends on the free mock's report. If it's as specific as screen 5, I'm close to buying.

## Part B

### First question screen: DO THIS TONIGHT ("why does a fixed batch make latency and utilisation bad at the same time? End with one number.")
(Typed, not out loud.)
> With a fixed batch of 32, a request can't start until 31 others show up, so the first ones sit in the queue waiting. That's the latency. Meanwhile the GPUs aren't doing anything while the batch fills, so utilisation is low. Both are bad because of the same wait. If a decode step is ~10ms then the compute isn't the problem, the 1.2s is mostly waiting for the batch to fill. Fix would be to not wait for a full batch, let requests join as they arrive (I think thats what continuous batching is?). Number: p99 TTFT under 400ms, and utilisation going up at the same time.

(Still not sure I'd have the "one number" right. I'm mostly repeating what screen 5 told me.)

### 1. TRUTH
It told me my problem isn't "not knowing AI stuff." It's that I don't reason through numbers, even when the scenario hands them to me. That's right, and I didn't know it. It felt a bit insulting for about ten seconds and then accurate.

### 2. POST
NONE. I'm not publicly posting anything about prepping for interviews when my manager doesn't know I'm looking, and a 47 is not something I'd attach my name to. The pre-filled text is harmless without the scorecard, but even "scenario 12 got me" signals I'm interviewing. Maybe, after I land an offer, one anonymous comment in the Blind thread where I found this: "the system design diagnostic someone linked here was actually useful, it told me I wasn't doing the math." No link to my profile.

### 3. WHO SEES IT
My current manager. Down: not because of the score, but because it means I'm leaving. That's why there's no post.

### 4. CHALLENGE
My college friend who's now at a big tech company and also quietly looking at AI labs. DM: "took this system design thing for AI lab loops, it roasted me on capacity estimation lol. try it and tell me what you get on scenario 1, no judgment." Honestly I'd only send it if I thought they'd score close to me. I'm not sending it to someone who'll get 80.

### 5. RETURN
Tonight or tomorrow, for the free mock. After that, probably every day or two until the onsite, if I pay. What brings me back is the onsite date, not the product. After the onsite: never, unless I fail and have to do it again.

### 6. LOVE
Somewhat disappointed, leaning very, but only for these 3 weeks. Instead I'd use Hello Interview plus YouTube plus googling "KV cache." That's worse, because none of it tells me what I personally got wrong, and it's mostly "design Twitter," not GPU stuff.

### 7. PAY
Probably yes on the $89, with my own money. First, the free mock report has to be as specific as screen 5, quoting my words and giving one fix, not generic feedback. And the 40 scenarios need to actually match what AI labs ask (a public scenario page or two I can check against the Blind write-ups would help). $249 lifetime: no, I don't need it forever. If the mock report is generic, I buy Hello Interview at $47 instead.

### 8. DEALBREAKER
The scorecard says "no signal" for capacity estimation when the result screen just told me I was "below bar" on it. If the score contradicts itself between two screens, how much do I trust the 47?

### 9. TELL A FRIEND
"Free 12-minute system design quiz with actual GPU numbers. It quotes your answers back and tells you the one thing you're doing wrong, kind of brutal but useful."

### 10. SEEING IT FROM SOMEONE ELSE
If a peer posted a 47 scorecard, I'd think slightly less of their judgment for posting it, but more of their honesty. Mostly I'd be relieved I'm not the only one. If they posted a high score, I'd assume they're showing off, and I'd go try it to see if I can beat it.
