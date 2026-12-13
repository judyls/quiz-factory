# Persona 4: staff infra engineer at an AI lab, interviews candidates

## Part A: Walk-through

### SCREEN 1: First paint / Scenario 1

What I notice: no landing page and no "unlock your potential" hero, just a question, and it has real numbers in it. 70B on 4xH100 with p99 TTFT at 1.2s and 45% util, both bad at once. Someone who has actually run inference wrote this. That buys it about 90 seconds of my attention.

Continue. I answer because the question is good, and I want to see whether the grader can tell a real answer from a recited one.

My answer (typed, roughly what I'd say out loud):

> Bad latency and bad util at the same time means requests are sitting in a queue, not
> fighting over compute. A fixed batch of 32 means you either wait for the batch to fill or
> run it until the longest sequence finishes, so a new request can't get in until a slot
> frees. GPUs idle during the tail, and TTFT eats the wait. First change: move to
> continuous batching, scheduled per iteration, with chunked prefill so a big prompt doesn't
> stall decode for everyone else. Cap prefill tokens per step. Don't touch hardware or
> parallelism yet.
> The number that says it worked is p99 TTFT under 400ms *at the same or higher request
> rate*. I'd also watch queue wait time separately from prefill time, so I know which one
> moved. If util goes up and TTFT doesn't come down, the problem is prefill contention and
> I look at disaggregating prefill and decode next.

I didn't size the KV cache. A candidate who did would beat me on this one, and I know it.

### SCREEN 2: Scenario 6

What I notice: it's a people question dressed up as a systems question, which is exactly what we actually test. "Run it async and retract" is the answer every candidate who has never been on an incident gives. Good plant.

Continue. Short answer: once a token has streamed to the user you can't retract it, so async means the policy is violated on every bad output. Then 310 + 180 at p99 is 490, so it blows the budget inline. Run the classifier on the prompt in parallel with prefill and gate the first token on it, which hides most of the p50. Put streaming output checks on chunks. If the p99 tail is still over budget, the fix is a faster classifier, not skipping it. Then the thing I'd actually say to the TL: "the budget is the negotiable part, the policy isn't."

### SCREEN 3: Scenario 12

What I notice: this one's good too. The bug is that the side-effecting tools aren't idempotent, and both retry strategies still double-charge the card. Moving retries down a layer just makes the double-send faster. You need idempotency keys per tool call, per-tool timeouts with partial-result handling, and no blind retries on anything with side effects. Also: 12 tools with a 2% timeout each means ~22% of turns hit at least one timeout, so whole-turn retry is a disaster on its own.

Continue. The scenarios are the product here and they're better than half the loops I've sat on. I rattled off the remaining ones in two or three sentences each.

### SCREEN 4: Scoring

What I notice: "6-axis rubric." Fine. Five seconds. I'm waiting to see whether it rewards how many buzzwords I used.

Continue.

### SCREEN 5: Reveal (5-HIGH)

What I notice first: "84th percentile among engineers targeting frontier-lab loops." Of whom? How many people? Since when? This is the line that smells like every other prep site. If n is 40 people from a launch thread, say so.

The blind spot is plausible: I did stop short of "that flips if" on a couple of them, because 60 seconds and a text box. But "said why only 4 times" doesn't square with what I wrote. Every answer above says why. So either the grader wants a specific phrasing (buzzword scoring by another name) or it's counting something I can't see. "Capacity & cost 93rd": I literally didn't size the KV cache on Q1. Flattering where I was weakest, harsh where I was fine. That's the opposite of calibrated.

"1 free AI mock interview" in the locked bar: there it is, the AI prep grift signal. I knew it was coming but it still costs points.

Continue, but only to click `See an at-bar answer to scenario 1 →`. That's the real test: if the worked answer says "use continuous batching" and stops, I'm done. If it sizes the KV cache and says what flips the decision, I'll respect it. I don't click Sign up.

### SCREEN 6: Share artifact

What I notice: the eval-form styling is clever. It looks like the thing I fill out after a loop, which is half funny and half creepy. A candidate would post this. I wouldn't post a score card from a tool I just caught miscounting my own answers.

Continue (just looking).

### SCREEN 7: Share

What I notice: the pre-filled text says "fixing that before my onsite." I'm not having an onsite, I'm running them. The copy assumes every taker is a candidate. And "Leaderboard": per-scenario percentiles are actually more interesting to me than my own score, because I'd want to know what fraction of people say "retry at the tool layer."

Close the tab after peeking at the leaderboard. Not signing up.

## Part B

1. **TRUTH:** It told me I don't name the flip condition. That's half-right and I half-knew it, but it came with a strength score on the one axis I visibly skipped, so overall it felt flattering, and that makes me trust the true half less.

2. **POST:** Not the score. Not the pre-filled text. At most a reply in the original thread, on X:
   > The scenarios in this are genuinely good: real numbers, and #12 is the idempotency
   > trap most candidates walk into. The percentile is fiction until they tell me the n.
   > Ignore the score, steal the questions.

   More likely: NONE, just a bookmark.

3. **WHO SEES IT:** Another staff engineer on our interview loop. Up a little if I'm the one dunking on the percentile while crediting the questions. Down if I'd posted my 84th percentile like it meant something.

4. **CHALLENGE:** Not a challenge link. I'd DM the scenario 12 page (`/q/<slug>`) to the person who runs our interviewer calibration: "this is a decent plant for the agent-orchestration round, compare to ours." The head-to-head mechanic is irrelevant to me.

5. **RETURN:** NEVER as a taker. Maybe once, if someone posts that they added a new batch of scenarios, to read the scenario pages.

6. **LOVE:** Not disappointed. I'd use our own question bank. The scenario pages would be the only loss, and that's a small one.

7. **PAY:** No. Not a candidate, not my money, and I wouldn't expense "AI mock interviews." The only thing I'd ever pay for here is licensing the scenarios for interviewer training, and that's not on the menu.

8. **DEALBREAKER:** "84th percentile among engineers targeting frontier-lab loops" with no n, next to counts ("said why only 4 times") that didn't match what I actually wrote. A made-up-looking percentile from a grader that misreads answers is the grift signal.

9. **TELL A FRIEND:** "Good system design questions with real numbers in them; ignore the score."
