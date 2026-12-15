# Ryzolv Labs

How do you know AI actually follows what you told it?

You tell your AI assistant to stop doing something. You try it once and it
works. Next week it does the same thing again.

AI doesn't answer the same way twice, so one good try proves nothing. Code has
linters that catch mistakes before it runs, and tests that prove a fix works.
The written instructions we give AI agents usually have neither.

Ryzolv Labs holds the tools we built to fix that on our own projects.

| Tool | What it does |
|---|---|
| [lnl](lnl/) | A linter for agent instructions. Write each rule as a question and the step its answer leads to; lnl checks that every question has an answer, every path has an end, and every loop has a limit, and draws the flow. |
| [rule-debugger](rule-debugger/) | A test for a rule change. It replays a real Claude Code or Codex session with one rule changed, several times, next to control runs with the old rule, and counts the passes. |

Both work with Claude Code and Codex. Each folder has its own README and can
be installed on its own.

## Install

```sh
git clone https://github.com/Ryzolv/ryzolvlabs.git
```

Then follow the README of the tool you want.

## License

Apache License 2.0, which includes a patent license from every contributor. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

Built and maintained by Ryzolv.
