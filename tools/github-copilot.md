# GitHub Copilot Commands Cheatsheet

> GitHub Copilot is an AI-powered coding assistant. Get intelligent command suggestions in the CLI.

## Quick Reference

> **Preview**: This is a curated selection of key commands. Explore the full command list with examples, practice exercises, and more on [Command Playground](https://technoscripts.com/command-playground/?utm_source=github&utm_medium=repository&utm_campaign=explore-all).

| Command | Description |
|---------|-------------|
| `copilot` | Start GitHub Copilot CLI |
| `copilot -p` | Run with a specific prompt |
| `copilot --prompt` | Provide a prompt for suggestions |
| `--allow-all-tools` | Allow all available tools |
| `--allow-tool` | Allow a specific tool |
| `--deny-tool` | Deny a specific tool |
| `/model` | Switch the AI model |
| `/feedback` | Provide feedback on suggestions |
| `/mcp` | Manage MCP server connections |
| `copilot mcp add` | Register an MCP server from the shell |
| `/mcp add` | Add an MCP server from inside a session |
| `/agent` | Pick from the available custom agents |
| `--agent=NAME` | Start on a specific custom agent |
| `copilot --cloud` | Run the session in the cloud |
| `--allow-all` | Enable all permissions at once |
| `--yolo` | Documented alias for `--allow-all` |
| `/sandbox enable` | Turn on local sandboxing |
| `/every` | Schedule a prompt to repeat at an interval |
| `/after` | Schedule a one-shot prompt after a delay |
| `/compact` | Compress conversation history to free context |
| `/context` | Show how the session context is being used |
| `/usage` | Report your usage |
| `/add-dir` | Add another directory to the session |
| `/settings` | Read or change a setting in place |
| `Shift+Tab` | Cycle in and out of plan mode |
| `/explain` | Explain selected code in VS Code |
| `/fix` | Fix issues in selected code |
| `/tests` | Generate tests for selected code |
| `/doc` | Generate documentation for code |
| `/clear` | Clear the chat conversation |
| `/new` | Create a new file from description |
| `/newNotebook` | Create a new Jupyter notebook |
| `/help` | Show Copilot help information |
| `/fixTestFailure` | Fix a failing test |
| `/setupTests` | Set up testing framework |
| `/search` | Search the codebase |
| `/startDebugging` | Start a debugging session |
| `@workspace` | Reference the entire workspace |
| `@vscode` | Ask about VS Code features |
| `@terminal` | Reference terminal context |
| `@github` | Query GitHub data and repos |
| `@azure` | Interact with Azure services |
| `#file` | Reference a specific file |
| `#selection` | Reference selected code |
| `#codebase` | Reference the entire codebase |
| `#changes` | Reference recent code changes |
| `#problems` | Reference current problems |
| `#terminalLastCommand` | Reference last terminal command |
| `#terminalSelection` | Reference terminal selection |
| `#testFailure` | Reference a test failure |
| `#fetch` | Fetch content from a URL |
| `#githubRepo` | Reference a GitHub repository |
| `#usages` | Reference symbol usages |
| `#sym` | Reference a code symbol |
| `Tab` | Accept an inline suggestion |
| `Esc` | Dismiss an inline suggestion |
| `Alt+]` | Show the next suggestion |
| `Alt+[` | Show the previous suggestion |
| `Alt+\` | Trigger an inline suggestion |
| `Ctrl+Enter` | Open completions panel |
| `Ctrl+I` | Open inline chat |
| `Ctrl+Alt+I` | Open the chat panel |
| `Ctrl+Shift+I` | Toggle Copilot edits panel |
| `Ctrl+Shift+Alt+L` | Toggle Copilot completions |
| `F2` | Rename symbol with Copilot |
| `Ctrl+Alt+.` | Quick actions menu |
| `Accept Suggestion` | Accept the current inline suggestion |
| `Dismiss Suggestion` | Dismiss the current suggestion |
| `Next Suggestion` | Cycle to the next suggestion |
| `Previous Suggestion` | Cycle to the previous suggestion |
| `Trigger Suggestion` | Manually trigger a suggestion |
| `Accept Word` | Accept the next word only |
| `Accept Line` | Accept the next line only |
| `Open Completions Panel` | View all available completions |
| `/clear (web)` | Clear chat on GitHub.com |
| `/delete` | Delete a chat conversation |
| `/new (web)` | Start new chat on GitHub.com |
| `/rename` | Rename a chat conversation |
| `create_branch` | Create a branch via Copilot |
| `create_or_update_file` | Create or update a file |
| `push_files` | Push files to a repository |
| `merge_pull_request` | Merge a pull request |
| `get_me` | Get current user information |
| `search_users` | Search for GitHub users |
| `/explain (VS)` | Explain code in Visual Studio |
| `/fix (VS)` | Fix code in Visual Studio |
| `/tests (VS)` | Generate tests in Visual Studio |
| `/doc (VS)` | Generate docs in Visual Studio |
| `/optimize` | Optimize code performance |
| `/help (VS)` | Show help in Visual Studio |
| `/explain (JetBrains)` | Explain code in JetBrains IDEs |
| `/fix (JetBrains)` | Fix code in JetBrains IDEs |
| `/tests (JetBrains)` | Generate tests in JetBrains IDEs |
| `/help (JetBrains)` | Show help in JetBrains IDEs |
| `Ask Agent` | Ask Copilot agent a question |
| `Edit Agent` | Use agent for code editing |
| `Agent Mode` | Enable full agent mode |
| `Plan Agent` | Create a plan with agent |

## Practice & Resources

| Resource | Link |
|----------|------|
| **Practice GitHub Copilot interactively** | [Open Terminal](https://technoscripts.com/cli/github-copilot/?utm_source=github&utm_medium=repository&utm_campaign=cli-practice) |
| **Download PDF Cheatsheet** | [Get Cheatsheet](https://technoscripts.com/command-playground/cheatsheet/github-copilot-commands/?utm_source=github&utm_medium=repository&utm_campaign=cheatsheet) |
| **Typing Practice** | [Type GitHub Copilot Commands](https://technoscripts.com/command-playground/typing-practice/github-copilot/?utm_source=github&utm_medium=repository&utm_campaign=typing) |
| **All 106+ CLI Tools** | [Browse Tools Directory](https://technoscripts.com/command-playground/?utm_source=github&utm_medium=repository&utm_campaign=tools-directory) |

---

*Part of the [CLI Commands Cheatsheet](../README.md) collection by [TechnoScripts](https://technoscripts.com/?utm_source=github&utm_medium=repository&utm_campaign=tool-page)*
