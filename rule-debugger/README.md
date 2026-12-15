# rule-debugger: a test for a rule change

You changed a rule in `CLAUDE.md`, `AGENTS.md`, or a skill. Did it fix the
behaviour, or did the model just answer differently this time?

rule-debugger replays one turn of a real Claude Code or Codex session with
one text changed, several times, next to control runs with the old text. You
get a pass count for each, instead of a hunch.

A hook commits the project at the start of each turn, together with
uncommitted changes, new files, and submodules, in a separate repository. The
skill restores that turn in a new folder, with a copy of the config home of
the harness and a copy of the transcript cut at that turn. It then runs the
prompt of the turn several times with the old text and several times with the
new text.

The skill is `skills/rule-debugger/SKILL.md`. Its flow is written in
[lnl](../lnl/). The tools sit next to it:

- `snapshot` is the `UserPromptSubmit` hook.
- `restore` lists the snapshots and builds a run.
- `install` registers the hook.

## Why each check exists

- **One text per experiment.** With two changed texts, a pass names no cause.
- **Control runs.** A replay differs from the original turn: the model, the
  harness version, and the ignored files can have changed since. The control
  runs measure this difference with the old text, so a gap between the old and
  the new runs belongs to the text.
- **Several runs per text.** A model answers differently on each run. One run
  proves nothing.
- **One check, named before the first run.** A check chosen after the outputs
  are read fits the outputs.
- **The restored folder only.** A replay in the live project writes into
  changes nobody has reviewed yet.

## Where the state lives

| What | Where |
|---|---|
| Data root | `$RULE_DEBUGGER_HOME`, default `~/.rule-debugger` |
| Snapshot repository of a project | `<data root>/<work tree with / as ->.git`, bare, no remote |
| Snapshots of a session | branch `<claude\|codex>-<session-id>`, one commit per prompt, the previous turn as first parent |
| Facts of a snapshot | the commit message: `work_tree`, `transcript`, `transcript_lines`, `permission_mode`, `model`, `project_head`, `project_dirty`, `lockfile`, `nested`, then the prompt |
| Nested repositories and submodules | own commits in the same repository, under `refs/nested/` |
| Snapshot errors | `<data root>/errors.log` |
| Replay runs | `<data root>/runs/<session-id>-<commit>/<run>/`: `workspace/`, `claude-home/` or `codex-home/` |
| Claude Code sessions | `$CLAUDE_CONFIG_DIR/projects/<path with each non-alphanumeric character as ->/<session-id>.jsonl` |
| Codex sessions | `$CODEX_HOME/sessions/YYYY/MM/DD/rollout-<time>-<session-id>.jsonl` |
| Hook registrations | `UserPromptSubmit` in `$CLAUDE_CONFIG_DIR/settings.json` and `$CODEX_HOME/hooks.json` |

## Why the tools work this way

- **A separate snapshot repository.** It uses its own index (`GIT_INDEX_FILE`,
  `add -A`, `write-tree`, `commit-tree`). The `.git`, the index, and the
  branches of the project stay untouched.
- **A new commit per turn.** An `--amend` would keep only the last state. The
  rule breaks in the middle of a session.
- **A snapshot at the start of the turn.** The commit is the state that the
  model finds when it reads the prompt. A failed snapshot goes to the error
  log and lets the prompt through.
- **Text replaced in three places.** Both harnesses copy the rules into the
  transcript: Claude Code stores the text of `CLAUDE.md`, and Codex stores an
  `agents_md` item. A skill that has already run is in the transcript too. On
  resume, Claude Code reads `CLAUDE.md`, the rules, and the skill list again
  from the files. Codex reads only the rollout. So a replay must find the new
  text in the files of the project, in the files of the config home, and in
  the transcript.
- **A copied config home.** User-level `CLAUDE.md`, `AGENTS.md`, skills,
  rules, agents, and plugins live outside the project. The replay runs with
  `CLAUDE_CONFIG_DIR` or `CODEX_HOME` set to a copy, so the live files stay
  as they are. A symlinked skill is copied as files. The credentials are a
  symlink, so a token refresh reaches the live file.
- **Paths rewritten.** The transcript and `.claude.json` hold the absolute
  path of the live project. `restore` rewrites it to the run workspace, so a
  tool call that reuses the path stays in the copy and the project settings
  apply.
- **A cut Codex transcript ends at the last finished turn.** An open
  `task_started` would make Codex resume a turn in the middle.

## Limits

- The run workspace holds the files of the snapshot, with no git history.
  Codex needs `--skip-git-repo-check`.
- The snapshot follows `.gitignore`: dependencies and ignored files are left
  out. The `lockfile` lines tell whether the dependencies changed since.
- The config home is copied when the run is built. A user-level file changed
  after the session differs from the one the model read. The control runs show
  this.
- A Codex hook runs only after the user trusts it once with `/hooks`.
- The hook is global: it takes snapshots in each project. The first snapshot
  of a large project takes seconds and tens of MB. The next ones store only
  the changes.

## Privacy

The hook is global. It snapshots every project you open in Claude Code or
Codex, with the text of each prompt, into `~/.rule-debugger` (or
`$RULE_DEBUGGER_HOME`). It follows `.gitignore`, so a secret file that is not
ignored, such as an `.env`, is copied too. Check your `.gitignore` before you
install, and run `install --uninstall` to remove the hook.

## Install

Requires Python 3 and git.

```sh
git clone https://github.com/Ryzolv/ryzolvlabs.git
cp -r ryzolvlabs/rule-debugger/skills/rule-debugger ~/.claude/skills/
~/.claude/skills/rule-debugger/install
```

Codex runs the hook only after you trust it once with `/hooks`.
