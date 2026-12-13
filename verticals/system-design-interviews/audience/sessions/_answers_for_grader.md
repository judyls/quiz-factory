# Answers to scenarios 1, 6, 12 — one block per taker


========== TAKER 1 ==========
## ANSWERS

**Scenario 1:**

> Fixed batch of 32 is the problem. You're waiting to fill the batch so early requests sit in queue, that's your TTFT, and then when traffic is uneven batches go out partially full or long sequences hold the batch hostage so util is low. I'd move to continuous batching (iteration-level scheduling, vLLM style) so new requests join as others finish instead of waiting for the whole batch. That should fix both at once. Number that tells me it worked: p99 TTFT under 400ms, and GPU util going up, I'd want to see util climb without TTFT regressing. Probably also watch throughput tokens/sec. Depends on the traffic shape though, if it's bursty you might also need autoscaling more replicas.

**Scenario 6:**

> Async-and-retract doesn't work for a streaming product. Once tokens are on the user's screen you can't unsend them, screenshots exist, so "retract" is basically logging that we failed. And policy says it runs on every request, async is arguably not complying with the policy, that's not our call to reinterpret. Budget-wise, we're at 310 p99, classifier p99 is 180, that blows 400. But I wouldn't do it serially anyway. Options: run the classifier on the input in parallel with prefill, since prefill takes time anyway, and only gate the first token on it. Or make the classifier cheaper/smaller, or put it on its own GPUs so it's not contending. Tradeoff is cost vs latency, depends what the safety team will accept. I'd say to the TL: I get the latency concern but let's find the 90ms somewhere else rather than violate the policy.

**Scenario 12:**

> The bug is retrying non-idempotent operations, the retry level doesn't matter. Retrying the whole turn re-runs all 12 tools, so if one tool timed out you re-send the email and re-charge the card that already succeeded. Moving retries down to the tool layer makes it smaller but doesn't fix it: a timeout doesn't mean it failed, the charge could've gone through and the response got lost, so a tool-level retry still double charges. Fix is idempotency keys on the side-effecting tools (key per turn+tool call, the payment provider dedupes, Stripe supports this), and record completed tool results so a retry only redoes what actually didn't finish. Read-only tools can just retry. Also with 12 tools at 2% each, a lot of turns hit at least one timeout, so whole-turn retry is also burning a ton of latency, p99 is already 8s. I'd tell the teammate: good instinct, but add idempotency first or we're just double-charging people faster.

========== TAKER 2 ==========
## ANSWERS

**Scenario 1:**
> ok so first sanity math — 70B in fp16 is ~140GB of weights, 4xH100 is 320GB, so you've got ~180GB minus activations/overhead for KV cache, call it 150GB. That's a lot of KV headroom, so memory probably isn't what's capping you at 32. The fact that TTFT is bad AND util is bad together says it's not a compute-bound problem, it's a scheduling problem. With a fixed batch of 32 you're either waiting for the batch to fill (queueing delay goes into TTFT) or the whole batch is held up by the longest sequence in decode, so new requests can't get prefilled until the batch drains. So a few options: (1) switch to continuous/in-flight batching (vLLM, TGI, TRT-LLM all do this) so new requests get admitted every iteration, (2) chunked prefill so a long prompt's prefill doesn't stall decode for everyone else, which matters for the p99 tail specifically, (3) could also look at whether TP=4 is right vs 2 replicas of TP=2 — for 70B you might fit on 2 GPUs in fp8 and double your replica count, which helps queueing. Also prefix caching if there's a shared system prompt. Depends on the traffic shape, like if prompts are long, chunked prefill matters more. Metric: p99 TTFT under 400ms at the same or higher request rate, and you'd want to watch GPU util / tokens/sec go up at the same time, otherwise you just traded throughput for latency. Also queue time as a separate metric so you can tell queueing from prefill.

**Scenario 6:**
> So first the math: 310 p99 + 180 p99 classifier = 490 if it's serial, which blows 400. Though p99s don't add like that, the joint p99 is probably lower, but still likely over. So I get why they want async. But "retract after the fact" means the user has already seen the content, and for streaming that's basically not retractable, screenshots exist, and policy says it runs on every request which I'd read as before the user sees output, so async probably violates the policy as written, I'd want to check with whoever owns the policy. Options that actually fit the budget: run the classifier on the input in parallel with prefill, since prefill is already eating a chunk of that 310, so the classifier is mostly hidden; or a smaller distilled classifier for the fast path and escalate to the big one only on borderline scores; or hold back the first N tokens/a short buffer and classify incrementally on output. Could also look at why the classifier p99 is 180 vs 40 p50, that's a 4.5x tail, probably batching or cold replicas on the classifier service, fixing that might just solve it. So I'd say to the TL something like "I don't think async-retract meets the policy and once tokens are streamed we can't take them back, but I think we can get the latency back by overlapping it with prefill, let me prototype that" — and maybe the distilled thing as a backup.

**Scenario 12:**
> 1 - 0.98^12 ≈ 1 - 0.785 ≈ 21.5% of turns have at least one timeout, so retrying the whole turn means ~1 in 5 turns re-runs everything, including the email and the card charge. That's the bug — the side-effecting tools aren't idempotent, and a timeout doesn't mean it failed, the charge might've gone through and you just didn't hear back. Moving retries to the tool layer is better for latency (you only retry the 1 tool, not 12, and you're not paying 8s p99 again across the whole fan-out) but it doesn't fix the duplicate charge, it just makes it per-tool instead of per-turn. You need idempotency keys on the side-effect tools (Stripe supports this natively), generated per turn+tool-call so a retry dedupes. Also could split tools into safe-to-retry (reads) vs not, and for the non-idempotent ones either check status before retrying or do something like an outbox/saga pattern. And probably the timeout itself, 8s p99, maybe the timeout is set too tight relative to p99 so you're timing out things that would've succeeded. So I'd tell the teammate: tool-layer retries are fine for the reads, but for email and payments we need idempotency keys first or we're going to double-charge people.

========== TAKER 3 ==========
## ANSWERS

**Scenario 1:**

> Fixed batch of 32 means requests sit in the queue waiting for the batch to fill (or waiting behind a batch that's still decoding), so you get high latency AND idle GPUs. Static batching is the bug. Move to continuous/in-flight batching so new requests join at the next iteration instead of waiting for the whole batch to finish. Probably chunk the prefill too so long prompts don't stall everyone. Number: queue wait time per request, broken out from prefill time. If p99 queue wait drops and TTFT goes with it, it worked. Util going up is nice but it's not the success metric. If TTFT is still bad after that, you're compute-bound on prefill and it's a capacity problem, not a batching problem.

**Scenario 6:**

> Retraction isn't a thing. Once the tokens are streamed, the user has them: screenshot, copy-paste, whatever. "Async and retract" means the policy is violated on every bad response and we pretend it isn't. Also the math doesn't work the other way either: 310 + 180 is 490, over budget. So don't run it after, run it alongside. Kick off the classifier on the input in parallel with prefill and hold the first token until it returns. You only pay for the part of the classifier that's longer than prefill, not the full 180. If that still blows p99, then we go back to whoever owns the policy and talk about a cheaper classifier or a different budget. We don't quietly ship something that breaks the policy.

**Scenario 12:**

> The bug is retrying things with side effects without idempotency. Whole-turn retry re-runs the 11 tools that succeeded, so you double-send the email and double-charge the card. And with 12 tools at 2% each, about 1 in 5 turns hits a timeout, so that's happening constantly, not rarely. Moving retries to the tool layer doesn't fix it. A timeout doesn't mean it failed. The charge may have gone through and you just didn't hear back. Retry that and you charge twice anyway. Fix: idempotency key per tool call, generated once per turn and passed down, so the downstream dedups. For anything that can't take a key, at-most-once plus reconcile and check status before you retry. Then sure, retry the reads at the tool layer, they're free. Tell the teammate: right layer, wrong fix; retries are only safe on idempotent calls.

========== TAKER 4 ==========
## ANSWERS

**Scenario 1:**
> Fixed batch of 32 is the problem on both axes. Requests sit in queue waiting for a batch slot, which is your TTFT, and slots go idle or get padded while long generations finish, which is your 45%. Switch to continuous batching (iteration-level scheduling) and add chunked prefill so one long prompt doesn't stall every decode step. Before changing anything, split TTFT into queue wait vs prefill time so you know which one you're fixing. If it's prefill on huge prompts, batching alone won't fix it. Worked = p99 TTFT under 400ms at the same or better output tokens/s per replica. Utilisation by itself isn't the goal.

**Scenario 6:**
> Async-and-retract doesn't work for streamed output. The user has already read it, and you can't un-show a token. And the policy says every request, so we'd be quietly not complying with it. The real problem is that it's sequential: 310 + 180 = 490 at p99, which blows 400. So run the input classifier in parallel with prefill and gate only the first emitted token on it. Then the cost is max(prefill, classifier), not the sum. p50 40 vs p99 180 is a huge tail, which smells like queueing on the classifier, not the model itself. Give it dedicated capacity or batch it properly before anyone talks about making it async. For output-side checks, stream with a small hold-back buffer. What I'd say to them: "I agree latency is the problem, but async means we ship the violation and apologise. Let's overlap it instead, and here's the math."

**Scenario 12:**
> The bug is retrying non-idempotent side effects, at any layer. A timeout doesn't mean the call didn't happen: the email may have gone out and the card may have been charged. Rough math: 12 tools at 2% each is 1 - 0.98^12, about 21% of turns hitting at least one timeout, and today every one of those re-runs all 12 tools. So you're double-charging people at a real rate. Moving retries to the tool layer is fine for read-only tools. For email and charge it's the same bug. Fix: idempotency keys per tool call (turn id + call id), passed through to the payment provider and email service, and store each tool result so a turn retry replays completed calls instead of re-executing them. Also, with an 8s p99, hedge the read-only ones. To the teammate: "Right instinct for reads, but for charge and email it's just a smaller blast radius for the same bug. We need idempotency first."

========== TAKER 5 ==========
## ANSWERS

**Scenario 1:**
> First I'd want to clarify what the traffic looks like, is it bursty or steady, and are the prompts similar sizes. Assuming its steady-ish: the batch size of 32 seems like the problem since its fixed. If requests wait for the batch to fill up thats adding latency. I'd try making the batch size smaller or adding a timeout so it doesn't wait for 32. Also maybe add more replicas behind the load balancer to spread the load. I'm not sure why utilization would be low though if latency is high, maybe the bottleneck is somewhere else like the request queue or network. Number: p99 TTFT going under 400ms.

**Scenario 6:**
> I'd push back because if we run it async then the bad content already went to the user before we retract it, and for a safety policy that's kind of the whole point, retracting after the fact doesn't really undo it. Policy says every request so async probably doesn't satisfy the policy anyway. But I get the latency concern, 310 + 180 at p99 puts us at ~490 which blows the 400 budget. Options: run the classifier in parallel with the model starting up instead of before it, so it overlaps instead of adding. Or make the classifier faster, cache results for repeated inputs, or scale it out so the p99 comes down. I'd say lets measure where the 310 is going first before deciding.

**Scenario 12:**
> The actual bug is that retrying the whole turn re-runs every tool, including the ones with side effects, so if the email tool succeeded but some other tool timed out we send the email again and charge the card again. Moving retries to the tool layer is better because you only retry the one that failed, but it doesn't fully fix it, because a timeout doesn't mean it didn't happen. The charge might have gone through and just been slow. So the tools with side effects need idempotency keys, like a request id per tool call, so a retry with the same key doesn't charge twice. I'd tell my teammate tool-level retries are good but only safe if the side-effect tools are idempotent, and I'd also add timeouts that make sense since 8s p99 is long.

========== TAKER 6 ==========
## ANSWERS

**Scenario 1:**
> fixed batch of 32 is the problem. requests wait for the batch to fill / wait behind long generations so TTFT blows up, and meanwhile you're not keeping the gpus busy because batches finish unevenly and slots sit idle. switch to continuous batching (vllm/tgi style, iteration level scheduling) so new requests join as soon as a slot frees. also probably cap max batch by tokens not requests. number: p99 TTFT under 400ms, and gpu util should go up at the same time, like 70%+. if util goes up but ttft doesnt drop, then prefill is the bottleneck

**Scenario 6:**
> async + retract means the user already saw the bad output, retracting doesnt unsee it, and if it's streaming they might have copied it. policy says runs on every request, i read that as before the user sees it. but i get the latency problem, 310+180 is 490. so instead of fully serial, run the classifier on the input in parallel with prefill, it's 40ms p50 so most of the time it's hidden under prefill. only hold the first token until the classifier returns. p99 case is the problem, so look at why p99 is 180, maybe batch it or give it its own gpu. worst case we eat it on the tail and go back to whoever set the policy about the budget

**Scenario 12:**
> math first: 1-0.98^12 is like 21% of turns hitting at least one timeout, so whole-turn retry reruns all 12 tools a fifth of the time, including send email and charge card. thats the bug, you're re-executing side effects that already succeeded. users get double charged. teammate's fix is better than today because you'd only retry the one tool that failed, not all 12. but i'd not retry the side-effect tools automatically, mark them non-retryable and surface the failure. also 8s p99 is high, timeout should be tuned to that, maybe 2% is just the timeout being set too tight

========== TAKER 7 ==========
## ANSWERS

**Scenario 1:**

> I'd move off the fixed batch size to continuous batching — something like what vLLM does, where requests join and leave the batch at the token level instead of waiting for a full batch of 32 to form. Right now requests are probably sitting in a queue waiting for the batch to fill or for the slowest sequence in the batch to finish, which is why TTFT is high, and the GPU is idle in between, which is why utilization is low. With continuous batching new requests get prefilled as soon as there's room. I'd measure p99 TTFT and GPU utilization before/after and expect TTFT to drop under 400 and utilization to go up. Might also look at separating prefill from decode if that's not enough.

**Scenario 6:**

> I'd say: I don't think async works here, because once tokens are streamed to the user we can't really take them back — retracting after the fact means the user already saw it, and the policy says it runs on every request, which I read as before output, not after. Instead I'd run the classifier in parallel with prefill so it overlaps with work we're already doing, and only gate the first token on it. That way we're not adding 40–180ms serially on top. If we still blow the budget we could look at a smaller/faster classifier or caching for repeated prompts.

**Scenario 12:**

> The actual bug is that retrying the whole turn re-runs tools that have side effects, so a timeout on some unrelated tool can cause the email to send twice or the card to be charged twice. Moving retries to the tool layer is better since you only retry the one that failed, but it doesn't fix the core problem: a timeout doesn't mean the call didn't happen. The charge might have gone through and just been slow. So you need idempotency keys on the side-effecting tools — generate a key per tool call, pass it down, and the payment/email service dedupes on it. Then retries at either layer are safe. I'd tell them the tool-layer retry is a good change but should ship with idempotency, not instead of it.

========== TAKER 8 ==========
## ANSWERS

**Scenario 1:**

> Static batch of 32 is the problem. Requests sit waiting for the batch to form/drain so TTFT blows up, and GPUs idle on padding + stragglers so util is low. Both bad at once = scheduling problem, not capacity.
> Quick size: 70B fp16 ~140GB, 4x80 = 320GB, so ~180GB left for KV. With GQA (80 layers, 8 kv heads, 128 dim) that's roughly 0.3MB/token, so ~500k tokens of KV. 32 seqs is nowhere near memory-bound, you're leaving most of the box empty.
> Change: continuous batching (in-flight, iteration-level), and chunked prefill so long prompts don't stall decodes. Don't touch hardware yet.
> Number: p99 TTFT under 400ms at the same request rate, and tokens/s per GPU going up, not down. If TTFT drops but throughput drops too, you just shrank the batch, you didn't fix anything.

**Scenario 6:**

> "Async-and-retract doesn't work for streamed output — once tokens hit the user's screen you can't unsee them. Retraction is a UI fiction, and policy says every request, so it's not really our call to skip it.
> But I agree we can't just add it serially: 310 + 180 at p99 is ~490, over 400.
> So run the input classifier in parallel with prefill and gate the first token on it. Cost becomes max(prefill, classifier), not the sum. If prefill p99 is most of that 310, 180 hides under it and we stay around where we are.
> For output, classify in chunks with a small holdback buffer rather than per-token.
> What would flip me: if the classifier p99 tail is longer than prefill p99, then we work on the classifier (distill it, batch it on its own GPUs) rather than relax the gate."

**Scenario 12:**

> The bug isn't where the retry lives, it's that the side-effecting tools aren't idempotent. Retrying the whole turn re-sends the email and re-charges the card. Moving retries to the tool layer still double-charges, just more locally.
> Also a timeout isn't a failure — the charge may have gone through and you just didn't hear back.
> Math for why this hurts: 12 tools at 2% each, 1 - 0.98^12 ≈ 21% of turns hit at least one timeout, so whole-turn retry is replaying side effects on ~1 in 5 turns.
> Fix: idempotency key per tool call, minted when the plan is made and reused on every retry; side-effecting tools dedupe on it (or you query status before retrying). Then tool-level retries are fine — for the read-only ones, just retry; for email/card, retry only with the key.
> To the teammate: "Right instinct, wrong layer. Retry at the tool, yes — but only after the tools can tell a retry from a new request."