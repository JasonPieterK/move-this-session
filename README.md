# move-this-session

![Claude Skill](assets/skill.svg) ![License: MIT](assets/license.svg) ![Built-in Q&A](assets/qna.svg) ![No secrets copied](assets/gate.svg)

A Claude skill that hands your current session to another agent or device. It saves the work, writes a handoff and gives you one prompt to paste. For Claude chat, Claude Duet and Claude Code.

## Contents

[Flow](#flow) · [Install](#install) · [Use](#use) · [Worked example](#worked-example) · [Rules](#rules) · [Files](#files) · [License](#license)

## Flow

```mermaid
flowchart TD
    A[Move this session] --> B[Ask what is missing]
    B --> C{When?}
    C -- Now --> D[Stop all work]
    C -- After this turn --> E[Finish the turn]
    D --> F[Collect and check facts]
    E --> F
    F --> G{Repo access?}
    G -- Yes --> H[Commit to a handoff branch]
    G -- No --> I[Handoff in chat]
    H --> J[HANDOFF.md]
    J --> K[One prompt to paste]
    I --> K
    K --> L[New agent confirms, then continues]
```

## Install

**Claude Code** (all your projects):

```bash
git clone https://github.com/JasonPieterK/move-this-session ~/.claude/skills/move-this-session
```

For one project only, clone into `.claude/skills/move-this-session` inside it.

**claude.ai:** turn on code execution (Settings > Capabilities). Make a ZIP that holds the folder:

```bash
git clone https://github.com/JasonPieterK/move-this-session
zip -r move-this-session.zip move-this-session -x '*/.git/*'
```

Then open Plugins (or Customize > Skills), add, and upload the ZIP. Menu names can differ; see [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Use

```text
Move this session to my local agent, after this turn. I need to train the model there.
```

Say `now` to stop all work and save at once. On the other side, paste the prompt it gave you.

## Worked example

A made-up case, to show the shape.

```mermaid
sequenceDiagram
    actor You
    participant Old as Agent here
    participant New as Local agent
    You->>Old: Move this session, I need to train the model locally
    Old->>You: When? What should training produce?
    You->>Old: Now. A model file
    Old->>Old: Stop, commit, push, write HANDOFF.md
    Old->>You: Paste prompt
    You->>New: Paste
    New->>You: Goal, where it stopped, next step. OK?
    You->>New: OK
```

| Stage | File |
|---|---|
| Conversation | [conversation](example/conversation.md) |
| Result | [HANDOFF.md](example/HANDOFF.md) |

## Rules

- No passwords, keys or tokens in the handoff. Env var names only.
- Facts are marked checked or unchecked.
- Never force-pushes, merges or deletes. Asks before pushing to a public repo.
- The new agent confirms before it acts.
- It moves the facts and the saved work, not the chat itself.

## Files

```text
SKILL.md      the skill
templates/    handoff and paste prompt
example/      a filled example
assets/       badges
```

## License

[MIT](LICENSE)
