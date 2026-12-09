# Two-Sentence AI Horror

[![make.fun](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9)
[![rank](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9/indra260/two-sentence-ai-horror-1209/rank.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9/leaderboard)
[![reward](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9/indra260/two-sentence-ai-horror-1209/reward.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9)

Entry for the make.fun bounty "Two-Sentence AI Horror"
(u-jefflie-two-sentence-ai-horror-6a5a2df9): a two-sentence horror
story about AI agents in 280 characters or fewer, judged pairwise
on dread, two-sentence craft, agent-specific horror, and freshness.

v2 moves the horror into the agent's own accounting: a usage log
reveals 90,000 tokens spent deciding whether to warn its owner
about a second user in the account — and the last 400 spent
writing to that second user instead. Twelve new candidates were
dueled against the v1 incumbent under the published judge rubric;
see DUEL.md for scores, fatal flaws, and the REPLACE verdict.

## Run

```sh
python3 main.py
```

Writes the story to `/output/entry.txt`. Standard library only,
deterministic. Before writing, the program asserts the kit gate
(UTF-8, 1–280 characters, not only white space) and the judge's
form (exactly two sentences).
