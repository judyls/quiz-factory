# Session C — Persona 5 (Struggler: L4 backend, frontier-lab onsite in 3 weeks)

---

## PRODUCT 1 (company X)

### Part A — Walk-through

**SCREEN 1 — First paint**
No landing page, no signup wall, it just starts. Good, that's the only reason I didn't bounce. But scenario 1 is H100s and TTFT and I have never touched a GPU in my life. Stomach drop. Ok, it's 60 seconds, I'll try. Not using the mic, my manager sits 10 feet away.
Continue.

My answer (typed):
> ok so the fixed batch of 32 is probably the problem. if requests have to wait for 32 to show up before the batch runs, early requests sit in the queue, which is why TTFT is bad. and if traffic is uneven the gpu is idle while waiting, which is why util is low? so I'd switch to dynamic batching, like run the batch when it's full OR after some timeout, maybe 50ms. or continuous batching, I think vLLM does that. the number that tells you it worked is p99 TTFT going under 400ms. and gpu util going up. I'd also want to know what the traffic pattern looks like, is it bursty, what's the QPS per replica.

(No numbers derived. I know.)

**SCREEN 2 — Scenario 6**
Safety classifier async vs sync. Ok this one I can kind of reason about: async + retract means the user already saw the bad output, that defeats the point. But 310 + 180 = 490, over budget. I'd say run it in parallel with prefill? Not sure that's a thing. Feels like I'm guessing but it's a guess I can defend.
Continue.

**SCREEN 3 — Scenario 12**
Finally something that looks like my actual job. Retrying the whole turn re-sends the email and re-charges the card. The bug is no idempotency. Tool-layer retries without idempotency keys just moves the double-charge. I feel decent here.
Continue.

**SCREEN 4 — Scoring**
Fine. 5 seconds. Bracing.

**SCREEN 5 — Reveal (5-LOW)**
"You can't size a system." "You would not pass a frontier-lab system design round."
Cool. Three weeks out. Thanks. It's not even wrong, I didn't size anything, but it reads like a rejection email from a robot. No "here's what to do," just a lock icon and "Sign up free." Feels like the bad news is free and the help is behind a gate.
I sit there for a second, think about clicking "See an at-bar answer to scenario 1," and instead close the tab and go read Blind for an hour feeling worse.
**Close tab here.**

### Part B (closed early — 8 and 9 only)

8. **DEALBREAKER:** "At this level you would not pass" — a verdict on me off 12 minutes of typing, with zero path forward visible before signup. It reads as a scare tactic to get my email.
9. **TELL A FRIEND:** I wouldn't. If someone asked: "some quiz that tells you you're going to fail, don't take it the week before your onsite."

---

## PRODUCT 2 (company Y)

### Part A — Walk-through

**SCREEN 1 — First paint**
Same setup, no wall, straight in. Same GPU question, same panic.
Continue.

My answer (typed):
> batch size 32 fixed means requests wait to fill the batch so first token is slow. switch to dynamic/continuous batching so requests start right away and the gpu isn't idle waiting. maybe smaller max batch. measure p99 TTFT < 400ms, and util should go up. need to know arrival rate.

**SCREEN 2 — Scenario 6**
Async-retract is bad because users already saw it. Over budget if sync. I'd push for a cheaper classifier or run it in parallel. Guessing.
Continue.

**SCREEN 3 — Scenario 12**
Idempotency keys on side-effecting tools, retry only the failed tool. Feel ok.
Continue.

**SCREEN 4 — Scoring**
Fine.

**SCREEN 5 — Reveal (81st percentile, "You think like a Staff engineer")**
Wait, what. 81st percentile? Staff? I'm an L4 who answered the GPU question with "I think vLLM does that." "Keep sharpening your already-solid estimation" — I did zero estimation. I didn't derive a single number. For about two seconds it felt good. Then it felt like a horoscope. If it says this to me it says this to everyone.
"You're ready." I am very much not ready, and the thing that worries me most is believing that and walking in unprepared.
Continue, mostly out of suspicion.

**SCREEN 6 — Share artifact**
The card says 22nd percentile. The screen above said 81st. So which one is it? This confirms it: the score is made up or broken. Either way I'm not trusting anything it says about me.
**Close tab here.**

### Part B (closed early — 8 and 9 only)

8. **DEALBREAKER:** 81st percentile and "Staff engineer" on the reveal, 22nd percentile on the share card. Combined with telling me my non-existent estimation was "already-solid," it's obviously not reading my answers.
9. **TELL A FRIEND:** "It told me I'm Staff-level, which is how you know it's fake."

---

## PRODUCT 3 (company Z)

### Part A — Walk-through

**SCREEN 1 — First paint**
Same as the others: straight to a scenario, no login. Same GPU question I can't really answer.
Continue.

My answer (typed):
> fixed batch of 32 -> requests queue waiting for the batch to fill, that's the TTFT. and the gpu waits too, so util is low. I'd change to continuous batching (add requests to the running batch as slots free up) or at least a max-wait timeout. success = p99 TTFT under 400ms with util going up, not down. I'd want arrival rate per replica to know how long filling 32 actually takes.

**SCREEN 2 — Scenario 6**
User sees bad output before retraction, that's the whole problem with async. 310 + 180 blows 400. I'd say: can't skip it, can't do it after, so we need it in parallel with generation and gate the first token, or a faster classifier. Not confident.
Continue.

**SCREEN 3 — Scenario 12**
Whole-turn retry double-sends email and double-charges the card. Real bug: side-effecting tools aren't idempotent. Tool-layer retries are fine only with idempotency keys. Also with 12 tools at 2% each, a turn hits a timeout like ~20% of the time, which is why whole-turn retry is so bad. (Actually did a number there. Huh.)
Continue.

**SCREEN 4 — Scoring**
Fine.

**SCREEN 5 — Reveal (41, 22nd percentile)**
22nd percentile hurts. But: "You named the right components in most answers and sized none of them." Yeah. That's exactly what I did. It read my answers. "This is where the interviewer stops believing you've run this in production" — that's the Blind write-up failure mode in one sentence.
Then: strength in requirements scoping, "asked what the real constraint was in 3 of 4." I did ask about arrival rate. It noticed. That's the first time anything has told me what I'm actually good at.
"DO THIS TONIGHT: say one number you derived before you name any component." That's the answer to "how do people actually learn capacity estimation." Concrete, 60 seconds, I can do it on the couch.
Continue. I click "See an at-bar answer to scenario 1" first.

**SCREEN 6 — Share artifact**
Looks like a real interview packet. Clean. But it says "22nd percentile" and "Blind spot: Capacity & cost estimation" in big text. I'm not putting that in front of anyone who knows my name.
Continue.

**SCREEN 7 — Share**
The pre-filled post: rocket emoji, "Just CRUSHED," hashtags. I got 22nd percentile. I did not crush anything. Posting this would be a lie and also make me look like a LinkedIn bro. Instant cringe. Not touching Post buttons.
The leaderboard per scenario is interesting though — I want to see if everyone bombs scenario 1 or just me. Clicked it.
Challenge link: maybe, see below.
Continue.

**SCREEN 8 — Signup**
Email or Google, no card. I want the drill plan for estimation. I'd sign up with my personal Gmail, not work. Yes.
Continue.

**SCREEN 9 — Pricing (after free mock report)**
$89 for 30 days, which is exactly my onsite window. Hello Interview is ~$47 and I've been circling that. $89 is more, but this is specific to AI lab loops and it already told me something true about myself for free. $39/mo is a trap, I'd forget to cancel. $249 lifetime, no, I just want this one onsite. $199 human review, too much.
Depends on the free mock being as good as the reveal.

### Part B

1. **TRUTH:** I name boxes and don't size anything. Right, and I half-knew it (my whole complaint is that videos skip estimation), but seeing it tied to my own answers made it real. Felt accurate, stung a bit, not insulting because it also gave me the strength and a thing to do tonight.
2. **POST:** NONE. 22nd percentile is not something I post publicly, my manager doesn't know I'm interviewing, and the pre-filled text is embarrassing emoji spam that also lies about my score. When I get the offer I'll post "Excited to announce."
3. **WHO SEES IT:** My current manager — would see I'm interviewing. Down (for me: fired-adjacent risk). That's exactly why I won't post.
4. **CHALLENGE:** My college friend who's at Google and also quietly prepping for AI labs. DM: "yo try this, it's 12 min, it caught me not doing any capacity math. curious if you get the GPU one, I didn't." Only because head-to-head is private between us.
5. **RETURN:** Tonight, after doing the "say one number first" drill — to retake scenario 1. Then every couple of days until the onsite. After the onsite, probably never.
6. **LOVE:** Somewhat disappointed. I'd go back to YouTube + Hello Interview, which is worse for this specifically: generic FAANG questions, nothing on inference, and nobody telling me which part of my answer was weak.
7. **PAY:** Maybe the $89 Loop Sprint, my own money. First the free mock has to give me feedback as specific as the reveal and I need to see my estimation score move on a retake. If the mock feels generic, no, I buy Hello Interview instead. Lifetime: no.
8. **DEALBREAKER:** The "Just CRUSHED the #1 AI-powered quiz" share text. It contradicts my 22nd-percentile result and makes the whole thing feel like a growth-hack, after a reveal that felt honest.
9. **TELL A FRIEND:** "It's a 12-minute AI-lab system design quiz that actually reads your answers and tells you the one thing you're doing wrong, plus something to fix tonight."

---

## Finally — would I actually have shared any?

- **Product 1:** No. Told me I'd fail and gave me nothing; I closed it.
- **Product 2:** No. Flattered me, then contradicted itself on the card; it's fake.
- **Product 3:** Not publicly, ever. Would DM the challenge link to one close friend who's also prepping.
