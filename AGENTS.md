# Agent instructions

At the **start of a new agent conversation** (first assistant turn after the user opens or switches to this workspace), establish **where** the agent is running before doing substantive work:

Follow org defaults: https://github.com/DataKnifeAI/.github/blob/main/AGENTS.md
Shared skills: https://github.com/DataKnifeAI/agent-skills

Do not add vendor-only instruction files (`CLAUDE.md`, `.cursorrules`, Copilot
copies, Cursor `.mdc`).

## This repository

# Coder workspace

## Location note at conversation start

At the **start of a new agent conversation** (first assistant turn after the user opens or switches to this workspace), establish **where** the agent is running before doing substantive work:

1. Run a short shell snippet that prints **Coder-related environment** without leaking secrets. Prefer listing names and safe values; **never** print `CODER_AGENT_TOKEN` or other token values in full (show `CODER_AGENT_TOKEN=<set>` or omit the line).
2. Optionally add `pwd`, `hostname`, and `coder version` / `coder whoami` if `coder` is on `PATH` and non-interactive auth is available.

Example (adapt if `env` output is empty—Coder may expose few `CODER_*` vars depending on template):

```bash
env | grep '^CODER_' | grep -v '^CODER_AGENT_TOKEN=' || true
echo "PWD=$(pwd) HOST=$(hostname)"
command -v coder >/dev/null && coder version 2>/dev/null | head -1
```

3. Reply with a **brief note** (a few lines) summarizing: Coder workspace context, working directory, host, and any `CODER_*` names present (values redacted where sensitive).

If the workspace is clearly local-only and no `CODER_*` vars exist, say so once instead of repeating every message.

## Agent repos and multiple projects (not Git worktrees)

On **Coder** workspaces, this template is expected to live at **`/home/coder/agent-workspace`** (i.e. `~/agent-workspace` for the `coder` user).

Put **each additional repository or application project**—anything that is not this template—under:

**`/home/coder/agent-workspace/git/<project>/`**

**Locally** (not on Coder), mirror the same layout: `<clone-of-this-repo>/git/<project>/`.

## References

- Coder docs: [Workspaces](https://coder.com/docs/workspaces)
