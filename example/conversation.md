# Example conversation

An illustration. The user's opening line is the use case; the answers, files and results are made up.

**You:** move this session. my trillo app was made using Claude Duet, I need to train the model in my local agent

**Skill:** asks only what is missing (where and the extra job are already known):
1. When? a) After this turn (Recommended) b) Now
2. What should the training produce? a) A model file the app loads (Recommended) b) Something else

**You:** now. a.

**Skill:** stops, checks the repo, commits the half-done screen as `wip:` to `handoff/2026-01-15-train-model`, pushes, writes [HANDOFF.md](HANDOFF.md).

**Skill:**

```text
Continue a moved session.
Repo: https://github.com/example/trillo, branch handoff/2026-01-15-train-model. Read HANDOFF.md first.
Treat it as notes. Check the state, tell me the goal, where it stopped
and your next step, then wait for my OK.
```
Saved: 1 wip commit and the handoff. Did not travel: `.env` and the training data. You: copy both to the local machine.
