# Persona 6 — Lurker, L5 infra — Phase 1

## SCREEN 1 — First paint, Scenario 1 of 12

**First thing I notice:** No signup wall, no "enter your email to see results". Just a question. OK, that's the only reason I'm still here. "frontier-lab loops" in the header is exactly the itch from that recruiter email. 12 min is a lie probably but whatever.

Mic button: not touching it. I'm at my desk at work, I'm not talking out loud to a Blind link.

The question itself is actually a real question, not "design twitter". 70B on 4xH100, numbers that look like a real dashboard. That's what keeps me.

**Continue?** Yes. For now.

**My answer (typed, ~60s):**

> fixed batch of 32 is the problem. requests wait for the batch to fill / wait behind long generations so TTFT blows up, and meanwhile you're not keeping the gpus busy because batches finish unevenly and slots sit idle. switch to continuous batching (vllm/tgi style, iteration level scheduling) so new requests join as soon as a slot frees. also probably cap max batch by tokens not requests. number: p99 TTFT under 400ms, and gpu util should go up at the same time, like 70%+. if util goes up but ttft doesnt drop, then prefill is the bottleneck

## SCREEN 2 — Scenario 6 of 12 (`6 left`)

**First thing I notice:** Jumped from 1 to 6, so I guess I did 2–5. Honestly by scenario 4 I was typing shorter. This one is less "infra" and more "argue with your TL", which I'm less comfortable with. The numbers matter though: 310 + 180 = 490, over budget, so the TL isn't crazy.

**Continue?** Yes, but I'm getting a bit tired of typing. Halfway mark helps.

**My answer:**

> async + retract means the user already saw the bad output, retracting doesnt unsee it, and if it's streaming they might have copied it. policy says runs on every request, i read that as before the user sees it. but i get the latency problem, 310+180 is 490. so instead of fully serial, run the classifier on the input in parallel with prefill, it's 40ms p50 so most of the time it's hidden under prefill. only hold the first token until the classifier returns. p99 case is the problem, so look at why p99 is 180, maybe batch it or give it its own gpu. worst case we eat it on the tail and go back to whoever set the policy about the budget

## SCREEN 3 — Scenario 12 of 12 (`1 left`)

**First thing I notice:** Last one. Agents, side effects, "charges a card". OK this one is clearly testing something specific and I can feel there's a trap. Quick math: 12 tools at 2% timeout each, 1 - 0.98^12 ≈ 21%, so about 1 in 5 turns retries the whole thing. That's insane.

**Continue?** Yes, I want to see the results now. Sunk cost.

**My answer:**

> math first: 1-0.98^12 is like 21% of turns hitting at least one timeout, so whole-turn retry reruns all 12 tools a fifth of the time, including send email and charge card. thats the bug, you're re-executing side effects that already succeeded. users get double charged. teammate's fix is better than today because you'd only retry the one tool that failed, not all 12. but i'd not retry the side-effect tools automatically, mark them non-retryable and surface the failure. also 8s p99 is high, timeout should be tuned to that, maybe 2% is just the timeout being set too tight

## Scenarios I didn't see in full (2–5, 7–11)

- Pure serving / capacity math ones (KV cache, GPU count, throughput): probably fine, numbers are my comfort zone.
- Anything about failure modes, rollouts, "what could go wrong": I'd give the main fix and skip the risks part. That's how my design docs look too.
- Anything people/stakeholder-flavoured like scenario 6: shaky, short answers.
- Honestly 7–11 got 2–3 line answers each. I almost bailed around 8–9; the only thing that kept me going was no email gate and the "N left" counter getting small.

---

## ANSWERS

**Scenario 1:**
> fixed batch of 32 is the problem. requests wait for the batch to fill / wait behind long generations so TTFT blows up, and meanwhile you're not keeping the gpus busy because batches finish unevenly and slots sit idle. switch to continuous batching (vllm/tgi style, iteration level scheduling) so new requests join as soon as a slot frees. also probably cap max batch by tokens not requests. number: p99 TTFT under 400ms, and gpu util should go up at the same time, like 70%+. if util goes up but ttft doesnt drop, then prefill is the bottleneck

**Scenario 6:**
> async + retract means the user already saw the bad output, retracting doesnt unsee it, and if it's streaming they might have copied it. policy says runs on every request, i read that as before the user sees it. but i get the latency problem, 310+180 is 490. so instead of fully serial, run the classifier on the input in parallel with prefill, it's 40ms p50 so most of the time it's hidden under prefill. only hold the first token until the classifier returns. p99 case is the problem, so look at why p99 is 180, maybe batch it or give it its own gpu. worst case we eat it on the tail and go back to whoever set the policy about the budget

**Scenario 12:**
> math first: 1-0.98^12 is like 21% of turns hitting at least one timeout, so whole-turn retry reruns all 12 tools a fifth of the time, including send email and charge card. thats the bug, you're re-executing side effects that already succeeded. users get double charged. teammate's fix is better than today because you'd only retry the one tool that failed, not all 12. but i'd not retry the side-effect tools automatically, mark them non-retryable and surface the failure. also 8s p99 is high, timeout should be tuned to that, maybe 2% is just the timeout being set too tight

# PART 2

## Part A

### SCREEN 4 — Scoring

Five seconds of "scoring". Fine, short enough that I don't alt-tab. Bracing for a "enter email to see results" here, because that's where every one of these hits you.

**Continue?** Yes, waiting.

### SCREEN 5 — Result

No email gate. OK, respect. 53 stings a bit, but no percentile, and "n = 112" up front is weirdly honest. Most sites would invent "top 18%".

The part that got me: it quoted my exact "like 70%+" line and called it out as made up. It was made up. I pulled 70 out of nowhere because it sounded like a healthy util number. Then it pointed at my own 1-0.98^12 and said "you can do this, you just didn't". That's annoyingly fair. No generic "improve your estimation skills" crap. It read what I typed.

"140GB ÷ 13.4 TB/s": yeah, I know that move, I just didn't do it. Kind of want to.

**Continue?** Yes. Clicking "See an at-bar answer to scenario 1". If that link asks for my email, I'm out.

**My redo of scenario 1 (the DO THIS TONIGHT thing; I did it right then, ~2 min, in my head and on a notepad):**

> 70B in fp16 is ~140GB of weights. 4x H100 at ~3.35 TB/s each is ~13.4 TB/s aggregate, so every decode step has to stream all the weights once: 140/13.4 ≈ 10.5ms per step minimum, memory bound, roughly the same whether the batch is 1 or 32. So decode is cheap per token once you batch. TTFT of 1.2s is way more than ~10ms steps plus one prefill, so it's queueing: requests wait for a fixed batch of 32 to drain. Switch to continuous batching and the queue wait goes away. Prefill for a few-thousand-token prompt is compute bound, maybe tens to low hundreds of ms, so that's the TTFT floor, and chunk it so it doesn't stall decode. The number: p99 TTFT, broken into queue wait vs prefill time. Queue wait should drop to near zero. Util goes up as a side effect, I don't need to pick a target.

(Still didn't price prefill properly. Whatever, better than "70%".)

### SCREEN 6 — Scorecard

Six bars, "at bar / below bar". Tradeoff articulation below bar: yeah, scenario 6 was me waffling and then "go back to whoever set the policy". Fair. Requirements scoping at bar is generous, I didn't scope anything, the numbers were handed to me.

"High-level design —" with just a dash. Unscored? Not enough signal? It doesn't say, and that's the one place it feels sloppy.

Would I screenshot this? Into the group chat maybe, just the blind spot line, not the 53.

**Continue?** Yes.

### SCREEN 7 — Share

Big "Send the challenge" button. The pre-filled text isn't cringe, which is rare. "Scenario 12 got me" is a lie for me though. Scenario 12 was my good one; scenario 1 got me.

X / LinkedIn: no. I don't post. Scorecard toggle off by default, good. I wasn't going to attach it anyway.

What I actually do: copy the URL from the address bar, not the challenge button, and drop it in the group chat. Then glance at the leaderboard link.

**Continue?** Yes, for one more click: leaderboard. I want to see if other people also bombed scenario 1.

### SCREEN 8 — Signup

"Sign up free to see the full breakdown." So the leaderboard / full breakdown is behind email. Nope. I already got the useful part. Closing the tab.

**Closed here.** I never see pricing.

---

## Part B

1. **TRUTH:** I do the math when the problem is obviously a math problem and skip it when I think I already know the answer, then guess a number that sounds right. It's right. I half-knew it. Nobody had ever pointed at an actual line I wrote, though. Accurate, slightly insulting in a useful way.

2. **POST:** NONE publicly. I don't post on X, LinkedIn, Blind or HN, ever. In the group chat, word for word:
   > "lol this thing quoted my own answer back at me and called my 70% util number made up. it was. 12 inference infra questions with real numbers, no signup to see your score [link]"

3. **WHO SEES IT:** The group chat, specifically the ex-colleague who's now at a lab. Probably a wash or slightly up: I'm the one who found the non-leetcode thing. I didn't share my score, so nothing goes down.

4. **CHALLENGE:** Same ex-colleague at the lab, in the group chat, not through the challenge button. "you're at a lab, is this what your loops actually look like? take it and tell me your score on #1". I'd paste the plain URL. The challenge flow feels like a referral thing.

5. **RETURN:** If the recruiter actually schedules a loop. Then I'd come back to the scenario pages, maybe redo the 12 to see if the number moves. Otherwise, never on my own. Maybe once if someone in the chat posts a higher score.

6. **LOVE:** Somewhat disappointed. Instead I'd use bookmarked prep-site guides and the vLLM / serving blog posts. Worse, because none of those tell me where I'm actually weak. They just make me feel prepared.

7. **PAY:** Not now. My own money, only once a loop is actually on the calendar. Then $89 for 30 days is fine, about what I'd pay without thinking hard. Lifetime $249, no: I'm not "preparing forever", and Design Review Mode sounds like work. Before paying, I'd want to see the at-bar answers without an email and know the AI mock gives the same quote-your-words feedback, not generic stuff.

8. **DEALBREAKER:** The "High-level design —" dash with no explanation, plus "requirements scoping: at bar" when I didn't scope anything. Makes me wonder how much of the scorecard is real and how much is filler around the one good insight.

9. **TELL A FRIEND:** "12 inference serving questions with real numbers, takes 15 min, no signup, and it tells you the one thing you're bad at using your own answers."

10. **SEEING IT FROM SOMEONE ELSE:** If a peer posted the scorecard, slightly less. Posting a 53 on LinkedIn reads as engagement farming or trying too hard. If they dropped it in the group chat with "lol it got me on X", I'd think the same of them and go take it myself.
