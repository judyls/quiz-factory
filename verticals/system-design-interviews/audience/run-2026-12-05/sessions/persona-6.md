# Persona 6 — Lurker, L5 infra engineer

## Part A — Walk-through

### SCREEN 1 — First paint

No landing page, no "enter your email to begin", just a question with real numbers in it. That gets my attention. 70B on 4xH100, TTFT p99 1.2s and 45% util, which is a real prod situation and not "design Twitter". Same night the AI lab recruiter emailed me, too. Fine, I'll type one.

**Continue.**

My answer (typed, not mic; I'm not talking out loud at my desk):

> Fixed batch of 32 is the problem. Requests wait for the batch to fill (or for the slowest seq in it) so TTFT is queueing time, and GPUs idle between batches because decode finishes ragged. Move to continuous batching (iteration-level scheduling, vLLM/TGI style) so new requests join at the next step instead of waiting. Probably also chunk prefill so a long prompt doesn't stall everyone's decode. Paged KV cache so you can actually fit more concurrent seqs in memory. Metric: p99 TTFT under 400ms at the same QPS, and I'd watch queue wait time separately from prefill time to confirm the wait went away. Util should go up too but that's secondary.

Didn't say what breaks under load, didn't say anything about admission control if KV cache fills. Whatever, 60 seconds.

### SCREEN 2 — Scenario 6 of 12

Safety classifier at 40/180ms against 90ms of headroom. Good one, the numbers actually force the argument. Answer was roughly: async-then-retract doesn't work for streamed tokens the user already saw, policy says "every request" so it's a compliance call and not ours, run it in parallel with prefill so it overlaps, and if p99 still blows the budget, gate only first-token emission on it. I'm not sure that last part holds up.

**Continue.** Six done, six left. The counter matters; I wouldn't do this without it.

### SCREEN 3 — Scenario 12 of 12

The bug is non-idempotent side effects. Retrying the whole turn re-sends the email and re-charges the card. Moving retries to the tool layer still double-charges if the first call actually succeeded and only the response timed out. Need idempotency keys per tool call. I'm fairly confident on this one, but I wrote "idempotency keys" and moved on. Didn't say anything about the 12-way fan-out p99 tail (2% x 12 means roughly 1 in 5 turns hits a timeout), which I only noticed after hitting submit.

**Continue.** I'm already this far, so I want the number.

### SCREEN 4 — Scoring

5 seconds. Fine. Half expecting the email wall here.

**Continue.**

### SCREEN 5 — Reveal (5-MID)

51st percentile. Blind spot is deep dive / failure modes, 27th. "In the agent scenario you'd have charged the card twice." I literally said idempotency keys. Maybe it means I didn't say what happens when the key store itself is down, or the timeout math. Either way it's annoying, and it's right that I never once said "the first thing that breaks is X". Strength high-level 70th, ok.

"51st percentile among engineers targeting frontier-lab loops", among whom? How many people have taken this? Smells made-up on day one.

`[Sign up free]` for the "full breakdown": no. That's the funnel. I'm not clicking a locked item. I'd click the free "see an at-bar answer to scenario 1" link though, because I want to know if continuous batching was the answer or if I missed something.

**Continue, but only on the free stuff.** Not clicking locked items.

### SCREEN 6 — Share artifact

Looks like an actual interview eval form, which is kind of clever. But I'm not putting "Blind spot: Deep dive & failure modes" on my LinkedIn while a recruiter is looking at me. Hard no to posting it. I'd screenshot it for the group chat, maybe.

**Continue.**

### SCREEN 7 — Share

Pre-filled text says "Fixing that before my onsite." I don't have an onsite. Nobody I know writes "X was fine. Y was not." Ignoring X and LinkedIn entirely.

Copy challenge link: actually yes, that's the one button I'd use. Leaderboard per scenario: I'd click it to see if everyone bombed scenario 12 or just me.

**Continue** (leaderboard, copy link), then close.

### SCREEN 8 — Signup

Never reached. I don't click locked items. If I had, email or Google means instant close.

### SCREEN 9 — Pricing

Never reached.

## Part B

1. **TRUTH:** I talk through designs fine but don't volunteer how they break. That's probably right and I half-knew it, since my design docs at work have a thin "risks" section. It felt accurate, with a little insult from the "charged the card twice" line when I did say idempotency.

2. **POST:** NONE publicly. I never post, and I'm not advertising a weakness while a recruiter's in my inbox. Group chat only, with a screenshot of the card plus: "lol this one actually asks about continuous batching and agent retries. 51st pctl, apparently I'd double charge your card"

3. **WHO SEES IT:** The group chat. One of them is at a lab now; his opinion goes slightly down if he beats me, slightly up that I'm even looking. Nobody else sees it.

4. **CHALLENGE:** The ex-colleague who went to the AI lab last year. Message: "do this, no signup. bet you beat me on the GPU one and lose on the agent one". Sent via the group chat, so really all three of them.

5. **RETURN:** If the lab recruiter actually schedules a loop, I'd come back to redo it and see if the number moved. Otherwise probably never. Maybe if someone in the chat posts a higher score and I want to beat it.

6. **LOVE:** Not disappointed. I'd go back to bookmarked prep-site guides and Blind threads. Those are worse at the "do I actually know this" question, but I wasn't paying for an answer to that question.

7. **PAY:** No, not now. If a loop gets scheduled, $89 from my own money is plausible for 30 days of mocks, or I'd expense it if the employer has a learning budget (they don't for job-hunting, so own money). $249 lifetime, no. I'd need the free at-bar answers to be good first, and I'd need a loop on the calendar.

8. **DEALBREAKER:** "51st percentile among engineers targeting frontier-lab loops" with no n anywhere. The precision makes me assume it's invented. The second biggest is the pre-filled "before my onsite" text putting words in my mouth.

9. **TELL A FRIEND:** "12 short system design questions about actual LLM serving/agent stuff, no signup until the end, the score is probably fake but the questions are good."
