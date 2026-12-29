# Claude Sessions

Albert plugin to find Claude Code sessions across all project directories and get back into them.

![Full-text search](docs/fulltext.png)

![Renaming a session](docs/rename.png)

- `cs <words>` searches titles, first prompts, project paths, branches and tags (all words must match).
- Running sessions come first (`✻` busy, `●` waiting for input); Enter focuses the kitty window they run in, or
  opens a shell in their directory without kitty.
- Other sessions: Enter resumes them in their original directory, in a new kitty tab or the
  terminal set in Albert (`claude --resume <id>`, the shell stays open afterwards).
- Alt actions: fork session, open shell in project dir, copy resume command / path / session id.
- `cs ?<words>` also searches the conversation (prompts and answers, not tool output) and shows the
  text around the hit. The first search reads all session files and takes a moment.
- `cs !<words>` lists only running sessions waiting for input, the most recently finished first.
- `cs <words> rename <title>`, `cs <words> tag <tag>`, `cs <words> untag` rename or tag a matching
  session. This appends an entry to the session's jsonl file; file and directory names stay, since
  `claude --resume` finds sessions by them. Running sessions can't be renamed from outside (the
  CLI re-writes its own title), use `/rename` inside them.

Session metadata comes from `claude_agent_sdk.list_sessions()`, running sessions from
`~/.claude/sessions/<pid>.json`.

## Setup

    pip install claude-agent-sdk psutil   # into Albert's python venv

Sessions open in the terminal set in Albert's Applications plugin, nothing else is needed.

### kitty (optional)

With kitty, sessions open in a new tab of the running instance and running sessions can be focused.
It is detected automatically through its remote control socket, which needs in `kitty.conf`:

    allow_remote_control yes
    listen_on unix:@kitty-{kitty_pid}

If no such kitty is running, the terminal set in Albert is used. To always use that one, turn off
"Use kitty if it is running" in the plugin settings.
