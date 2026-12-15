# Ryzolv Labs

[![ci](https://github.com/Ryzolv/ryzolvlabs/actions/workflows/ci.yml/badge.svg)](https://github.com/Ryzolv/ryzolvlabs/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

**A linter and a test for the instructions you give AI agents.**
For Claude Code and Codex. Free and open source.

## How do you know AI actually follows what you told it?

AI doesn't answer the same way twice. We build skills and write instructions
for them in plain text. But how do you know they're actually working?

Software teams solved this for code years ago. A linter reads code and flags
mistakes before it runs, like a spell checker. Tests prove that a fix actually
works. The instructions we give AI have neither.

So we built both:

| Tool | What it does | Needs |
|---|---|---|
| [**lnl**](lnl/) | Lints your AI instructions. Flags any question with no answer, any path with no end and any step that could loop forever, then draws the whole thing as a diagram. | Node 20+ |
| [**rule-debugger**](rule-debugger/) | Tests whether a change to an instruction works. Replays one moment from a real session several times with your new instruction and several times with the old one, and shows how often each one got it right. | Python 3, git |

Each tool installs on its own. Use one or both.

## lnl: lint your instructions

You write each instruction as a short line, and each question is followed by
where each answer goes. The flow sits in an `lnl` block inside any Markdown
file, so it works in `CLAUDE.md`, `AGENTS.md`, skills and rules:

````markdown
```lnl
START:
  ASK   does the request change a file?
  JUMP  REVIEW IF no
FIX:
  ADD   1 to <tries>
  STOP  ask the human how to continue IF <tries> >= 3
  DO    make the change
  ASK   do the tests still fail?
  JUMP  FIX IF yes
REVIEW:
  CHECK each claim in the reply has its evidence
REPLY:
  SAY   the answer, or what changed and how it was checked
  END
```
````

Take out the `ADD` and `STOP` lines, and the agent could retry forever.
lnl catches it:

```text
$ node ~/.claude/skills/lnl/lnl.mjs lint CLAUDE.md
CLAUDE.md:8:3: error LNL050: uncontrolled cycle through FIX: it needs ADD 1 to <c> and STOP ... IF <c> >= n on each repetition
```

And `lnl graph CLAUDE.md --format mermaid` draws the flow above:

```mermaid
flowchart TD
  subgraph f0["CLAUDE.md"]
    f0_i0{"START:<br/>ASK does the request change a file?"}
    f0_i2["FIX:<br/>ADD 1 to #lt;tries#gt;"]
    f0_i3["STOP ask the human how to continue IF #lt;tries#gt; #gt;= 3"]
    f0_i4["DO make the change"]
    f0_i5{"ASK do the tests still fail?"}
    f0_i7["REVIEW:<br/>CHECK each claim in the reply has its evidence"]
    f0_i8["REPLY:<br/>SAY the answer, or what changed and how it was checked"]
    f0_i9(["END"])
  end
  halt{{"waiting_human"}}
  f0_i9 -.->|"after STOP"| halt
  f0_i0 -.->|"yes"| f0_i2
  f0_i0 -->|"no"| f0_i7
  f0_i2 --> f0_i3
  f0_i3 -.->|"#lt;tries#gt; #lt; 3"| f0_i4
  f0_i3 ==>|"#lt;tries#gt; #gt;= 3"| f0_i7
  f0_i4 --> f0_i5
  f0_i5 -->|"yes; back edge #lt;tries#gt; #gt;= 3"| f0_i2
  f0_i5 -.->|"no"| f0_i7
  f0_i7 --> f0_i8
  f0_i8 --> f0_i9
```

There is also `lnl edit`, a small visual editor that runs on your own machine.
The full language and every check are in the [lnl README](lnl/).

## rule-debugger: test a change

Your agent broke a rule. You reword it. Did the new wording fix it, or did the
model just answer differently this time?

1. A hook saves a snapshot of your project at the start of every turn of a
   Claude Code or Codex session.
2. You pick the turn where the rule was broken and the text you want to change.
3. rule-debugger rebuilds that moment in a separate folder and runs it several
   times with the old text and several times with the new text. Your real
   project, your settings and the original session are left as they are.
4. You get a count, such as "3 of 3 new runs passed, 0 of 3 old runs passed",
   instead of a hunch.

Once it's installed, ask your agent to use the rule-debugger skill on the turn
that went wrong. How it works, and why each step is there, is in the
[rule-debugger README](rule-debugger/).

> [!IMPORTANT]
> The snapshot hook runs in **every** project you open in Claude Code or Codex.
> It saves your files and the text of each prompt to `~/.rule-debugger` on
> your own machine, and sends nothing anywhere. It follows `.gitignore`, so a
> secret file that isn't ignored, such as `.env`, is saved too. Check your
> `.gitignore` first, and run `install --uninstall` to remove the hook.

## Install

```sh
git clone https://github.com/Ryzolv/ryzolvlabs.git
```

**lnl** (needs Node 20 or newer):

```sh
cp -r ryzolvlabs/lnl/skills/lnl ~/.claude/skills/
node ~/.claude/skills/lnl/lnl.mjs lint ./CLAUDE.md
```

**rule-debugger** (needs Python 3 and git):

```sh
cp -r ryzolvlabs/rule-debugger/skills/rule-debugger ~/.claude/skills/
~/.claude/skills/rule-debugger/install
```

The installer registers the hook for both Claude Code and Codex. Codex runs it
only after you trust it once with `/hooks`.

**Using Codex?** Copy the skill folders to `~/.codex/skills/` instead of
`~/.claude/skills/`, and use that path in the commands.

## Questions and bugs

Open an [issue](https://github.com/Ryzolv/ryzolvlabs/issues).

## License

Apache License 2.0, which includes a patent license from every contributor.
See [LICENSE](LICENSE) and [NOTICE](NOTICE).

Built and maintained by [Ryzolv](https://github.com/Ryzolv).
