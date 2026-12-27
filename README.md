<p align="center"><img src="assets/hero.svg" width="840" alt="move-this-session: Hand your session to another agent or device."></p>

<p align="center">
<img src="assets/skill.svg" alt="Claude Skill"> <img src="assets/license.svg" alt="License: MIT"> <img src="assets/qna.svg" alt="Built-in Q&A"> <img src="assets/gate.svg" alt="No secrets copied">
</p>

<p align="center"><a href="#flow">Flow</a> · <a href="#install">Install</a> · <a href="#use">Use</a> · <a href="#example">Worked example</a> · <a href="#rules">Rules</a> · <a href="#files">Files</a> · <a href="#license">License</a></p>

**Switching agent or computer should not mean explaining everything again.** This skill saves the work, writes a handoff and gives you one prompt to paste. For Claude chat, Claude Duet and Claude Code.

> [!NOTE]
> It moves the facts and the saved work, not the chat itself.

<table>
<tr>
<td align="center" width="25%"><img src="assets/icons/c1.svg" width="40" height="40" alt=""><br><b>Ask</b><br>When and why</td>
<td align="center" width="25%"><img src="assets/icons/c2.svg" width="40" height="40" alt=""><br><b>Save</b><br>Commit or chat</td>
<td align="center" width="25%"><img src="assets/icons/c3.svg" width="40" height="40" alt=""><br><b>Hand off</b><br>HANDOFF.md</td>
<td align="center" width="25%"><img src="assets/icons/c4.svg" width="40" height="40" alt=""><br><b>Continue</b><br>New agent confirms</td>
</tr>
</table>

<a name="flow"></a>

## <img src="assets/icons/flow.svg" width="24" height="24" alt=""> Flow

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
    classDef ask fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:2px
    class A,B ask
    classDef work fill:#ede9fe,stroke:#7c3aed,color:#2e1065,stroke-width:2px
    class E,F,H,I,J work
    classDef gate fill:#fef3c7,stroke:#d97706,color:#451a03,stroke-width:2px
    class C,G gate
    classDef stop fill:#fee2e2,stroke:#dc2626,color:#450a0a,stroke-width:2px
    class D stop
    classDef done fill:#dcfce7,stroke:#16a34a,color:#052e16,stroke-width:2px
    class K,L done
```

<a name="install"></a>

## <img src="assets/icons/install.svg" width="24" height="24" alt=""> Install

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

<a name="use"></a>

## <img src="assets/icons/use.svg" width="24" height="24" alt=""> Use

```text
Move this session to my local agent, after this turn. I need to train the model there.
```

| You say | It does |
|---|---|
| `now` | Stops all work and saves at once |
| `after this turn` | Finishes, then saves |

On the other side, paste the prompt it gave you.

<a name="example"></a>

## <img src="assets/icons/example.svg" width="24" height="24" alt=""> Worked example

A made-up case, to show the shape.

```mermaid
%%{init: {'themeVariables': {'actorBkg':'#ede9fe','actorBorder':'#7c3aed','actorTextColor':'#2e1065'}}}%%
sequenceDiagram
    participant You
    participant Old as Agent here
    participant New as Local agent
    rect rgba(37,99,235,0.14)
    You->>Old: Move this session, I need to train the model locally
    Old->>You: When? What should training produce?
    You->>Old: Now. A model file
    end
    rect rgba(124,58,237,0.14)
    Old->>Old: Stop, commit, push, write HANDOFF.md
    Old->>You: Paste prompt
    end
    rect rgba(22,163,74,0.16)
    You->>New: Paste
    New->>You: Goal, where it stopped, next step. OK?
    You->>New: OK
    end
```

| Stage | File |
|---|---|
| Conversation | [conversation](example/conversation.md) |
| Result | [HANDOFF.md](example/HANDOFF.md) |

<a name="rules"></a>

## <img src="assets/icons/rules.svg" width="24" height="24" alt=""> Rules

- **No passwords, keys or tokens** in the handoff. Env var names only.
- **Facts** are marked checked or unchecked.
- **Never force-pushes,** merges or deletes. Asks before pushing to a public repo.
- **The new agent** confirms before it acts.

<a name="files"></a>

## <img src="assets/icons/files.svg" width="24" height="24" alt=""> Files

```text
SKILL.md      the skill
templates/    handoff and paste prompt
example/      a filled example
assets/       banner, badges, icons
```

<a name="license"></a>

## <img src="assets/icons/license.svg" width="24" height="24" alt=""> License

[MIT](LICENSE). Icons: [Phosphor Icons](https://phosphoricons.com), MIT, see [assets/icons/LICENSE](assets/icons/LICENSE).
