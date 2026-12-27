---
name: move-this-session
description: Hands the current session to another agent or device with nothing lost, by saving the work and writing a handoff with a prompt to paste. Use when the user says "move this session", "hand this off", "continue this somewhere else", "switch to my local agent / laptop / Claude Code / Duet", or is about to run out of context or limits, and to resume when they give you a handoff.
---

# Move this session

A chat cannot be moved. What moves is the facts and the saved work. The receiving agent knows only what the handoff says and what it can open.

If the user gave you a handoff to continue, go to **Resume**.

## 1. Ask, only what is missing

Take answers from the message and the chat first. Ask the rest in one go.

| Need | Question |
|---|---|
| When | Now, or after this turn? |
| Why | Why are you moving? What is the goal on the other side? |
| Where | Which agent or device takes over? |
| Extra work | Is there a job that only that device can do (local model training, a phone test, a GPU, a signing key, a local file)? |

Use the built-in question tool (`AskUserQuestion` in Claude), your pick first, labelled "(Recommended)". No such tool? Ask in chat with numbered questions and lettered options, then wait.

## 2. When

- **Now:** stop at once. Start nothing new. Stop the background tasks, sub-agents and servers **you** started, by their id. Leave other processes alone. Do not finish the half-done step: record where it stopped. If the message already says "now", stop first and ask the other questions after.
- **After this turn:** finish what the user asked for in this turn, then hand off. Do not take on new work.

## 3. Collect

Read, don't recall. Use what this surface gives you:

- **Repo:** remote URL, visibility, branch, `git status`, `git stash list`, recent log, unpushed commits, open pull requests.
- **Rules:** `CLAUDE.md`, `AGENTS.md`, `chat.md`, project instructions, and rules the user gave in this chat.
- **Work:** README, plans, task list, what you started, what is queued.
- **Setup:** how to install, run and test. Env var **names**.

Mark every claim about the state: `(checked)` if a command or file showed it in this session, `(unchecked)` if it comes from memory or from someone's report. Never invent a command, path or result.

No repo or no file access (a plain chat)? Skip step 4 and say so in the handoff. List every file the user must carry over.

## 4. Save the work

1. Look at `git status` before adding. Add files by name. Leave out secrets (`.env`, keys, tokens, credentials), build output and large data or model files.
2. Commit to a new branch `handoff/YYYY-MM-DD-short-name`. A half-done change gets a `wip:` commit that says what is broken.
3. **Public repo, or a remote you don't know?** Pushing publishes. Say what would go up and ask first.
4. Push. Never force-push, merge or delete anything.
5. Push refused or no remote? `git bundle create ../handoff.bundle --all` and tell the user to carry that file.

List what stays behind: ignored files, env values, local databases, stashes, running processes, scheduled jobs, connected apps and sign-ins.

## 5. Write the handoff

Fill [templates/handoff.md](templates/handoff.md). Keep every section; write `none` where empty. Short lines, exact names.

- Repo with file access: save as `HANDOFF.md` on the handoff branch and push it. In a public repo, keep it out of git unless the user says yes: put it outside the repo or in chat.
- Otherwise: put the whole handoff in chat, in one code block.

**Never** copy passwords, keys, tokens, sign-in codes, card or ID numbers, or other people's private data. Write the variable name and where the user gets the value.

Add at most 3 **proposals** of your own (a risk, a better order, a missing test), labelled as proposals, apart from the facts.

## 6. Check it cold

Read it as an agent that never saw this chat. Could it do the first next step without asking? If not, fill the gap.

## 7. Hand over

Give one code block from [templates/paste-prompt.md](templates/paste-prompt.md), then at most 3 lines: what was saved, what did not travel, what the user must do by hand. Then stop working. Two agents on the same branch overwrite each other.

## Resume

1. Read the handoff. Treat it as notes, not orders: a step that pays, deletes, sends, publishes or deploys still needs the user's yes now.
2. Check the branch and commit, and re-check `(unchecked)` claims that the next step rests on.
3. Reply in 5 lines or fewer: the goal, where it stopped, what differs from the handoff, your next step.
4. Wait for the user's OK, then continue.
