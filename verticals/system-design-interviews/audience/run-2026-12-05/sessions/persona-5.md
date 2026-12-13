# Persona 5: L4 backend engineer, first frontier-lab loop in 3 weeks

## Part A: Walk-through

### SCREEN 1: First paint

Oh. No signup wall, the question is just there. Good, because I was ready to close it if it asked for my email. Then I read "70-billion-parameter model on four H100s" and my stomach drops. This is the exact stuff I've never touched. But this is the kind of thing the Blind post said sank them, so I'm not leaving. 12 minutes is fine, I'm reading Blind at 11pm anyway.

Mic: no. I'm not talking out loud to a website, and I don't trust it not to save my voice. I'm typing.

**My answer (typed, ~60 seconds, honestly):**

> First I'd want to clarify: is the 1.2s p99 from queueing or from the actual prefill? My guess is the fixed batch of 32 is the problem. Requests sit around waiting for the batch to fill, so latency goes up, and when traffic is low the batch is never full, so the GPUs sit idle. I'd switch to dynamic batching: a max batch size plus a max wait time (like 50ms), so you send whatever you have when the timer runs out. I think there's also something called continuous batching for LLMs, where new requests join mid-generation, and I'd look at that. The number that tells me it worked is p99 TTFT going under 400ms without utilization dropping. Ideally utilization goes up too.

(I didn't put a single number on anything. I don't know how long prefill takes for a 70B model or how many tokens per second an H100 does. I'd be guessing.)

**Continue.** I didn't feel totally lost. Batching is just a queue problem, and queues I know.

### SCREEN 2: Scenario 6 of 12

Okay, this one I can actually argue: async plus retract is bad because the user has already seen the bad output. You can't un-show something. Then the math: 310 + 180 = 490, which is over 400. So the real answer is to make the classifier cheaper or run it in parallel with prefill? I'm not sure that's a real thing. I typed something about running it in parallel and blocking only the first token. Felt half right.

Scenarios 2–5 were rough. I skipped one about KV cache memory sizing. I typed "I'd need to know the context length" and moved on, because I literally don't know how to compute that.

**Continue.** The progress counter is doing its job. I'm at "6 left" and I've sunk the time in.

### SCREEN 3: Scenario 12 of 12

Finally a normal backend problem. The bug is that the side-effecting tools aren't idempotent. Retrying the whole turn re-sends the email and re-charges the card, and tool-layer retries have the exact same problem. Fix: idempotency keys per tool call, retry only the failed tool, and make the card charge use the payment provider's idempotency key. I'd tell the teammate retries aren't the fix, idempotency is. Felt good. Probably my best answer.

**Continue.**

### SCREEN 4: Scoring

5 seconds to grade 12 free-text answers against a 6-axis rubric. Sure, it's an LLM. Whatever. I'm nervous about the number.

**Continue.**

### SCREEN 5: Reveal (5-LOW)

22nd percentile. Ugh. Capacity estimation at the 9th percentile. "Sized none of them" is true and it stings, but I knew it. It's the thing I already complain about. The requirements-scoping strength is a little comforting, and it matches how I actually answer.

"Do this tonight: say one number you derived before you name any component." Derived HOW? That's the whole problem. Every video says "assume 100M DAU" and moves on. If this stops at "say a number," it's the same wall. Then I see `See an at-bar answer to scenario 1 →`. That link is the only reason I don't close the tab right here. I click it before anything else.

The at-bar answer page is what decides it. If it shows the actual arithmetic (weights are ~140GB in fp16, split across 4 cards, here's roughly what prefill costs, here's why batch 32 blows the budget), I'll bookmark it and probably sign up. If it's just "use continuous batching" with no numbers, I'm back on YouTube.

Assuming the page shows real numbers: I click a locked item.

**Continue.**

### SCREEN 6: Share artifact

It looks cool, like a real interview packet. I'm not posting it. It literally says "below bar" next to my name in public. My manager is on LinkedIn. I might screenshot it for myself.

**Continue (skipping).**

### SCREEN 7: Share

"Blind spot was not." No. Posting that I'm prepping for an onsite is how my manager finds out I'm interviewing. No X, no LinkedIn. The challenge link: absolutely not to college friends at big tech, so they can watch me lose a head-to-head. The leaderboard is mildly interesting. I'd look at which scenarios everyone bombs, to feel less bad.

**Continue past it.**

### SCREEN 8: Signup

Free, no card, Google. I'd use my personal Gmail, not work. Fine. I want the free mock interview and the full breakdown, especially whether "high-level design" is at bar or not.

**Sign up.**

### SCREEN 9: Pricing

$89 vs the Hello Interview month at ~$47 that I've been eyeing. $89 for 30 days lines up exactly with my 3 weeks. $39/mo is cheaper if I only need one month, though. Why would I pick $89 one-time over $39 that I cancel? That's confusing, and it feels like a trap in one direction or the other. Lifetime at $249: no, I want this to be over. Human review at $199: too much for my own money. Design Review Mode is for staff engineers, not me.

---

## Part B: After the reveal

1. **TRUTH:** It told me I can't size things, and that's right. I already knew it, and it felt accurate rather than insulting, mainly because it also gave me a real strength.

2. **POST:** NONE. Posting "my blind spot was not fine, fixing it before my onsite" tells my current manager I'm interviewing and tells my college friends I'm weak. The only post I'll make is "Excited to announce" if I get the offer, and this tool won't be in it.

3. **WHO SEES IT:** My current manager, and it would go down hard, not because of the score but because it shows I'm leaving.

4. **CHALLENGE:** NONE through the challenge link. At most, I'd DM my one close friend from college who's also job hunting the raw URL: "found this on blind, roasted me on capacity estimation lol, the at-bar answers are actually useful." No head-to-head.

5. **RETURN:** Tomorrow night, if the free mock and the at-bar answers actually teach me how to derive the numbers. I'd come back to retake it in ~10 days to see whether capacity estimation moved before the onsite. If they don't teach it, never.

6. **LOVE:** Somewhat disappointed. I'd go back to YouTube and Hello Interview, which are worse for inference-specific stuff but which I already half-trust.

7. **PAY:** Maybe the $89, or more likely $39 for one month, with my own money. First, the free mock has to show me it teaches capacity estimation step by step instead of just grading me down on it again. If the partial report just says "estimation: below bar" with no walkthrough, no. And I need to understand why $89 beats $39 before I pay either.

8. **DEALBREAKER:** "22nd percentile among engineers targeting frontier-lab loops." Among how many people? This site has no landing page and launched who knows when. That number feels made up, and it makes me trust the rest of the score less.

9. **TELL A FRIEND:** "12 quick AI-infra system design questions that tell you exactly where you're weak. The free at-bar answers are the useful part, ignore the share stuff."
