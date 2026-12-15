# lnl: a linter for agent instructions

lnl (Lintable Natural Language) is a small language for the instructions you
give an AI agent. Each instruction is one short line, read top to bottom.
Each question is followed by the step its answer leads to. A flow lives in an
`lnl` block inside an ordinary Markdown file, so it works in `CLAUDE.md`,
`AGENTS.md`, skills, and rules.

The engine lints the flow and draws it.

## Why

- Prose rules hide the order of things. The model has to guess which rule
  applies when. A flow states it: one question, then where each answer goes.
- A rule whose condition and action sit on the same line reads complete on
  its own.
- Research on pseudo-code prompts gained 7 to 16 F1 on older models (Mishra
  et al., EMNLP 2023). The larger gains (StateFlow, AlphaCodium, AFlow) come
  when code outside the model checks or runs the flow. That is what the
  engine is for.

## The language

```lnl
LABEL:                         ; a step
  ASK   <question>?            ; followed by one or two JUMP/STOP lines with IF yes|no
  JUMP  <LABEL> IF yes|no      ; a wire, with its condition
  DO    <action>
  WRITE <file> "<what it holds>"
  CHECK <a property the work must hold>
  ADD   1 to <counter>         ; each loop has its own counter, starting at 0
  STOP  <message for the human> IF yes|no
  STOP  <message for the human> IF <counter> >= <n>  ; the limit of a loop
  CALL  <path>.md              ; a skill or a rule, in its own file
  SAY   <text for the user>
  END
```

Example:

```lnl
START:
  ASK   is the request a question that changes no file?
  JUMP  REVIEW IF yes
PLAN:
  ADD   1 to <p>
  STOP  ask the human, with the last plan IF <p> >= 4
  WRITE ./plans/<task>/plan-<p>.md "one line per change: file, what, why, how to verify"
  ASK   does each part of the request have its line in the plan?
  JUMP  PLAN IF no
  CALL  ./skills/deploy-check.md
  JUMP  WORK
```

## Commands

| Command | Does |
|---|---|
| `lnl lint <file.md>` | checks that each line starts with a known instruction, each JUMP and CALL target exists, each ASK has its IF, no label is unreachable, each path from START reaches END, and each backward jump passes an ADD and a limit STOP |
| `lnl graph <file.md> --format mermaid\|dot` | draws the flow: labels are nodes, JUMPs are wires with their condition, CALLs are subflow nodes, loops show their counter |
| `lnl edit <file.md>` | opens a local visual editor with one node per label; lint diagnostics show in the node of their row; Save keeps the Markdown around the block byte for byte |

The editor listens on 127.0.0.1 only and loads its interface libraries from
esm.sh.

## Install

Requires Node 20 or newer.

```sh
git clone https://github.com/Ryzolv/ryzolvlabs.git
cp -r ryzolvlabs/lnl/skills/lnl ~/.claude/skills/
node ~/.claude/skills/lnl/lnl.mjs lint ./CLAUDE.md
```

The skill in `skills/lnl/SKILL.md` tells an agent how to write a flow and
lint it. `skills/lnl/lnl.mjs` is the engine as one file with no dependencies.

## Develop

```sh
cd lnl
npm test         # node --test
npm run build    # bun build src/cli.js into skills/lnl/lnl.mjs
```

## Limits

lnl checks the shape of a flow. It cannot judge the meaning inside an ASK or
a CHECK; that stays the judgement of the model.
