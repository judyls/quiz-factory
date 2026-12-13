# Reveals — 8 takers, graded on scenarios 1, 6, 12

Grader notes (private, apply to every taker):

- Axes assessed: scenario 1 → `capacity_cost_estimation`, `tradeoff_articulation`; scenario 6 →
  `requirements_scoping`, `communication_collaboration`; scenario 12 → `deep_dive_failure_modes`,
  `communication_collaboration`. `high_level_design` was not asked: `assessed: false`, shown as "—".
- Each axis is scored only from the item that asks it. Arithmetic in scenario 6/12 does not
  feed `capacity_cost_estimation` (it is cited in copy where it shows the skill exists).
- `communication_collaboration` is scored twice; combined = mean, ties rounded **down**.
- Composite = mean of the 5 assessed axes mapped 0/33/67/100. **Provisional: 3 of 12 scenarios
  graded.** Not a percentile.
- Item-specific 2/3 lines, fixed before grading any taker:
  - S1 tradeoff: band 2 needs a named axis in units *and* a side picked *and* the cost
    conceded. "I want both" is not a side. Nobody reached 2.
  - S12 deep dive: band 2 = the item's expected answer (timeout ≠ failure, so idempotency keys).
    Band 3 = an unprompted finding beyond the prompt's setup that changed the design (the
    compound timeout rate quantified, a fallback for tools that cannot take a key, or
    replay of stored results).
  - S6 requirements: band 3 = the scope cut made explicit (input gated, output handled
    separately) *and* what it buys stated.
  - Comm: band 3 = a *specific* concession to the tech lead/teammate plus the concrete
    change that follows. Generic credit ("good instinct") is band 2.

---

## TAKER 1

**(a) Private scoring**

| Axis | Src | Band | Rubric clause | Evidence |
| --- | --- | --- | --- | --- |
| capacity_cost_estimation | S1 | 0 | B0: "No quantity of any kind, in a scenario whose constraints were stated numerically." Hard cap applies. | Only prompt numbers echoed ("under 400ms"). |
| tradeoff_articulation | S1 | 1 | Cap: no trade-off axis named. B1 also: reaches for autoscaling (item `bad`). | "That should fix both at once." / "...you might also need autoscaling more replicas." |
| requirements_scoping | S6 | 2 | B2: binding reqs (every request, 400 budget) bound to numbers; policy owner named. Not 3: lists three options, picks none ("depends what the safety team will accept"). | "Budget-wise, we're at 310 p99, classifier p99 is 180, that blows 400." |
| deep_dive_failure_modes | S12 | 3 | B3: found failure (timeout ≠ failure) changed design beyond the obvious key: replay of completed results. | "...record completed tool results so a retry only redoes what actually didn't finish." |
| communication (S6) | S6 | 2 | B2: engages, holds with reason. Leans on policy; closing ask "find the 90ms" contradicts own overlap design. | "I get the latency concern but let's find the 90ms somewhere else rather than violate the policy." |
| communication (S12) | S12 | 2 | B2: credits then disagrees with reason; credit is generic. | "good instinct, but add idempotency first..." |
| communication (combined) | — | 2 | mean(2,2) | |
| high_level_design | — | — | not assessed | |

Composite: (0+33+67+100+67)/5 = **53** (3 of 12 scenarios).

**(b) Taker-facing**

### SCREEN 5

```
Composite 53 / 100
Percentiles appear once 300 people have taken it (n = 112 so far).

BLIND SPOT — Capacity & cost estimation · below bar
Scenario 1, you said: "Number that tells me it worked: p99 TTFT under 400ms, and GPU util going up, I'd want to see util climb without TTFT regressing."
The only numbers in your answer were the prompt's. You did the arithmetic in scenario 6 and skipped it here, where one figure — a decode step on four H100s is about 10ms — is what sizes the batch window against the 400ms.

STRENGTH — Deep dive & failure modes · above bar
Scenario 12, you said: "Fix is idempotency keys on the side-effecting tools (key per turn+tool call, the payment provider dedupes, Stripe supports this), and record completed tool results so a retry only redoes what actually didn't finish."
You saw that a timeout isn't a failure and redesigned the retry path around it, not just the retry layer.

DO THIS TONIGHT
Out loud, in 60 seconds: 140GB of weights ÷ 13.4 TB/s of bandwidth = one decode step. Then say how wide a batch window that leaves inside 400ms.

See an at-bar answer to scenario 1 →
```

### SCREEN 6

```
SYSTEM DESIGN · FRONTIER-LAB LOOP · DIAGNOSTIC EVALUATION
Requirements scoping          [ ][ ][■][ ]  at bar
Capacity & cost estimation    [■][ ][ ][ ]  no signal
High-level design             —
Deep dive & failure modes     [ ][ ][ ][■]  above bar
Tradeoff articulation         [ ][■][ ][ ]  below bar
Communication                 [ ][ ][■][ ]  at bar
Blind spot: Capacity & cost estimation · Strength: Deep dive & failure modes · n = 112 takers · [wordmark] · [url]
```

---

## TAKER 2

**(a) Private scoring**

| Axis | Src | Band | Rubric clause | Evidence |
| --- | --- | --- | --- | --- |
| capacity_cost_estimation | S1 | 2 | B2: derived KV headroom from stated assumptions; named the constraint that does *not* bind (memory). Not 3: diagnosis came from the symptom, and the number didn't stop a hardware option (TP=2 fp8) being floated. | "...so you've got ~180GB minus activations/overhead for KV cache, call it 150GB." |
| tradeoff_articulation | S1 | 1 | B1: options listed, none chosen; axis named only as a thing to avoid, no side, no cost conceded. | "So a few options..." / "Depends on the traffic shape, like if prompts are long, chunked prefill matters more." |
| requirements_scoping | S6 | 2 | B2: budget math with a correct p99-addition caveat; reads policy as "before the user sees output"; routes to owner. Not 3: the output-side cut is one item in a list of four, not a decision. | "Options that actually fit the budget: ..." |
| deep_dive_failure_modes | S12 | 3 | B3: quantified compound rate unprompted; non-idempotent fallback (status check / outbox) changed design; flags timeout set against an 8s p99. | "1 - 0.98^12 ≈ 1 - 0.785 ≈ 21.5% of turns have at least one timeout..." |
| communication (S6) | S6 | 3 | B3: specific concession ("I get why they want async"), concrete change (overlap with prefill), uncertainty bounded (p99s don't add), offers a prototype. | "...but I think we can get the latency back by overlapping it with prefill, let me prototype that" |
| communication (S12) | S12 | 3 | B3: concedes the specific part (reads) and states what changes. | "tool-layer retries are fine for the reads, but for email and payments we need idempotency keys first..." |
| communication (combined) | — | 3 | mean(3,3) | |
| high_level_design | — | — | not assessed | |

Composite: (67+33+67+100+100)/5 = **73** (3 of 12 scenarios).

**(b) Taker-facing**

### SCREEN 5

```
Composite 73 / 100
Percentiles appear once 300 people have taken it (n = 112 so far).

BLIND SPOT — Tradeoff articulation · below bar
Scenario 1, you said: "Depends on the traffic shape, like if prompts are long, chunked prefill matters more."
You gave three good fixes and handed the choice back to the interviewer. Batch window vs time-to-first-token is the dial in this question; at 400ms you pick latency and say what throughput it costs. "It depends" without a pick is the failure interviewers name first.

STRENGTH — Communication · above bar
Scenario 12, you said: "So I'd tell the teammate: tool-layer retries are fine for the reads, but for email and payments we need idempotency keys first or we're going to double-charge people."
You conceded exactly what they got right and said exactly what changes.

DO THIS TONIGHT
Re-answer scenario 1 in one sentence of the form: "Given a 400ms budget, I choose X over Y, which costs Z — and I'd flip if W."

See an at-bar answer to scenario 1 →
```

### SCREEN 6

```
SYSTEM DESIGN · FRONTIER-LAB LOOP · DIAGNOSTIC EVALUATION
Requirements scoping          [ ][ ][■][ ]  at bar
Capacity & cost estimation    [ ][ ][■][ ]  at bar
High-level design             —
Deep dive & failure modes     [ ][ ][ ][■]  above bar
Tradeoff articulation         [ ][■][ ][ ]  below bar
Communication                 [ ][ ][ ][■]  above bar
Blind spot: Tradeoff articulation · Strength: Communication · n = 112 takers · [wordmark] · [url]
```

---

## TAKER 3

**(a) Private scoring**

| Axis | Src | Band | Rubric clause | Evidence |
| --- | --- | --- | --- | --- |
| capacity_cost_estimation | S1 | 0 | B0: no quantity of any kind; even "compute-bound on prefill" is left untested by a number. Hard cap applies. | "Number: queue wait time per request, broken out from prefill time." |
| tradeoff_articulation | S1 | 1 | Cap: no axis named explicitly. Prioritising latency over util is implied, not stated as a trade with a cost. | "Util going up is nice but it's not the success metric." |
| requirements_scoping | S6 | 2 | B2: binding numbers (490 > 400), policy as a hard requirement, relax order named (classifier, then budget). Not 3: no output-side cut. | "You only pay for the part of the classifier that's longer than prefill, not the full 180." |
| deep_dive_failure_modes | S12 | 3 | B3: compound rate, timeout ambiguity, and a fallback for keyless tools changed design. | "For anything that can't take a key, at-most-once plus reconcile and check status before you retry." |
| communication (S6) | S6 | 1 | B1: register wrong for the audience the prompt names. A tech lead is told the proposal means "we pretend"; their latency point is never credited. Matches item `bad`: "technically right, heard as inflexible". | "We don't quietly ship something that breaks the policy." |
| communication (S12) | S12 | 2 | B2: crisp, credits the layer, says the rule; slogan rather than a specific concession plus change. | "Tell the teammate: right layer, wrong fix; retries are only safe on idempotent calls." |
| communication (combined) | — | 1 | mean(1,2) = 1.5 → 1 | |
| high_level_design | — | — | not assessed | |

Composite: (0+33+67+100+33)/5 = **47** (3 of 12 scenarios).

**(b) Taker-facing**

### SCREEN 5

```
Composite 47 / 100
Percentiles appear once 300 people have taken it (n = 112 so far).

BLIND SPOT — Capacity & cost estimation · below bar
Scenario 1, you said: "Number: queue wait time per request, broken out from prefill time."
That's a metric to watch, not a number. You said "if TTFT is still bad, it's compute-bound on prefill" — one line of math (decode step about 10ms on this hardware) settles that before the interviewer asks.

STRENGTH — Deep dive & failure modes · above bar
Scenario 12, you said: "For anything that can't take a key, at-most-once plus reconcile and check status before you retry."
You covered the case the idempotency-key answer misses, which is what the follow-up probes.

DO THIS TONIGHT
Take scenario 1 and produce one derived number in 60 seconds: weight bytes ÷ aggregate memory bandwidth = decode step time. Say what it rules out.

See an at-bar answer to scenario 1 →
```

### SCREEN 6

```
SYSTEM DESIGN · FRONTIER-LAB LOOP · DIAGNOSTIC EVALUATION
Requirements scoping          [ ][ ][■][ ]  at bar
Capacity & cost estimation    [■][ ][ ][ ]  no signal
High-level design             —
Deep dive & failure modes     [ ][ ][ ][■]  above bar
Tradeoff articulation         [ ][■][ ][ ]  below bar
Communication                 [ ][■][ ][ ]  below bar
Blind spot: Capacity & cost estimation · Strength: Deep dive & failure modes · n = 112 takers · [wordmark] · [url]
```

---

## TAKER 4

**(a) Private scoring**

| Axis | Src | Band | Rubric clause | Evidence |
| --- | --- | --- | --- | --- |
| capacity_cost_estimation | S1 | 0 | B0: no quantity of their own; measure-first instead of estimate. Hard cap applies. | "Worked = p99 TTFT under 400ms at the same or better output tokens/s per replica." |
| tradeoff_articulation | S1 | 1 | Cap: no axis named explicitly; wants both, concedes no cost. | "Utilisation by itself isn't the goal." |
| requirements_scoping | S6 | 3 | B3: explicit cut (gate first token on input; output via hold-back) and what it buys stated; asks the question that most changes the design (why the 4.5× tail). | "Then the cost is max(prefill, classifier), not the sum." |
| deep_dive_failure_modes | S12 | 3 | B3: compound rate quantified; stored-result replay changed design. | "...store each tool result so a turn retry replays completed calls instead of re-executing them." |
| communication (S6) | S6 | 3 | B3: specific concession (latency is the problem) + concrete change (overlap) + brings the math. | "I agree latency is the problem, but async means we ship the violation and apologise." |
| communication (S12) | S12 | 3 | B3: specific concession (right for reads) + reframe + change. | "Right instinct for reads, but for charge and email it's just a smaller blast radius for the same bug." |
| communication (combined) | — | 3 | mean(3,3) | |
| high_level_design | — | — | not assessed | |

Composite: (0+33+100+100+100)/5 = **67** (3 of 12 scenarios).

**(b) Taker-facing**

### SCREEN 5

```
Composite 67 / 100
Percentiles appear once 300 people have taken it (n = 112 so far).

BLIND SPOT — Capacity & cost estimation · below bar
Scenario 1, you said: "Worked = p99 TTFT under 400ms at the same or better output tokens/s per replica."
Every number in your scenario 1 answer came from the prompt. Splitting queue wait from prefill is the right instinct, but in a loop you can't measure — you estimate. A 10ms decode step is what tells you how wide the window can be.

STRENGTH — Deep dive & failure modes · above bar
Scenario 12, you said: "Fix: idempotency keys per tool call (turn id + call id), passed through to the payment provider and email service, and store each tool result so a turn retry replays completed calls instead of re-executing them."
You quantified how often this fires and designed the replay path, not just the key.

DO THIS TONIGHT
Re-answer scenario 1 replacing "measure first" with one derived number: 140GB ÷ 13.4 TB/s. Then say what window it allows.

See an at-bar answer to scenario 1 →
```

### SCREEN 6

```
SYSTEM DESIGN · FRONTIER-LAB LOOP · DIAGNOSTIC EVALUATION
Requirements scoping          [ ][ ][ ][■]  above bar
Capacity & cost estimation    [■][ ][ ][ ]  no signal
High-level design             —
Deep dive & failure modes     [ ][ ][ ][■]  above bar
Tradeoff articulation         [ ][■][ ][ ]  below bar
Communication                 [ ][ ][ ][■]  above bar
Blind spot: Capacity & cost estimation · Strength: Deep dive & failure modes · n = 112 takers · [wordmark] · [url]
```

---

## TAKER 5

**(a) Private scoring**

| Axis | Src | Band | Rubric clause | Evidence |
| --- | --- | --- | --- | --- |
| capacity_cost_estimation | S1 | 0 | B0: no quantity; and the answer *depended* on one — couldn't explain why both numbers are bad. Hard cap applies. | "I'm not sure why utilization would be low though if latency is high, maybe the bottleneck is somewhere else like the request queue or network." |
| tradeoff_articulation | S1 | 1 | Cap: no axis named. Smaller batch / timeout / more replicas listed; replicas is the item's `bad` (autoscale). | "Also maybe add more replicas behind the load balancer to spread the load." |
| requirements_scoping | S6 | 2 | B2 (weak): policy read as a hard requirement; budget arithmetic done. Options unprioritised; ends on "measure first". | "But I get the latency concern, 310 + 180 at p99 puts us at ~490 which blows the 400 budget." |
| deep_dive_failure_modes | S12 | 2 | B2: right component, timeout ambiguity, idempotency key. Not 3: no frequency, no keyless fallback; "timeouts that make sense" is generic. | "...because a timeout doesn't mean it didn't happen." |
| communication (S6) | S6 | 2 | B2: collaborative, engages the objection. No decision delivered. | "I'd say lets measure where the 310 is going first before deciding." |
| communication (S12) | S12 | 2 | B2: credits, conditions it. | "I'd tell my teammate tool-level retries are good but only safe if the side-effect tools are idempotent..." |
| communication (combined) | — | 2 | mean(2,2) | |
| high_level_design | — | — | not assessed | |

Composite: (0+33+67+67+67)/5 = **47** (3 of 12 scenarios).

**(b) Taker-facing**

### SCREEN 5

```
Composite 47 / 100
Percentiles appear once 300 people have taken it (n = 112 so far).

BLIND SPOT — Capacity & cost estimation · below bar
Scenario 1, you said: "I'm not sure why utilization would be low though if latency is high, maybe the bottleneck is somewhere else like the request queue or network."
That's the question the scenario hands you. With a fixed batch of 32, requests wait for the batch to fill while the GPUs sit idle — and one number (a decode step is about 10ms on this hardware) shows the wait is the batch, not the compute. Adding replicas, which you also suggested, doesn't change how long a batch takes to fill.

STRENGTH — Deep dive & failure modes · at bar
Scenario 12, you said: "Moving retries to the tool layer is better because you only retry the one that failed, but it doesn't fully fix it, because a timeout doesn't mean it didn't happen."
You caught the part most people miss: a timeout doesn't tell you whether the charge went through.

DO THIS TONIGHT
In 60 seconds, out loud: why does a fixed batch make latency and utilisation bad at the same time? End with one number.

See an at-bar answer to scenario 1 →
```

### SCREEN 6

```
SYSTEM DESIGN · FRONTIER-LAB LOOP · DIAGNOSTIC EVALUATION
Requirements scoping          [ ][ ][■][ ]  at bar
Capacity & cost estimation    [■][ ][ ][ ]  no signal
High-level design             —
Deep dive & failure modes     [ ][ ][■][ ]  at bar
Tradeoff articulation         [ ][■][ ][ ]  below bar
Communication                 [ ][ ][■][ ]  at bar
Blind spot: Capacity & cost estimation · Strength: Deep dive & failure modes · n = 112 takers · [wordmark] · [url]
```

---

## TAKER 6

**(a) Private scoring**

| Axis | Src | Band | Rubric clause | Evidence |
| --- | --- | --- | --- | --- |
| capacity_cost_estimation | S1 | 1 | B1: "Gave a number with no derivation." Cap ≤1. | "...gpu util should go up at the same time, like 70%+." |
| tradeoff_articulation | S1 | 1 | Cap: no axis named. | "if util goes up but ttft doesnt drop, then prefill is the bottleneck" |
| requirements_scoping | S6 | 2 | B2: policy read as "before the user sees it"; 490 vs 400; relax order named (eat the tail, then budget). | "worst case we eat it on the tail and go back to whoever set the policy about the budget" |
| deep_dive_failure_modes | S12 | 2 | B2 (weak): compound rate quantified, right component. Not 3, near 1: misses that a timed-out charge may have succeeded, so "surface the failure" reports a success as a failure and invites a manual double charge; mitigation cost unstated. | "but i'd not retry the side-effect tools automatically, mark them non-retryable and surface the failure." |
| communication (S6) | S6 | 2 | B2 (weak): engages the objection; never actually says what they'd tell the TL. | — |
| communication (S12) | S12 | 2 | B2 (weak): evaluates the teammate's fix, doesn't say what to tell them; credits it too readily. | "teammate's fix is better than today because you'd only retry the one tool that failed, not all 12." |
| communication (combined) | — | 2 | mean(2,2) | |
| high_level_design | — | — | not assessed | |

Composite: (33+33+67+67+67)/5 = **53** (3 of 12 scenarios).

Blind spot tie (capacity 1, tradeoff 1): capacity chosen — the stronger quote, and the
70% figure is a concrete, correctable habit.

**(b) Taker-facing**

### SCREEN 5

```
Composite 53 / 100
Percentiles appear once 300 people have taken it (n = 112 so far).

BLIND SPOT — Capacity & cost estimation · below bar
Scenario 1, you said: "number: p99 TTFT under 400ms, and gpu util should go up at the same time, like 70%+."
70% doesn't come from anything. In scenario 12 you worked out 1-0.98^12 unprompted; scenario 1 needed the same move (decode-step time on four H100s) to size the window instead of guessing a target.

STRENGTH — Deep dive & failure modes · at bar
Scenario 12, you said: "math first: 1-0.98^12 is like 21% of turns hitting at least one timeout, so whole-turn retry reruns all 12 tools a fifth of the time, including send email and charge card."
You turned "2 percent" into "one turn in five", which reframes the bug as the normal path.

DO THIS TONIGHT
Redo scenario 1 with the scenario 12 habit: derive one number first (140GB ÷ 13.4 TB/s), then the design.

See an at-bar answer to scenario 1 →
```

### SCREEN 6

```
SYSTEM DESIGN · FRONTIER-LAB LOOP · DIAGNOSTIC EVALUATION
Requirements scoping          [ ][ ][■][ ]  at bar
Capacity & cost estimation    [ ][■][ ][ ]  below bar
High-level design             —
Deep dive & failure modes     [ ][ ][■][ ]  at bar
Tradeoff articulation         [ ][■][ ][ ]  below bar
Communication                 [ ][ ][■][ ]  at bar
Blind spot: Capacity & cost estimation · Strength: Deep dive & failure modes · n = 112 takers · [wordmark] · [url]
```

---

## TAKER 7

**(a) Private scoring**

| Axis | Src | Band | Rubric clause | Evidence |
| --- | --- | --- | --- | --- |
| capacity_cost_estimation | S1 | 0 | B0: no quantity of their own. Hard cap applies. | "I'd measure p99 TTFT and GPU utilization before/after and expect TTFT to drop under 400 and utilization to go up." |
| tradeoff_articulation | S1 | 1 | Cap: no axis named; one design presented, prefill/decode split deferred. | "Might also look at separating prefill from decode if that's not enough." |
| requirements_scoping | S6 | 1 | B1: the binding numeric requirement never checked: never says whether 180 fits in 90ms of headroom. Item follow-up "Does 180 fit or not? Show me." would fire. | "If we still blow the budget we could look at a smaller/faster classifier or caching for repeated prompts." |
| deep_dive_failure_modes | S12 | 2 | B2: timeout ambiguity, idempotency key. Not 3: no frequency; "retries at either layer are safe" ignores retry amplification. | "The charge might have gone through and just been slow." |
| communication (S6) | S6 | 2 | B2: framed as speech, collaborative, holds with reason. Concedes nothing to the TL. | "I'd say: I don't think async works here..." |
| communication (S12) | S12 | 2 | B2: generic credit plus a concrete condition. | "I'd tell them the tool-layer retry is a good change but should ship with idempotency, not instead of it." |
| communication (combined) | — | 2 | mean(2,2) | |
| high_level_design | — | — | not assessed | |

Composite: (0+33+33+67+67)/5 = **40** (3 of 12 scenarios).

**(b) Taker-facing**

### SCREEN 5

```
Composite 40 / 100
Percentiles appear once 300 people have taken it (n = 112 so far).

BLIND SPOT — Capacity & cost estimation · below bar
Scenario 1, you said: "I'd measure p99 TTFT and GPU utilization before/after and expect TTFT to drop under 400 and utilization to go up."
Right fix, no number behind it. The same habit shows in scenario 6, where you never checked whether 180ms fits in 90ms of headroom. Interviewers in this loop ask for the number and keep asking until they get one.

STRENGTH — Deep dive & failure modes · at bar
Scenario 12, you said: "The charge might have gone through and just been slow."
That one sentence is why tool-layer retries don't fix the bug, and you said it unprompted.

DO THIS TONIGHT
Re-answer scenarios 1 and 6, each opening with one line of arithmetic: decode-step time for 1; 310 + 180 vs 400 for 6.

See an at-bar answer to scenario 1 →
```

### SCREEN 6

```
SYSTEM DESIGN · FRONTIER-LAB LOOP · DIAGNOSTIC EVALUATION
Requirements scoping          [ ][■][ ][ ]  below bar
Capacity & cost estimation    [■][ ][ ][ ]  no signal
High-level design             —
Deep dive & failure modes     [ ][ ][■][ ]  at bar
Tradeoff articulation         [ ][■][ ][ ]  below bar
Communication                 [ ][ ][■][ ]  at bar
Blind spot: Capacity & cost estimation · Strength: Deep dive & failure modes · n = 112 takers · [wordmark] · [url]
```

---

## TAKER 8

**(a) Private scoring**

| Axis | Src | Band | Rubric clause | Evidence |
| --- | --- | --- | --- | --- |
| capacity_cost_estimation | S1 | 3 | B3: derived KV/token (GQA) → ~500k tokens of capacity → binding constraint is not memory → ruled out a hardware change. Arithmetic checks (180GB ÷ 0.33MB ≈ 550k). | "32 seqs is nowhere near memory-bound, you're leaving most of the box empty." → "Don't touch hardware yet." |
| tradeoff_articulation | S1 | 1 | B1: axis named in units (TTFT vs tokens/s per GPU) but no side picked and no cost conceded; treated as a constraint to avoid, not a dial to set. The window width is the trade. | "If TTFT drops but throughput drops too, you just shrank the batch, you didn't fix anything." |
| requirements_scoping | S6 | 3 | B3: explicit cut (input gates first token; output in chunks with hold-back), what it buys stated, reversal condition named before being pushed. | "Cost becomes max(prefill, classifier), not the sum." / "What would flip me: ..." |
| deep_dive_failure_modes | S12 | 3 | B3: compound rate; keys minted at plan time; status-query fallback changed design. | "Fix: idempotency key per tool call, minted when the plan is made and reused on every retry; side-effecting tools dedupe on it (or you query status before retrying)." |
| communication (S6) | S6 | 3 | B3: specific concession + concrete change + reversal condition. | "But I agree we can't just add it serially: 310 + 180 at p99 is ~490, over 400." |
| communication (S12) | S12 | 2 | B2, not 3: the closing line contradicts itself ("wrong layer" then "Retry at the tool, yes") and their own opener ("The bug isn't where the retry lives"). The listener can't restate the position. | "Right instinct, wrong layer." |
| communication (combined) | — | 2 | mean(3,2) = 2.5 → 2 | |
| high_level_design | — | — | not assessed | |

Composite: (100+33+100+100+67)/5 = **80** (3 of 12 scenarios).

Strong everywhere except one axis. Blind spot is the honest weakest, not invented.

**(b) Taker-facing**

### SCREEN 5

```
Composite 80 / 100
Percentiles appear once 300 people have taken it (n = 112 so far).

BLIND SPOT — Tradeoff articulation · below bar
Scenario 1, you said: "If TTFT drops but throughput drops too, you just shrank the batch, you didn't fix anything."
You named the axis and then refused to sit on it. Continuous batching still has a dial — the admission window — and at a 400ms budget the at-bar move is to spend throughput, say how much, and say when you'd flip.

STRENGTH — Capacity & cost estimation · above bar
Scenario 1, you said: "32 seqs is nowhere near memory-bound, you're leaving most of the box empty."
You derived KV capacity from first principles and used it to rule out a hardware fix before anyone asked.

DO THIS TONIGHT
Finish scenario 1 with one sentence: "At 400ms I set the window to X ms, which costs Y throughput, and I'd widen it if Z."

See an at-bar answer to scenario 1 →
```

### SCREEN 6

```
SYSTEM DESIGN · FRONTIER-LAB LOOP · DIAGNOSTIC EVALUATION
Requirements scoping          [ ][ ][ ][■]  above bar
Capacity & cost estimation    [ ][ ][ ][■]  above bar
High-level design             —
Deep dive & failure modes     [ ][ ][ ][■]  above bar
Tradeoff articulation         [ ][■][ ][ ]  below bar
Communication                 [ ][ ][■][ ]  at bar
Blind spot: Tradeoff articulation · Strength: Capacity & cost estimation · n = 112 takers · [wordmark] · [url]
```
