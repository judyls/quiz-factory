# Persona 7 — Phase 1

## SCREEN 1 — First paint / Scenario 1

**First notice:** "frontier-lab loops." So it's an interview prep thing. I'm not interviewing. Almost closed it right there. What kept me: there's no signup wall, the question is already on screen, and it's a real-sounding problem with real numbers, not "design Twitter." And "answer like you would out loud in the room" — that's literally my promo feedback. I'm curious whether I can do it in 60 seconds. Not touching the mic; I'm at my desk on a Slack-heavy afternoon.

**Continue?** Yes, tentatively. One scenario. If it starts telling me about "landing the offer" I'm gone.

**My answer (typed, ~60s):**

> I'd move off the fixed batch size to continuous batching — something like what vLLM does, where requests join and leave the batch at the token level instead of waiting for a full batch of 32 to form. Right now requests are probably sitting in a queue waiting for the batch to fill or for the slowest sequence in the batch to finish, which is why TTFT is high, and the GPU is idle in between, which is why utilization is low. With continuous batching new requests get prefilled as soon as there's room. I'd measure p99 TTFT and GPU utilization before/after and expect TTFT to drop under 400 and utilization to go up. Might also look at separating prefill from decode if that's not enough.

(Honestly I'm not sure that's what they want. I know how continuous batching works. I didn't say why it beats just lowering the batch size, which is probably the obvious alternative someone in the room would throw at me. That's... kind of exactly my feedback.)

## SCREEN 2 — Scenario 6 of 12

**First notice:** "Say what you would say to them." Okay, this one is pointed at me specifically. Disagreeing with a tech lead in the room is the thing I'm bad at. Also I notice I skipped from 1 to 6 somewhere — fine.

**Continue?** Yes. This one's more interesting to me than the GPU one because it's about pushing back, which is my actual problem at work.

**My answer:**

> I'd say: I don't think async works here, because once tokens are streamed to the user we can't really take them back — retracting after the fact means the user already saw it, and the policy says it runs on every request, which I read as before output, not after. Instead I'd run the classifier in parallel with prefill so it overlaps with work we're already doing, and only gate the first token on it. That way we're not adding 40–180ms serially on top. If we still blow the budget we could look at a smaller/faster classifier or caching for repeated prompts.

(I didn't do the math out loud — 310 plus 180 is way over 400, so serial is dead at p99. I knew that. I didn't say it. I also kind of hedged with "I don't think" to a tech lead. Classic.)

## SCREEN 3 — Scenario 12 of 12

**First notice:** "1 left." That went fast, which is good. Side effects plus retries — this one I actually live in, we have a payments-adjacent service.

**Continue?** Yes, I'm finishing it. I want to see what it says about me.

**My answer:**

> The actual bug is that retrying the whole turn re-runs tools that have side effects, so a timeout on some unrelated tool can cause the email to send twice or the card to be charged twice. Moving retries to the tool layer is better since you only retry the one that failed, but it doesn't fix the core problem: a timeout doesn't mean the call didn't happen. The charge might have gone through and just been slow. So you need idempotency keys on the side-effecting tools — generate a key per tool call, pass it down, and the payment/email service dedupes on it. Then retries at either layer are safe. I'd tell them the tool-layer retry is a good change but should ship with idempotency, not instead of it.

(Felt good about this one. Still: I described the fix. I'm not sure I made the case for why it beats their version strongly enough that they'd drop their PR.)

## Scenarios 2–5, 7–11 (not seen in full)

Probably similar: anything distributed-systems/correctness I'd get the right design and explain the mechanism; anything specific to GPU/LLM serving I'd be shakier and lean on whatever I've read on blogs. Across all of them I'd likely pick the reasonable option and not explicitly name the alternative I'm rejecting or put a number on the tradeoff. Some I'd probably skip-type in 20 seconds because I got bored by question 8.

---

## ANSWERS

**Scenario 1:**

> I'd move off the fixed batch size to continuous batching — something like what vLLM does, where requests join and leave the batch at the token level instead of waiting for a full batch of 32 to form. Right now requests are probably sitting in a queue waiting for the batch to fill or for the slowest sequence in the batch to finish, which is why TTFT is high, and the GPU is idle in between, which is why utilization is low. With continuous batching new requests get prefilled as soon as there's room. I'd measure p99 TTFT and GPU utilization before/after and expect TTFT to drop under 400 and utilization to go up. Might also look at separating prefill from decode if that's not enough.

**Scenario 6:**

> I'd say: I don't think async works here, because once tokens are streamed to the user we can't really take them back — retracting after the fact means the user already saw it, and the policy says it runs on every request, which I read as before output, not after. Instead I'd run the classifier in parallel with prefill so it overlaps with work we're already doing, and only gate the first token on it. That way we're not adding 40–180ms serially on top. If we still blow the budget we could look at a smaller/faster classifier or caching for repeated prompts.

**Scenario 12:**

> The actual bug is that retrying the whole turn re-runs tools that have side effects, so a timeout on some unrelated tool can cause the email to send twice or the card to be charged twice. Moving retries to the tool layer is better since you only retry the one that failed, but it doesn't fix the core problem: a timeout doesn't mean the call didn't happen. The charge might have gone through and just been slow. So you need idempotency keys on the side-effecting tools — generate a key per tool call, pass it down, and the payment/email service dedupes on it. Then retries at either layer are safe. I'd tell them the tool-layer retry is a good change but should ship with idempotency, not instead of it.

# PART 2

## Part A

### SCREEN 4 — Scoring

Five seconds, fine. "6-axis rubric" sounds like the promo rubric at work, which makes me more nervous than a quiz should. Continue.

### SCREEN 5 — Reveal

**First notice:** 40/100. Ouch. Then it quotes my own sentence back at me, and it's right. "Right fix, no number behind it." I literally wrote in my own notes that I knew 310 + 180 blows 400 and didn't say it. It caught exactly the thing I caught, and one I didn't (no decode-step math in 1, I wouldn't have known to do that).

The strength line is also fair. "The charge might have gone through and just been slow" was the sentence I was proudest of. It noticed. That makes me trust the blind spot more.

"Interviewers in this loop ask for the number." Again, I'm not in a loop. But swap "interviewers" for "my skip-level in design review" and it's the same sentence. That's my promo feedback with specifics I never got from my manager.

**Continue?** Yes. I'd probably actually do the "do this tonight." It's two re-answers, small enough. I'd click the at-bar answer for scenario 1 because I want to see what "decode-step time" arithmetic looks like.

### SCREEN 6 — Scorecard

**First notice:** Wait. Screen 5 said capacity estimation was "below bar" and that it was my blind spot. Here it says "no signal." Which is it? And High-level design is just "—". If it can't make up its mind between two screens, I'm less sure about the 40.

Tradeoff articulation below bar, communication at bar. That's interesting, and maybe the most useful thing on the page: it says I communicate fine, I just don't put tradeoffs in the content. My read of my promo feedback was "presence problem." This says content problem. That's a real reframe for me, if it's right.

Header: "FRONTIER-LAB LOOP · DIAGNOSTIC EVALUATION." I'm never sharing an image that says that. It reads as "I'm interviewing at OpenAI."

**Continue?** Yes, but I'm reading it, not sharing it.

### SCREEN 7 — Share

**First notice:** Biggest button is "Send to someone prepping." I don't know anyone prepping, or at least nobody who told me. Skip. The LinkedIn post text is fine-ish, but "Scenario 12 got me" isn't even true. Scenario 12 was my strength. Scenario 1 got me. Scorecard is off by default, good, it stays off.

Leaderboard: no. Seeing myself below a bunch of strangers on a job-seeker leaderboard does nothing for me.

**Continue?** Didn't share. Clicked the scenario 1 at-bar answer, which is what I wanted anyway.

### SCREEN 8 — Signup

If the at-bar answer is behind this, I'd sign up with my personal Gmail. Not Google with my work account, and not to "take your first mock interview." I'd do the mock only if it doesn't feel like interview practice. Mild continue, maybe 60/40.

### SCREEN 9 — Pricing

**First notice:** Design Review Mode, "defend your RFC to a skeptical staff engineer, run a design review." That's THE thing I need. It's the only line on this page written for me, and it's locked in the $249 Lifetime tier, under "Loop Sprint" and "AI mock interviews." I'd have to expense something whose plan names are all interview prep.

$199 human review of one transcript is interesting but steep for one session, and I'm not sure who the "staff engineer" is.

**Continue?** I don't buy today. I screenshot the Design Review Mode line.

## Part B

**First question screen:** answered in Part 1 (Scenario 1 answer above, unchanged).

1. **TRUTH:** I pick the right design and explain how it works, but I don't put numbers or the rejected alternative in the room. It's accurate, a little insulting at 40, and I half-knew it. The new part is that it's a content habit, not a presence problem. That one's actually useful.

2. **POST:** NONE today. Maybe in a few weeks, on LinkedIn, if I'd re-done the drills and noticed a difference at work. Something like: "My promo feedback said 'articulate tradeoffs.' I thought it was about confidence. Turns out I just never say the number. Been opening every design comment with one line of arithmetic for 3 weeks. Small habit, noticeably different reviews." No link to a "frontier-lab loop" quiz, no scorecard. I wouldn't use the pre-filled text, because it says scenario 12 got me and it didn't, and it reads like I'm prepping to leave.

3. **WHO SEES IT:** My manager. The arithmetic post: up, it shows I'm acting on feedback. A scorecard that says "frontier-lab loop": down, hard, because it says "I'm interviewing."

4. **CHALLENGE:** NONE via the button. If anyone, a peer on my team who got similar promo feedback, over Slack DM: "This weirdly nailed my promo feedback. Ignore the interview framing, the scenario 6 question is basically every design review we have." But even that is maybe.

5. **RETURN:** Tonight or this week to re-answer 1 and 6, since it told me exactly what to do. Then again only if there's a design-review mode I can get to without the interview wrapper. If not, probably never after that.

6. **LOVE:** Somewhat disappointed. Instead I'd... ask my manager for more specific feedback, which I've been avoiding, or reread my own RFCs. That's worse: slower and vaguer. Nobody else quoted my own sentence and said "no number."

7. **PAY:** Not today. $249 on the company learning budget, maybe, but only if Design Review Mode is something I can try first and the receipt doesn't say "Loop Sprint / mock interviews." I won't put interview prep on an expense report while I'm going for promo. My own money: no.

8. **DEALBREAKER:** Capacity estimation is "below bar" and the blind spot on one screen, then "no signal" on the next. If the scoring contradicts itself between two screens, why trust the 40?

9. **TELL A FRIEND:** "It's an interview-prep quiz, but it told me in two minutes what my promo feedback actually meant: I never say the number."

10. **SEEING IT FROM SOMEONE ELSE:** Peer: slightly less, mostly because it signals they're interviewing, and a 40 is a weird thing to broadcast. Candidate I'm interviewing: neutral to slightly more if they'd clearly worked on the blind spot, but I wouldn't weigh a quiz scorecard.
