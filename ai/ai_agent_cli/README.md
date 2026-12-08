# ai_agent_cli

Drives the command-line programs of AI assistants as long-lived sessions: **Claude Code**
(`claude`) and **Google Antigravity** (`agy`, which replaces the Gemini CLI) as
**stream-json** sessions, and any agent that speaks the **Agent Client Protocol** (`agy acp`)
through the standard library's `ai.acp`. The assistant runs on the person's own account (no
API key) with its own tools; this package starts it, sends it turns, follows its tool calls,
asks for its permissions, stops it, and reads its answer.
**Experimental**, version 0.2.1 (it needs a toolchain whose standard library has `ai.acp`).
POSIX only.

Checked on 2026-12-08 with Koloq `1.0.0-rc.1` built from `main` (build 33): `koloq build`, `koloq test`
and `koloq pack` pass, with no network and no key.

It covers what a hub that runs assistants for several people needs from these CLIs: the
command lines, the event handling and the permission rules.

## A session

```koloq
import ai_agent_cli

var opts : ai_agent_cli.Options = ai_agent_cli.Options("claude")
opts.cwd = "/work/project"
opts.extra_args = ["--model", "sonnet"]
opts.allowed = ["Read"]
var session : ai_agent_cli.Session = ai_agent_cli.Session(opts, saved_id)   // "" for a new one
var watcher : MyWatcher = MyWatcher()                                       // a Watcher
var o : ai_agent_cli.TurnOutcome = session.turn("Fix the failing test.", watcher)
io.println(o.status_text() + ": " + o.answer)
save(session.session_id())
```

- **`Options`**: the command (found with `find_binary`: Claude Code in `~/.local/bin`,
  `~/.claude/local`, Homebrew, `/usr/local/bin`, then the newest VS Code extension;
  `agy`/`gemini` in `~/.gemini/bin`), `cwd`, `set_env`, `extra_args` (a profile's flags),
  `add_dirs` (skills are read from their `skills_subdir`), and for Claude `mcp_configs`,
  `strict_mcp`, `permission_prompt_tool` (live permissions), `permission_mode`,
  `set_tools`, `disallowed`, `append_system_prompt`, `allowed` (last on the command
  line). `args(session_id)` gives the exact command line.
- **`Session`**: one process kept across turns; `turn(prompt, watcher)`; `session_id()`,
  `pid()`, `is_running()`; `restart(options)` (new launch options, same conversation, at the
  next turn); `forget_session()` (a new conversation, e.g. after a change of folder);
  `close()` (input closed, 500 ms, then killed), `kill()`; `set_idle_timeout_ms` (20 min by
  default, reset by output only: a silent turn is killed, the next one resumes);
  `turn_with_grants(prompt, rules, watcher)` (Claude: one resumed start with the rules in
  `--allowedTools`; Antigravity: the rules in its settings file for the turn, then taken
  back).
- **`Watcher`**: `on_step`, `on_event`, `on_stderr`, `on_log`, and `should_stop`, asked about
  every 200 ms (true: SIGTERM, then a kill after 2 s; the outcome is `STOPPED`).
- **`TurnOutcome`**: `status` (`DONE`, `FAILED`, `STOPPED`, `BLOCKED`), `failure`
  (`CLI_ERROR`, `TIMED_OUT`, `EXITED`, `WRITE_FAILED`, `START_FAILED`), `answer`, `error`,
  `denied_rules`, `steps` (`Step`: tool, kind, label, file, status, times; never content or
  output), `edited_files()`, `session_id`, `duration_ms`, `result` (the CLI's last event).
- **ACP** (`Dialect.ACP`, set explicitly: a command's name never chooses it): the agent is
  started with `acp_args` (`["acp"]`) in `cwd` (an agent may resolve relative paths against
  its own folder), the conversation opened by `initialize`, and the session by `session/new`
  with `mcp_servers` (`ai.acp.McpServer`), or resumed by `session/load` when the agent can.
  A turn is a `session/prompt`: its tool calls are `Step`s (by `toolCallId`), its text the
  answer; a permission request goes to `Watcher.on_permission(request, step)`, which answers
  with one of the agent's options (`request.option_of("allow_once")`, `""` refuses: the step
  is `DENIED`); `should_stop` sends `session/cancel` (the outcome is `STOPPED`). No grants
  and no idle timeout: the agent asks during the turn.
- **Rules**, usable outside a session: `claude_rule_for`, `antigravity_rule_for`,
  `describe_rule`, `antigravity_grant` / `antigravity_revoke`; `classify` and `cut_label`
  for steps.
- **`CliModel`** puts a session behind `ai.Model` (`complete` sends the chat's last user
  message; the assistant's tools are its own, so a `Toolbox` is refused: give it MCP
  servers).

## Tests

`koloq test`, against fake CLIs in `tests/fixtures/`: `options` (command
lines of both dialects, a hub's system agent included, rules, the settings file, steps),
`claude` and `antigravity` (sessions: one process across turns, resumption, steps, denials
and their rules, live permissions, errors, a CLI that exits, the idle timeout, a stop, grants),
and `acp` (an ACP session against the test itself started again as an `ai.acp.Server`: MCP
servers given, a permission allowed, one refused, a turn stopped while a permission waits, a
restart). The ACP dialect was also checked against `agy acp` 1.5.3 on 2026-11-09.

`examples/live.kq` runs a real CLI (`kqvm target/examples/live.kqx claude` or `agy`): two
turns with a file read, then the conversation resumed by a new process. Checked with Claude
Code 2.1.314 on 2026-11-02.

## Not yet

Plain-pipe and simulated modes (not stream-json); Windows.
