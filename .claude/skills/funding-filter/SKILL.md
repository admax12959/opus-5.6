---
name: funding-filter
description: Lesson that won 3 times. Use when a long rule is exposed to crowded leveraged buyers.
---
# Funding filter

**Lesson:** crowded buyers got flushed. Step aside when funding is extreme.

**Rule form:** take the long signal only when the funding rate at entry is below its trailing 98th percentile
(computed on past data only). Otherwise stay flat.

**Evidence required before reuse:** the challenger must pass the promotion gate
(`coach/promote.py`) on exam data, and every attempt counts as a trial in `reports/trials.csv`.

**Never:** change `risk/`, tune the percentile on exam data, or skip the trial log.
