# Agent instructions

Starting workspace for coding agents (Coder / Cloud Agent pools). Extra
repos live under `git/<project>/`.

Follow org defaults: https://github.com/DataKnifeAI/.github/blob/main/AGENTS.md
Shared skills: https://github.com/DataKnifeAI/agent-skills

Do not add vendor-only instruction files (`CLAUDE.md`, `.cursorrules`, Copilot
copies, Cursor `.mdc`).

## This repository

At the start of a new agent conversation, establish where the agent is
running before doing substantive work.

1. Print Coder-related environment without leaking secrets. Never print
   `CODER_AGENT_TOKEN` (show `CODER_AGENT_TOKEN=<set>` or omit the line).
2. Optionally add `pwd`, `hostname`, and `coder version` / `coder whoami`
   if `coder` is on `PATH` and non-interactive auth is available.

```bash
env | grep '^CODER_' | grep -v '^CODER_AGENT_TOKEN=' || true
echo "PWD=$(pwd) HOST=$(hostname)"
command -v coder >/dev/null && coder version 2>/dev/null | head -1
```

3. Reply with a brief note: Coder workspace context, working directory,
   host, and any `CODER_*` names present (values redacted where sensitive).

If the workspace is clearly local-only and no `CODER_*` vars exist, say so
once instead of repeating every message.

On Coder, this template lives at `/home/coder/agent-workspace`. Put each
additional repository under `/home/coder/agent-workspace/git/<project>/`.
Locally, mirror that as `<clone-of-this-repo>/git/<project>/`.
