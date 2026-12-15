---
name: rule-debugger
description: Use when a Claude Code or Codex session broke a rule or a skill, and you want to replay one of its turns with the text of that rule or skill changed, to test whether the change alters the result.
metadata:
  source: https://github.com/Ryzolv/ryzolvlabs/tree/main/rule-debugger
  version: 0.1.0
---

# rule-debugger

The `snapshot` hook of this folder commits the project at the start of each
turn of a Claude Code or Codex session. This skill restores one turn in a new
folder, with a copy of the config home of the harness and a copy of the
transcript cut at that turn, replaces a text there, and runs the prompt of
that turn again. The live project, the live config home, and the original
session stay as they are.

## Tools

| Command | Result |
|---|---|
| `install` | registers `snapshot` as the `UserPromptSubmit` hook of Claude Code and Codex; `--uninstall` removes it |
| `restore sessions` | the snapshot branches of the project in the current folder, `<harness>-<session-id>`, newest first |
| `restore turns <harness> <session-id>` | one line per turn: commit, time, first line of the prompt |
| `restore errors` | the last lines of the snapshot error log |
| `restore run <harness> <session-id> <commit> --old <file> --new <file> --run <name>` | a restored run, as JSON |

Run each tool from this folder. Repeat `--old` and `--new` for each text to
replace; the nth `--new` replaces the nth `--old`. `restore run` replaces each
old text in each text file of the workspace, in each text file of the copied
config home (`CLAUDE.md`, `AGENTS.md`, skills, rules, agents, commands,
plugins), and in each string of the cut transcript. It prints:

```json
{
  "workspace": "<run>/workspace",
  "transcript": "<run>/claude-home/projects/<slug>/<session-id>.jsonl",
  "workspace_files": ["AGENTS.md"],
  "config_files": ["claude-home/skills/fruit/SKILL.md"],
  "transcript_replacements": 2,
  "cwd": "<run>/workspace",
  "env": {"CLAUDE_CONFIG_DIR": "<run>/claude-home"},
  "command": ["claude", "-p", "--resume", "<session-id>", "--fork-session", "..."]
}
```

Run `command` from `cwd` with `env` added to the environment. A control run
gives the same file to `--old` and `--new`: it replaces nothing.

## Checks

### Change one text per experiment

Each experiment compares the old text of one rule or skill with one new text.

| Filler | Direct |
|---|---|
| Rewrite AGENTS.md and the skill, then replay. | Replace the line "Run lint before stop." with "Run `npm run lint` before each reply." |

### Run controls

Each experiment runs the old text in restored folders too.

| Filler | Direct |
|---|---|
| new-1, new-2, new-3 | old-1, old-2, old-3, new-1, new-2, new-3 |

### Run each text more than once

| Filler | Direct |
|---|---|
| The one replay with the new rule passed. | 3 of 3 new runs passed; 0 of 3 old runs passed. |

### Decide a pass with one check

The check reads the output or the files of the run workspace, and the user
names it before the first run.

| Filler | Direct |
|---|---|
| The answer looks better. | The run passes when `workspace/src/app.js` holds no `console.log`. |

### Replay in the restored folder only

| Filler | Direct |
|---|---|
| `claude --resume <session-id>` in the project | the printed `command`, from the printed `cwd`, with the printed `env` |

## Flow

```lnl
START:
  DO    run restore sessions from the folder of the project, and pick the session the user names, or the newest one
  ASK   does a snapshot branch exist for the session?
  STOP  report that the hook made no snapshot, with the output of restore errors and the hint to run install IF no
  DO    run restore turns <harness> <session-id>
  SAY   the list of turns, and ask which turn to replay
  DO    ask the user for the old text, the new text, the count of runs for each text, and the one check that tells a pass from a fail
  DO    make a new temporary folder <texts>
  WRITE <texts>/old.txt "the old text, exactly as the user gives it"
  WRITE <texts>/new.txt "the new text, exactly as the user gives it"
RUN:
  ADD   1 to <r>
  STOP  report that the runs exceed 20, and ask the user to lower the count IF <r> >= 21
  DO    run restore run for the next run, named old-<n> with old.txt as both --old and --new, or new-<n> with old.txt as --old and new.txt as --new
  ASK   did restore exit with an error?
  STOP  report the error of restore IF yes
  DO    run the printed command from the printed cwd with the printed env, and save its output as output.txt next to the workspace
  DO    apply the check of the user to the output and to the files of the run workspace
  ASK   are runs left for the old or the new text?
  JUMP  RUN IF yes
REVIEW:
  CHECK each run started from its own restored folder, its own config home, and its own cut transcript
  CHECK each new run reports a workspace file, a config file, or a transcript replacement, and each old run reports none
  CHECK the live project, the live config home, and the original transcript are unchanged
REPLY:
  SAY   a table with one row for each run: the text, the result of the check, and the path of its output
  END
```
