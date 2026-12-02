# Terminal User Interfaces (TUIs): Examples and Uses

Dec 2, 2026 · @User

A terminal user interface (TUI) is a program that runs inside a terminal window and draws a full interactive screen with text characters: panels, menus, lists, and a moving cursor, usually driven by the keyboard.

A command-line tool (CLI) takes one command and prints one answer. A TUI stays open and lets you work inside it. Claude Code and Codex CLI are examples: running `claude` or `codex` opens an interactive session in the terminal.

## Examples and what they are for

Common TUIs fall into a handful of jobs: editing, Git, monitoring, file management, containers, data, and AI agents.

| Category | Tools | What they are for |
| --- | --- | --- |
| Text editors | nano, micro, vim / Neovim, helix | Editing files in the terminal or over SSH. micro uses familiar shortcuts; vim is powerful but has a steep learning curve |
| Git | lazygit, tig | Staging, committing, branching, rebasing, and browsing commit history and diffs |
| System monitoring | btop, bottom (`btm`), Glances, htop | CPU, memory, disk, network, and process views. htop is mainly Linux/macOS |
| File managers and search | yazi, ranger, nnn, Midnight Commander, fzf | Browsing, previewing, and moving files without a mouse. fzf fuzzy-finds files, history, and branches. ranger and nnn are mainly Linux/macOS |
| Containers, cloud, servers | k9s, lazydocker, tmux, zellij | Managing Kubernetes and Docker, and splitting one terminal into panes that survive a disconnect. tmux is mainly Linux/macOS/WSL |
| Data and databases | VisiData, harlequin | Exploring CSV, JSON, and Excel files like a spreadsheet; browsing and querying SQL databases |
| AI coding agents | Claude Code, Codex CLI | Chatting with an AI that reads code, edits files, and runs commands with approval prompts |

## Which to try first on Windows

Four are practical starters for a Windows dev setup:

- **lazygit**: day-to-day Git without remembering every command.
- **fzf**: fast fuzzy search of files, command history, and branches.
- **bottom (`btm`)**: a terminal alternative to Task Manager.
- **micro**: an easier editor than vim for quick edits.

Find the package ID, then install:

```powershell
winget search lazygit
winget install -e --id <Id> --source winget
```

## Assumptions and caveats

- The tool list comes from general knowledge, not a fresh check of each tool's current Windows support or winget package ID. Confirm with `winget search <name>` before relying on one.
- Rendering depends on the terminal. Windows Terminal handles TUIs better than the legacy console, which can show garbled boxes or colors.
- Most TUIs exit with `Ctrl+C`, `q`, or `Esc`, depending on the app.
