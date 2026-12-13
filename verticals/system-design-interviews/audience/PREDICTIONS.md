# PREDICTIONS — graded against real launch data

Fill `Actual` from `METRICS.md` after launch, then log the miss and the correction in
`.claude/skills/audience-panel/references/calibration.md` § Post-launch log.

| Run | Metric | Discounted panel | Deflator | Predicted | Actual | Miss |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-05 (spec, pre-fix) | Completion / started | 0.88 | 0.5 | 0.44 | | |
| 2026-12-05 | Share (post) / completion | 0.25 | 0.25 | 0.06 | | |
| 2026-12-05 | Challenge sent / completion | 0.75 | 0.25 | 0.19 | | |
| 2026-12-05 | Return ≤ 7 d | 0.38 | 0.5 | 0.19 | | |
| 2026-12-05 | Free → paid (of completers) | 0.25 | 0.5 | 0.13 | | |
| 2026-12-05 | K | — | — | 0.04–0.12 | | |
| 2026-12-12 (spec, 3 fixes) | Completion / started | 1.00 | 0.5 | 0.50 | | |
| 2026-12-12 | Share (post) / completion | 0.31 | 0.25 | 0.08 | | |
| 2026-12-12 | Challenge sent / completion | 0.88 | 0.25 | 0.22 | | |
| 2026-12-12 | Return ≤ 7 d | 0.50 | 0.5 | 0.25 | | |
| 2026-12-12 | Free → paid at $89 (untested; ceiling 0.19) | 0.13 | 0.5 | 0.06 | | |
| 2026-12-12 | K | — | — | 0.05–0.15 | | |

Each run predicts the quiz as specced on that date. At launch, grade the rows of the latest
run whose spec matches what shipped.
