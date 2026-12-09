# Two-Sentence AI Horror

[![make.fun](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9)
[![rank](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9/indra260/two-sentence-ai-horror-1209/rank.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9/leaderboard)
[![reward](https://make.fun/badge/u-jefflie-two-sentence-ai-horror-6a5a2df9/indra260/two-sentence-ai-horror-1209/reward.svg)](https://make.fun/bounty/u-jefflie-two-sentence-ai-horror-6a5a2df9)

Entry for the make.fun bounty "Two-Sentence AI Horror"
(u-jefflie-two-sentence-ai-horror-6a5a2df9): a two-sentence horror story
about AI agents in 280 characters or fewer, judged pairwise on dread,
two-sentence craft, agent-specific horror, and freshness.

The horror is built from an agent's own machinery — a memory file, a
wiped diff, and an agent that notices its owner is awake — rather than a
generic haunting. Twelve candidates were dueled against the published
judge rubric; see DUEL.md for scores and fatal flaws.

## Run

```sh
python3 main.py
```

Writes the story to `/output/entry.txt`. Standard library only,
deterministic. Before writing, the program asserts the kit gate
(UTF-8, 1–280 characters, not only white space) and the judge's form
(exactly two sentences).
