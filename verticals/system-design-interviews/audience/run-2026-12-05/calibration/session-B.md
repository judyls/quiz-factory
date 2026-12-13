# Session B — Persona 4 (staff infra engineer at an AI lab, interviewer)

---

## PRODUCT 1 (company X)

### Part A

**SCREEN 1 — First paint**
No landing page and no email gate. It starts with a real number problem, which is the right way to start. The question is good: fixed batching is the actual mistake behind both bad numbers, and you can only see that if you know how serving works. I'll answer it, mostly to find out whether the grader can tell.

My answer, typed the way I'd say it:
> Static batch of 32 is the problem. You wait to fill the batch, so TTFT is queueing. Then every sequence decodes until the longest one finishes, so GPUs sit on padding and dead slots. That's how you get high latency and low util together. Change first: continuous batching (iteration-level scheduling) plus chunked prefill so long prompts don't stall decode. Sanity check on memory: 70B at fp16 is ~140GB across 4×80GB, so ~180GB is left for KV cache and you can run a much larger effective batch. The number that tells me it worked is p99 TTFT under 400ms at equal or higher output tokens/sec per GPU. Also split TTFT into queue wait and prefill. If queue wait is still most of it, you're capacity-bound, not scheduling-bound.

Continue.

**SCREEN 2 — Scenario 6**
Good question. Async with "retract later" fails when the output is streamed to a user or triggers a tool call, because you can't retract either. The real move is to run the classifier on the input in parallel with prefill and gate the first token on it. That overlaps the 180ms instead of adding it, since prefill takes time anyway. And if you can't overlap it, policy wins, not the latency budget. Whoever wrote this has been in that meeting. Continue.

**SCREEN 3 — Scenario 12**
Best of the three. The bug is non-idempotent side effects, not where the retry lives. Moving retries to the tool layer means you charge the card twice and skip a step. You need idempotency keys per tool call and a record of completed calls in the turn, so a retry replays results instead of redoing them. Also: 12 tools at 2% timeout each means about 22% of turns hit at least one timeout. Whole-turn retry was always going to explode. Finished all 12, a little terse by the end.

**SCREEN 4 — Scoring**
Five seconds of "scoring against a 6-axis rubric." Fine. I want to know if an LLM is grading it, but I'll judge by the output.

**SCREEN 5 — Reveal (HIGH)**
84th percentile and "you said why only 4 times out of 12." Annoying, but plausibly true. I wrote in shorthand because I assumed the reader knows why. That's exactly what I ding candidates for. It's specific, it counts things, and it doesn't flatter me. "That flips if ___" is a decent drill. The percentile among "engineers targeting frontier-lab loops" is unverifiable, but at least the population is named. Continue.

**SCREEN 6 — Share artifact**
A cartoon wizard holding a GPU, "SCALE WIZARD," "dream in distributed systems." This is the grift signal. Everything up to here said "rigorous," and this says "BuzzFeed for bootcamp grads." The archetype also has nothing to do with the reveal I just read, which was about tradeoff articulation. I'm not closing the tab, but I'd never let this image near my name.

**SCREEN 7 — Share**
The pre-filled text assumes I have an onsite. I'm the one running it. "Find out their archetype!" makes it worse. The per-scenario leaderboard is actually interesting: I'd look at where people fall on scenario 12. Not posting anything here.

**SCREEN 8 — Signup**
Not clicking a locked item. I'd click "See an at-bar answer to scenario 1" instead, since that's no-login and it's the real test of whether these people know what they're doing.

**SCREEN 9 — Pricing**
Never reach it. If I did: $249 lifetime for "defend your RFC to a skeptical staff engineer" is funny when I'm the skeptical staff engineer.

### Part B

1. **TRUTH:** I under-explain my reasoning when writing fast. Accurate, mildly insulting in a useful way, and I half knew it.
2. **POST:** NONE for the card. If the scenario 12 at-bar page is solid, I'd post it on X: "decent question. most candidates I see get the retry layer wrong and never mention idempotency. 12 tools × 2% timeout ≈ 22% of turns. do the math before you pick a fix." Just the link, no score, no wizard.
3. **WHO SEES IT:** Another staff engineer on my loop, and only if it's the scenario page, which moves me slightly up as someone who spots good questions. The wizard card moves me down with everyone.
4. **CHALLENGE:** The engineer on my team I'm calibrating as a new interviewer: "take scenario 12 and tell me what you'd want to hear." It's a calibration tool, not a challenge, and the "archetype" framing would have to go.
5. **RETURN:** Maybe once, to read the other at-bar answers before writing a new interview question. Not for my own score.
6. **LOVE:** Not disappointed. I'd write my own questions, which I already do. Slightly worse for my candidates, who otherwise go back to box-drawing prep.
7. **PAY:** No. I'm not prepping. I wouldn't expense it for the team either. Nothing would change that except a version built for interviewer calibration.
8. **DEALBREAKER:** The Scale Wizard card. It undoes a rigorous diagnostic in one image.
9. **TELL A FRIEND:** "The questions are actually good, someone who's run inference wrote them. Ignore the wizard."

---

## PRODUCT 2 (company Y)

### Part A

**SCREEN 1 — First paint**
Same reaction as any good opener: real numbers and the right trap. I answered it the same way (continuous batching plus chunked prefill, confirm the KV headroom, p99 TTFT under 400ms at equal or better tokens/sec per GPU, split TTFT into queue wait and prefill). Continue.

**SCREEN 2 — Scenario 6**
Good. Overlap the input classifier with prefill and gate the first token. You can't retract streamed tokens. Continue.

**SCREEN 3 — Scenario 12**
Good. Idempotency keys, a per-turn completion record, and replay instead of redo. Continue.

**SCREEN 4 — Scoring**
Fine.

**SCREEN 5 — Reveal (HIGH)**
"You think like a Staff engineer. Your architectural instincts are strong." Thanks, I am one. This tells me nothing. "Keep sharpening your already-solid estimation" isn't a growth area, it's a compliment. "You're ready" means ready for what? This is the flattery I close tabs on. It also means the grader either didn't produce anything specific or the product chose to hide it. I'd skim to the next screen out of spite, and that's it.

**SCREEN 6 — Share artifact**
The card is actually good: an eval form, the 0–3 bar scale, six axes. It looks like what we fill out after a loop. But it says 84th percentile, blind spot Tradeoff articulation, strength Capacity & cost. The screen I just read said 81st, with estimation as the growth area. So the card and the reveal disagree on the score and on which axis is weak. Either the grading is noise or two systems don't talk to each other. Either way, I'm out. **Close tab.**

### Part B

8. **DEALBREAKER:** The reveal and the share card contradict each other (81st vs 84th, estimation as the weakness vs estimation as the strength), and the reveal is pure flattery. A "diagnostic" that says "you're ready" and can't keep its own numbers straight is a vibes generator.
9. **TELL A FRIEND:** "Good questions, a nice-looking card, and the scoring is fake. It told me I think like a Staff engineer, then contradicted itself."

---

## PRODUCT 3 (company Z)

### Part A

**SCREEN 1 — First paint**
"How good an engineer are you?" is a LinkedIn-engagement-bait header. I almost bail on that alone. Then the question underneath is the serious 70B/H100 batching one, so there's a mismatch: someone wrote a good question and someone else wrote the headline. It came from an ML infra person's thread, so I'll give it one answer. Same answer as before. Continue, grudgingly.

**SCREEN 2 — Scenario 6**
Still a good question. Still nothing to do with "how good an engineer are you." Most good engineers have never touched a safety classifier in the serving path. Continue.

**SCREEN 3 — Scenario 12**
Good question again. Finished.

**SCREEN 4 — Scoring**
Fine.

**SCREEN 5 — Reveal (HIGH)**
The content is the same specific, useful feedback as company X's ("said why 4 of 12," "that flips if ___"). But "84th percentile among all software engineers"? The quiz is 12 LLM-infra scenarios. A great iOS engineer would bomb it, and that says nothing about them. The population claim is made up. The feedback underneath is credible, and the headline number above it isn't. Continue, trusting it less.

**SCREEN 6 — Share artifact**
Nice eval-form card, but titled "SOFTWARE ENGINEER SKILL EVALUATION." Posting that is a staff engineer grading himself on a general skills test in public. That's embarrassing, the cargo-cult thing I joke about.

**SCREEN 7 — Share**
"Took a 12-question engineering skills test." No. That's what bootcamp grads post. And again it assumes I have an onsite. The leaderboard is still mildly interesting. Close tab.

### Part B

1. **TRUTH:** Same as X: I skip the "why" when I write fast. True, and I half knew it. The "84th among all software engineers" framing makes it feel like a personality quiz, though.
2. **POST:** NONE. Nothing about "how good an engineer are you" goes on my timeline unless I'm dunking on it.
3. **WHO SEES IT:** Any staff engineer peer, and it would move their opinion of me down for posting a generic skills test.
4. **CHALLENGE:** NONE.
5. **RETURN:** NEVER. If I want the questions, I'll find them somewhere that isn't pretending to rank all engineers.
6. **LOVE:** Not disappointed. Nothing to replace.
7. **PAY:** No. Not prepping, not a buyer, and this framing reads as a consumer funnel, not a serious tool.
8. **DEALBREAKER:** "84th percentile among all software engineers" from 12 LLM-serving questions. It's a fabricated population, and it makes me doubt everything else it measured.
9. **TELL A FRIEND:** "Someone stuck good inference questions behind a clickbait 'how good an engineer are you' wrapper."

---

## Finally — would I actually have shared any?

- **Product 1 (X):** Maybe the public scenario 12 at-bar page with a dry comment, if the answer holds up. Never the Scale Wizard card.
- **Product 2 (Y):** No. A flattering reveal that contradicts its own card is not something I'd put my name near.
- **Product 3 (Z):** No. "How good an engineer are you" and "percentile among all software engineers" are exactly what I make fun of.
