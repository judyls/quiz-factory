# Persona 8: L5, accepted frontier-lab offer 5 weeks ago, starts in 2 weeks

## Part A: Walk-through

### SCREEN 1: First paint

What I notice first: the header. "System design diagnostic · frontier-lab loops." Someone dropped interview prep under my offer post. That's a reply-guy funnel, and I'm done with interview prep.

Then I actually read the question, and it's a good one. It's the kind of thing I'll be on call for in three weeks, not interview trivia. So I get nerd-sniped and type an answer, mostly to check myself against my new job:

> Size it first. 70B in bf16 is ~140 GB. Four H100s give 320 GB, so ~180 GB is left for KV cache. With GQA (80 layers, 8 KV heads, dim 128) that's ~320 KB per token, so roughly 500k tokens of KV. A batch of 32 isn't anywhere near memory-bound. The batching policy is the bottleneck, not the hardware.
>
> Low util plus high TTFT at the same time means a static batch: requests queue until 32 fill up, then everyone waits on the longest sequence, and new prefills can't get in while decode runs. First change: continuous batching with a per-step token budget, plus chunked prefill so a long prompt can't block decode for everyone else. Admission is capped by KV blocks, not a fixed count.
>
> The number that tells me it worked: p99 queue wait (arrival to first prefill step) at the same offered load. That's what's eating my TTFT. Then p99 TTFT under 400 ms, with output tokens/sec per replica going up, not down. If TTFT is fixed but throughput dropped, I just bought latency with money.

Then I look up: `12 left`, `~12 min`. Eleven more of these to get a percentile ranking "among engineers targeting frontier-lab loops." I'm not targeting anything anymore. I already have the only score that counts.

**Close the tab.** Screen 1, right after answering. One good question was fun. Twelve is a homework assignment for a test I already passed.

## Part B

**8. DEALBREAKER:** I didn't get far enough to distrust anything in the product. What put me off was where I found it: a link in a comment under my own offer post. It's selling interview prep to someone who obviously just finished. Whoever posted it either didn't read my post or didn't care.

**9. TELL A FRIEND:** "Someone spammed my offer post with a system design quiz. The first question was genuinely good, about lab-flavored inference serving, so if you're still prepping it's probably worth a look." That's only if a friend asks me for prep resources. I wouldn't bring it up on my own.
