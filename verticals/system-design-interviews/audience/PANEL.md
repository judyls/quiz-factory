# PANEL — AI-lab system design interviews

**Built 2026-12-05; revised 2026-12-12:** skill levels rewritten as behaviour, so no
card tells its persona what its blind spot is (the run-1 Truth artifact). Persona 7 keeps
real promo feedback, which a real person would know. Archetypes per `.claude/skills/audience-panel/references/panel.md`.
Evidence comes from `RESEARCH-NOTES.md` (RN) and the web searches listed under Sources.
Anything without evidence is marked `(inferred)`. No card is modelled on a real individual.

**Reveal assignment** (overrides the skill's defaults, by card fit): 1 LOW (capacity blind spot
matches the card), 2 HIGH, 3 HIGH, 4 HIGH, 5 LOW, 6 MID, 7 HIGH (tradeoff blind spot matches
the promo feedback), 8 HIGH.

**Evidence gap:** searches surfaced Blind, dev.to and prep-site content, but **no primary
r/ExperiencedDevs or Hacker News threads**. Watering-hole behaviour on those two is mostly
`(inferred)`. Fill this gap before trusting the Status and Share gates with real money.

---

## 1 — Urgent buyer: L5 backend/infra engineer, frontier-lab onsite in 12 days

**Situation today:** 7 years in, currently at a mid-size cloud company running Kafka and
Postgres at scale. Passed the recruiter and coding screens at a frontier lab; onsite in 12
days. One guide says system design can show up twice at Anthropic, at phone screen and
onsite [S1]. Has never served a model.
**What they've tried / paid for:** Bought Hello Interview 1-month (~$47) last week [RN §1];
working through its videos. Has read prep-site guides that focus on inference batching and
model serving [RN §3].
**How they work (behaviour, not self-diagnosis):** Years of on-call; instinctively asks
"what happens when this falls over" and names the failure path. Reaches for the right
component quickly and moves on without sizing it: at work the capacity numbers came from
a platform team. When they do estimate, it's for familiar systems (Kafka partitions, DB
connections), never GPU memory. Tends to list both sides of a choice and say "it
depends." Thinks of themselves as "a solid distributed-systems person.
**Where they spend attention:** Blind (reads loop reports daily this month) [S2]; LinkedIn
(reads; posts rarely); X (lurks in ML-infra circles).
**What they post / never post:** Would post an offer announcement. Would never publicly
post anything implying they're prepping while still employed — their manager follows them
on LinkedIn. (inferred)
**Impress / embarrassed in front of:** The lab's interviewers; their current team.
**What makes them close a tab:** Wasting any of the next 12 days; generic content they've
already seen.
**Money:** Own money; a level jump is worth six figures, so price barely matters if it
clearly helps in the next 12 days. Trigger: the onsite date.
**Voice sample:** "12 days out. Distributed systems I've done for seven years. I just
need to learn the inference vocabulary and get reps."
**Evidence:** RN §1, §3; [S1] [S2]. Prior Kafka/Postgres background (inferred).

## 2 — Incumbent customer: L5 ML-platform engineer with Hello Interview lifetime

**Situation today:** Actively interviewing across 3 AI-heavy companies over the next 6
weeks.
**What they've tried / paid for:** Hello Interview lifetime (~$279) [RN §1] and one $120
human mock [RN §1]. Found the human mock valuable but expensive and hard to schedule. Has
asked, like others on Blind, whether there's any good system design tool or whether
everyone is "just watching Gaurav Sen on loop" [S3].
**How they work (behaviour, not self-diagnosis):** Does the arithmetic fast and likes
to show it. Talks in long, branching answers: covers three options, adds caveats, and
ends without saying which one they'd pick. Coworkers say they're "thorough." Thinks their
gap is knowing more ML-specific systems.
**Where they spend attention:** Blind, r/ExperiencedDevs (inferred), ML-infra Discords.
**What they post / never post:** Posts tool recommendations in Blind threads when asked.
Wouldn't post a score on LinkedIn. (inferred)
**Impress / embarrassed in front of:** Peers in the Discord who are also interviewing.
**What makes them close a tab:** Anything that duplicates what they already paid for.
**Money:** Already spent ~$400. Will pay for what the course doesn't do: unlimited scored
mocks at 11pm.
**Voice sample:** "Hello Interview is great for the concepts. The problem is I can't get a
mock at 11pm and the $120 ones book out a week."
**Evidence:** RN §1, §2; [S3]. Rambling weakness (inferred).

## 3 — Category cynic: senior SRE, writes takedowns of AI interview tools

**Situation today:** Not interviewing. Has tried AI mock tools and found them generic and
behavioural; the category mostly skips system design [RN §2]. Agrees with the critique that
these tools can't fix "word salad" and that the honest advice is to practise out loud and
record yourself [S4]. Has seen the complaint that every AI tool "resets when you close the
tab" [S5].
**What they've tried / paid for:** One $25/mo AI mock tool, cancelled after a week
[RN §2 price; trial inferred].
**How they work (behaviour, not self-diagnosis):** Goes straight to failure modes and
blast radius. Terse to the point of curt; skips the requirements and assumes the obvious
scope. Considers themselves a better engineer than most interviewers.
**Where they spend attention:** HN (comments often), X. (inferred)
**What they post / never post:** Critical teardowns with screenshots. Only posts approval
when a tool surprised them. (inferred)
**Impress:** HN regulars and peers who share the scepticism.
**What makes them close a tab:** Keyword-bingo scoring; made-up percentiles; flattery;
emoji marketing.
**Money:** Wouldn't pay unless interviewing, but their public verdict moves others.
**Voice sample:** "These AI interview tools grade you on whether you said 'consistent
hashing.' It's bingo with a subscription."
**Evidence:** RN §2; [S4] [S5]. Personal history (inferred).

## 4 — Status-holder: staff infra engineer at an AI lab, sits on system design loops

**Situation today:** Runs about two system design interviews a month. Has rejected
candidates for over-engineering, asking "why do you need this?" — a pattern a Blind
candidate reports from an Anthropic round [S6].
**What they've tried / paid for:** Nothing; sees candidates cite Hello Interview [RN §1].
**Skill level:** Strong on every axis. Dislikes candidates who recite reference designs.
**Where they spend attention:** X (posts infra takes), HN (reads), LinkedIn (reads,
never posts). (inferred)
**What they post / never post:** Technical threads, dry jokes about interview
cargo-culting. Would never post their own quiz score unless it was funny or the test was
obviously rigorous. (inferred)
**Impress / embarrassed in front of:** Other staff engineers; their own team.
**What makes them close a tab:** "AI prep grift" signals; buzzword scoring; flattery.
**Money:** Not a buyer. Their opinion and reposts move the cohort.
**Voice sample:** "Most 'system design' prep teaches people to draw boxes. Nobody sizes
anything. Then they're shocked when the follow-up is 'ok, how many GPUs.'"
**Evidence:** [S6]; CONFIG gates 2 and 5; RN §3. Voice (inferred).

## 5 — Struggler: L4 backend engineer, first frontier-lab loop in 3 weeks

**Situation today:** 4 years at a mid-size SaaS company doing CRUD and queues. Passed a
recruiter screen at an AI lab; onsite in 3 weeks; anxious. Has never done GPU or
inference work.
**What they've tried / paid for:** Free YouTube system design videos; considering Hello
Interview 1-month (~$47) [RN §1].
**How they work (behaviour, not self-diagnosis):** Careful and polite; always asks a
clarifying question before starting, out of habit from client-facing work. Has never had
to put a number on load at work: the product's traffic is small and the cloud
autoscales. Has never touched GPUs. Answers by naming familiar components (a queue, a
cache, a load balancer). Thinks the gap is "not knowing AI stuff."
**Where they spend attention:** Blind (reads failure write-ups like "lessons learned from
a failed Anthropic interview" [S7]); r/cscareerquestions; LinkedIn (posts job updates only).
**What they post / never post:** "Excited to announce" when they land a job. Would never
publicly post anything that shows them as weak. Would DM a close friend. (inferred)
**Impress / embarrassed in front of:** Their current manager, who doesn't know they're
interviewing; college friends now at big tech.
**What makes them close a tab:** Feeling stupid with no path forward; paywalls before
seeing anything.
**Money:** Own money. Would spend ~$50–100 if it clearly raises the odds of a big comp
jump. Trigger: the onsite date.
**Voice sample:** "3 weeks to learn what a KV cache is. anyone have a good list of
the ML infra concepts that come up?"
**Evidence:** CONFIG cohort (L4–L6) and dated_pain; RN §1; [S7]. Voice (inferred).

## 6 — Lurker: L5 infra engineer, reads Blind and HN daily, has never posted

**Situation today:** Vaguely looking. A recruiter from an AI lab emailed last week; no
loop scheduled. Wonders whether they're "frontier-lab good".
**What they've tried / paid for:** Nothing paid. Bookmarks prep-site guides [RN §3].
**How they work (behaviour, not self-diagnosis):** Builds things that work on the happy
path and ships fast. Their design docs have a thin "risks" section, which nobody has ever
flagged. Comfortable with numbers. Has no idea how they'd compare to people interviewing
at labs.
**Where they spend attention:** Blind and HN, read-only; a private group chat of four
ex-colleagues.
**What they post / never post:** Never posts publicly. Shares links into the group chat
with one-line comments. (inferred)
**Impress / embarrassed in front of:** The group chat.
**What makes them close a tab:** Being asked for an email; anything that feels like a
sales funnel.
**Money:** Would pay once a loop is actually scheduled; not before.
**Voice sample (group chat):** "lol did anyone else get the lab recruiter email. is it
worth it or is it 6 rounds of leetcode"
**Evidence:** CONFIG gate 5; RN §3. Behaviour (inferred) — lurker-heavy communities are a
general pattern, not sourced here.

## 7 — Adjacent: senior engineer blocked on promotion by design communication

**Situation today:** CONFIG's secondary cohort. A senior engineer at a big tech company;
last promo packet came back with "needs to drive design discussions more clearly." Not
interviewing.
**What they've tried / paid for:** A $300 internal leadership course (inferred). Nothing
for system design specifically.
**How they work (behaviour, not self-diagnosis):** Picks good designs and defends them
by describing how they work, not why they beat the alternative. Promo feedback said
"drive design discussions more clearly"; they read it as a presence problem, not a
content problem.
**Where they spend attention:** LinkedIn (posts occasionally about career growth), the
internal company Slack.
**What they post / never post:** Would post learning-in-public content on LinkedIn.
(inferred)
**Impress:** Their manager and skip-level ahead of the next promo cycle.
**What makes them close a tab:** Content framed only for job-seekers; "interview hacks".
**Money:** Would expense it if it maps to promo feedback.
**Voice sample:** "My promo feedback literally said 'articulate tradeoffs.' I know the
tradeoffs. I just don't say them in the room."
**Evidence:** CONFIG `cohort` secondary and `retention_bridge`; the rest (inferred).

## 8 — Post-event: L5 engineer who accepted a frontier-lab offer 5 weeks ago

**Situation today:** Starts at the lab in 2 weeks. Passed the system design round. No
longer prepping.
**What they've tried / paid for:** Hello Interview 1-month (~$47) [RN §1] and two free
peer mocks during prep (inferred).
**How they work (behaviour, not self-diagnosis):** Sizes before choosing, names the
tradeoff, and says what would flip it. Did this well enough to pass the lab's loop.
**Where they spend attention:** LinkedIn (just posted their offer), X.
**What they post / never post:** Already posted "excited to announce." Might post advice
for people still prepping. (inferred)
**Impress:** Their new teammates; people now asking them for interview advice.
**What makes them close a tab:** Anything about interviews — that chapter is closed.
**Money:** Would pay only for something that helps in the new job (design reviews,
writing RFCs).
**Voice sample:** "Got the offer. If you're prepping for a lab loop: they care way more
about whether you can size it than whether you know the buzzwords."
**Evidence:** CONFIG `retention_bridge`; RN §1. Personal history (inferred).

---

## Sources

- [S1] [Anthropic System Design Interview (2026 Guide)](https://customcareer.miami.edu/blog/2026/03/11/anthropic-system-design-interview-2026-guide/)
- [S2] [Blind — OpenAI and Anthropic interviews](https://www.teamblind.com/post/openai-and-anthropic-interviews-ajglq0vx)
- [S3] [Blind — "is there actually a good system design interview prep tool…"](https://www.teamblind.com/post/is-there-actually-a-good-system-design-interview-prep-tool-or-are-we-all-just-watching-gaurav-sen-on-loop-ri87wlrs)
- [S4] [AI Interview Prep Tools Can't Fix Your Word Salad](https://hype404.pages.dev/ai-interview-prep-tools-cant-fix-your-word-salad/)
- [S5] [AI interview prep in 2026 is broken (dev.to)](https://dev.to/gurachek/ai-interview-prep-in-2026-is-broken-heres-what-nobody-wants-to-admit-1a57)
- [S6] [igotanoffer — Anthropic system design interview](https://igotanoffer.com/en/advice/anthropic-system-design-interview) (Blind-sourced over-engineering anecdote, via search summary)
- [S7] [Blind — lessons learned from a failed Anthropic interview](https://www.teamblind.com/post/lessons-learned-from-a-failed-anthropic-interview-and-what-role-ai-played-in-prep-nzwtuar1)

Sources were read via search summaries, not opened in full. Re-verify before quoting
publicly.
