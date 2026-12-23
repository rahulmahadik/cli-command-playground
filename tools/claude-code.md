# Claude Code Commands Cheatsheet

> Claude Code is Anthropic's agentic coding tool for the terminal. Start a session in any repository, run prompts non-interactively for scripts and CI, connect MCP servers, and control exactly which tools it is allowed to use.

## Quick Reference

> **Preview:** This is a curated selection of key commands. Explore the full command list with examples, practice exercises, and more on [Command Playground](https://technoscripts.com/command-playground/?utm_source=github&utm_medium=repository&utm_campaign=explore-all).

Verified against `claude --help` on Claude Code 2.1.96 and the official documentation at [code.claude.com](https://code.claude.com/docs/en/cli-reference).

### Session Basics

| Command | Description |
|---------|-------------|
| `claude` | Start an interactive session in the current directory |
| `claude "prompt"` | Start a session with your first message already sent |
| `claude -p "prompt"` | Run one prompt, print the answer, exit (scriptable) |
| `claude -c` | Continue the most recent conversation in this folder |
| `claude -r` | Resume a specific past session, or pick from a list |
| `claude --version` | Print the installed version and exit |
| `claude --add-dir` | Grant tool access to directories outside this one |

### Permissions & Tool Access

| Command | Description |
|---------|-------------|
| `--allowedTools` | Pre-approve named tools so they run without prompting |
| `--disallowedTools` | Refuse named tools, leaving everything else normal |
| `--permission-mode` | Approval behaviour: `plan`, `acceptEdits`, `default`, `auto`, `dontAsk`, `bypassPermissions` |
| `--tools` | Replace the built-in tool set with an exact list |
| `--dangerously-skip-permissions` | Turn off all permission checks (sandboxes only) |

### Models, Agents & Prompts

| Command | Description |
|---------|-------------|
| `--model` | Pick the model, by alias or by full name |
| `--fallback-model` | Switch model when the first is overloaded (needs `-p`) |
| `--effort` | Reasoning effort: `low`, `medium`, `high`, `max` |
| `--agents` | Define custom agents inline as JSON, this run only |
| `--append-system-prompt` | Add a rule without replacing the default prompt |
| `claude agents` | List the agents already configured |

### Output & Scripting

| Command | Description |
|---------|-------------|
| `--output-format` | Emit `text`, `json` or `stream-json` (needs `-p`) |
| `--json-schema` | Validate structured output against a JSON Schema |
| `--max-budget-usd` | Cap what an unattended run may spend |
| `--verbose` | Override the verbose setting from your config |
| `-d, --debug` | Debug mode, optionally filtered by category |

### MCP Servers

| Command | Description |
|---------|-------------|
| `claude mcp add` | Register a server, over HTTP or stdio |
| `claude mcp list` | List servers and health-check each one |
| `claude mcp get` | Show one server and its status |
| `claude mcp remove` | Remove a configured server by name |
| `claude mcp add-json` | Add a server from a JSON definition |
| `claude mcp serve` | Run Claude Code itself as an MCP server |

### Plugins & Marketplaces

| Command | Description |
|---------|-------------|
| `claude plugin install` | Install a plugin from an available marketplace |
| `claude plugin list` | List installed plugins |
| `claude plugin marketplace add` | Register a marketplace: repo, URL or path |
| `claude plugin uninstall` | Remove an installed plugin |
| `claude plugin validate` | Check a plugin or marketplace manifest |

### Sessions, Worktrees & Maintenance

| Command | Description |
|---------|-------------|
| `--worktree, -w` | Work in a fresh git worktree, sparing your checkout |
| `--fork-session` | Resume under a new session id, keeping the original |
| `--session-id` | Use a session id you choose (must be a UUID) |
| `--from-pr` | Resume the session linked to a pull request |
| `claude doctor` | Health-check the install and its auto-updater |
| `claude update` | Check for a newer version and install it |
| `claude install` | Install a build: `stable`, `latest`, or an exact version |

### Enterprise & Managed Rollout

| Command | Description |
|---------|-------------|
| `/setup-bedrock` | Reopen the Amazon Bedrock sign-in wizard |
| `/setup-vertex` | Reopen the Google Cloud sign-in wizard |
| `/status` | Show the resolved provider, region and model |
| `CLAUDE_CODE_USE_BEDROCK=1` | Route requests through Amazon Bedrock |
| `CLAUDE_CODE_USE_VERTEX=1` | Route requests through Google Cloud |
| `ANTHROPIC_BEDROCK_SERVICE_TIER` | Trade cost against latency: `default`, `flex`, `priority` |
| `--settings` | Load extra settings from a file or JSON string |
| `--setting-sources` | Choose which scopes load: `user`, `project`, `local` |
| `--strict-mcp-config` | Use only the servers given by `--mcp-config` |
| `--bare` | Minimal mode: no hooks, plugins, keychain or CLAUDE.md |
| `managed-settings.json` | Org policy no user scope can override |
| `claude setup-token` | Create a long-lived token for unattended use |

## Notes Worth Knowing

- Several flags only take effect together with `-p`: `--output-format`, `--json-schema`, `--max-budget-usd` and `--fallback-model`.
- Managed settings live at `/Library/Application Support/ClaudeCode/managed-settings.json` on macOS, `/etc/claude-code/managed-settings.json` on Linux and WSL, and `C:\Program Files\ClaudeCode\managed-settings.json` on Windows. The old `C:\ProgramData\ClaudeCode` path stopped being read at v2.1.75.
- On Amazon Bedrock and Google Cloud, `/logout` is unavailable, because the cloud provider's credentials do the authenticating.
- Pin model versions before rolling out to a team. Unpinned aliases resolve to a built-in default that may not be enabled in your account.

## Practice & Resources

| Resource | Link |
|----------|------|
| **Practice Claude Code interactively** | [Open Terminal](https://technoscripts.com/cli/claude-code/?utm_source=github&utm_medium=repository&utm_campaign=cli-practice) |
| **Download PDF Cheatsheet** | [Get Cheatsheet](https://technoscripts.com/command-playground/cheatsheet/claude-code-commands/?utm_source=github&utm_medium=repository&utm_campaign=cheatsheet) |
| **Typing Practice** | [Type Claude Code Commands](https://technoscripts.com/command-playground/typing-practice/claude-code/?utm_source=github&utm_medium=repository&utm_campaign=typing) |
| **All 106+ CLI Tools** | [Browse Tools Directory](https://technoscripts.com/command-playground/?utm_source=github&utm_medium=repository&utm_campaign=tools-directory) |

---

*Part of the [CLI Commands Cheatsheet](../README.md) collection by [TechnoScripts](https://technoscripts.com/?utm_source=github&utm_medium=repository&utm_campaign=tool-page)*
