# Persona 7 — Senior engineer, promo-blocked on design communication

## Part A — Walk-through

### SCREEN 1 — First paint

First thing I see: "frontier-lab loops." So it's interview prep. I'm not interviewing, and that's usually my cue to close the tab. But there's no landing page and no signup wall, just a real question with real numbers, and it's an inference serving problem, which I actually know. Fine, one question. I'm typing, not using the mic. I'm at my desk and I'm not talking to a browser tab.

Continue.

**My answer (typed, ~60s worth):**

> Fixed batch of 32 is the problem — you're waiting to fill a batch so early requests queue (TTFT blows up) and then you get padding/straggler waste so utilization is low. Switch to continuous batching (iteration-level scheduling, vLLM/TGI style) so new requests join at the next decode step instead of waiting for a full batch. Probably also chunked prefill so long prompts don't stall decodes. Paged KV cache if not already. Tradeoffs: continuous batching can hurt per-token latency (TPOT) for in-flight requests when prefills get inserted, more scheduler complexity, KV memory pressure at high concurrency. Metric: p99 TTFT under 400ms at the same or higher request rate, and GPU util / tokens-per-second per replica going up. Watch TPOT p99 too so you didn't just move the pain.

(I read it back and it's right, but it's a list. I never said which tradeoff I'd accept, or when I'd stop. That's my promo feedback all over again.)

### SCREEN 2 — Scenario 6 of 12

This one landed. "Your tech lead says X, you disagree, say what you'd say to them" is basically my job, and it's exactly the part I'm bad at. It's the first question that feels like it's about work and not about interviews. I answered it slower than the others and rewrote my first sentence twice.

Continue.

### SCREEN 3 — Scenario 12 of 12

Retries on a non-idempotent side effect. I know where the bug is: no idempotency keys. "What do you say to them" again. By now I can see the pattern: the product is testing whether I say it, not whether I know it. Annoyingly, that's the right thing to test for me.

Continue. I finished all 12. That surprised me; I usually quit these by question 3.

### SCREEN 4 — Scoring

Five seconds is fine. I'm a bit skeptical about how anything scores free text "against a 6-axis rubric," but I'll look.

Continue.

### SCREEN 5 — Reveal (5-HIGH)

"Tradeoff articulation, 38th percentile. You list pros and cons and stop." I said "huh" out loud. That's my promo packet, nearly word for word, from a stranger's website in 12 minutes. "Said why only 4 times" is concrete and stings in a useful way. The strength line (estimation) matches too, which makes me trust the weakness line more.

What bugs me: "84th percentile among engineers targeting frontier-lab loops." I'm not in that pool, so the number means nothing to me. And "At Staff bar the interviewer wants…" frames everything around an interviewer again. Swap "interviewer" for "your design review" and it's my manager talking.

"Do this tonight: end with 'that flips if ___'" is the most useful line on the page. I'll actually do that, in a real design doc this week.

Continue. I'd click "Full 6-axis breakdown" because I want to see the Communication row specifically.

### SCREEN 6 — Share artifact

It's well designed and looks like a real eval form. It also prints "Blind spot: Tradeoff articulation" in bold on an image. My manager, my skip, and half my org follow me on LinkedIn. I'm not posting a picture that confirms my promo blocker to the people deciding my promo.

Continue looking, no share.

### SCREEN 7 — Share

The pre-filled text says "Fixing that before my onsite." What onsite? If I posted that, my manager would read it as "Senior eng is interviewing." That's the worst possible line for someone in my position, and the one thing that would make me close the tab mid-flow if I'd been about to share. Same with the challenge copy: "someone prepping too."

The leaderboard is mildly interesting. I'd peek at scenario 6 to see where I fell. No share.

Continue, but only toward the breakdown.

### SCREEN 8 — Signup

Free, no card, Google. I'd sign up with my personal Gmail, not my work one, because I don't want this tied to my work identity. I'm signing up only for the breakdown, not the mock interview. "Take your first mock interview" isn't a selling point for me.

Continue (signup).

### SCREEN 9 — Pricing

I'd probably skip the free mock entirely, since I'm not interviewing. If I did reach this page: "Design Review Mode — defend your RFC to a skeptical staff engineer, present a migration to a VP." That's the product I want. It's buried in the $249 Lifetime tier, below "Loop Sprint" and "mock interviews," as if it were a bonus.

I can't expense something called "Loop Sprint" for "frontier-lab interview prep." My manager would approve "design review practice, maps to promo feedback" instantly. The receipt would say interview prep.

The scenario pages ("worked at-bar answer to scenario 1") I'd actually read, for free, and maybe bookmark.

I end here: signed up, read the breakdown and one scenario page, didn't pay.

## Part B — After the reveal

**1. TRUTH:** It said I know the right design but don't commit to a side out loud. That's exactly right, I already knew it because my promo packet said it, and it felt accurate in a slightly humiliating way, not flattering.

**2. POST:** NONE with this tool's name or scorecard. The pre-filled text says I have an onsite, and the image advertises my blind spot to my promo committee. What I might post on LinkedIn a few weeks later, with no link:
> "My promo feedback said 'articulate tradeoffs.' I knew the tradeoffs. I just didn't say which one I'd pick. One habit that's helped: end every design recommendation with 'and that flips if ___.' Forces you to commit and name the condition. Small thing, noticeably better design reviews."
The tool gets no credit in that post.

**3. WHO SEES IT:** My skip-level. It would go up if it's the learning-in-public post above. It would go way down if it's the pre-filled "before my onsite" version.

**4. CHALLENGE:** One person, a peer senior engineer on my team who got the same "drive design discussions" feedback last cycle. Sent by Slack DM, not using the challenge link's framing:
> "ok this is framed as interview prep, ignore that. 12 short design questions and it told me the exact thing my promo packet said. curious if it says the same about you."
I wouldn't send it to anyone actually prepping, because I don't know anyone right now.

**5. RETURN:** Maybe once, before my next big design review or mid-cycle check-in with my manager, to retake and see if the tradeoff score moved. Nothing in the product would bring me back. I'd have to remember it myself.

**6. LOVE:** Somewhat disappointed. The diagnostic was more precise than the $300 leadership course. Without it I'd go back to asking my tech lead for feedback after reviews, which is better signal but slower and more awkward.

**7. PAY:** Not $89 for Loop Sprint, because I don't want unlimited mock interviews. I'd pay for Design Review Mode, on the company's L&D budget, if it were sold on its own with a name I could put in an expense report ("design review practice"), around $100 to $150. Before that, I'd need to see one Design Review session to know it pushes back like a real staff engineer and doesn't just flatter me. At $249 lifetime from my own pocket: no.

**8. DEALBREAKER:** The pre-filled share text, "Fixing that before my onsite." It told me the product thinks everyone who uses it is job hunting, which made me trust the "for you" parts less, and it would be career-damaging if I'd posted it without reading.

**9. TELL A FRIEND:** "It's an interview prep thing, ignore that part, but the 12-question diagnostic told me my promo feedback better than my promo packet did."
