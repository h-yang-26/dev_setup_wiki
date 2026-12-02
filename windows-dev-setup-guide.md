# Windows Dev Environment Setup Guide

Install and verify common dev tools (Python, Node.js, Git, VS Code, and more) on Windows, so that running commands locally doesn't fail with "not found" or "not recognized" errors. It also covers the Claude Code and OpenAI Codex command-line agents.

*Written 2026-12-01. Package IDs and install commands change over time, so verify against the linked docs if something fails.*

---

## 0. Read this first

**Who does what**

| You (human) | Scripts / agents (machine) |
|---|---|
| Open a normal PowerShell, paste commands, click UAC (admin) prompts, log in to accounts, approve agent commands | Check what's installed, install what's missing, verify versions |

**Assumptions**

- Windows 10 1809+ or Windows 11, with `winget` available (it ships with current Windows; check with `winget --version`).
- A normal (non-admin) PowerShell window. Elevate only for the few installs that require it (Tier 3).
- Windows PowerShell 5.1 is the default shell. PowerShell 7 (`pwsh`) is optional.
- You don't need every language. Install only what your projects use.

**Core principle:** install *tools* globally, per-user. Install *libraries* per project (virtual environment or `node_modules`).

---

## 1. Check what's already installed

Paste this block. Missing tools print `NOT FOUND`.

```powershell
$checks = [ordered]@{
  winget = "winget --version"
  git    = "git --version"
  node   = "node --version"
  npm    = "npm.cmd --version"          # .cmd avoids the PowerShell script-policy block
  python = "py --version"               # 'py' is the reliable launcher
  pip    = "py -m pip --version"
  code   = "code --version"
  gh     = "gh --version"
  uv     = "uv --version"
  java   = "java -version"
  go     = "go version"
  rustc  = "rustc --version"
  cargo  = "cargo --version"
  dotnet = "dotnet --version"
  cmake  = "cmake --version"
  docker = "docker --version"
  wsl    = "wsl --version"
}
foreach ($t in $checks.Keys) {
  $out = try { (Invoke-Expression $checks[$t] 2>&1 | Select-Object -First 1) } catch { $null }
  if ($out -and $out -notmatch "not recognized|CommandNotFound") { "{0,-8} {1}" -f $t, $out }
  else { "{0,-8} NOT FOUND" -f $t }
}
```

Check a single tool: `where.exe node` shows which copy is picked up (useful for duplicates).

> A false `NOT FOUND` for `npm` almost always means the script execution policy blocked `npm.ps1`, not that npm is missing. The check above uses `npm.cmd` to avoid that.

---

## 2. Fix the common blockers first

Most "not found / invalid" errors come from these, not from missing software.

### 2.1 PowerShell script execution policy (npm, activate scripts, profiles)

Symptom: *"running scripts is disabled on this system"*, or `npm` not found while `node` works.

```powershell
Get-ExecutionPolicy -List
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned    # run once; no admin needed
```

On a default Windows client the policy is usually `Restricted`, which blocks every `.ps1` file: `npm.ps1`, venv `Activate.ps1`, and your PowerShell profile. If `Get-ExecutionPolicy -List` shows a value under `MachinePolicy` or `UserPolicy`, Group Policy controls it and your change won't stick (see "Managed or corporate machines" in section 9).

### 2.2 Python Microsoft Store stub

Symptom: typing `python` opens the Microsoft Store, or `where.exe python` points to `...\WindowsApps\python.exe`.

- Install Python for real (section 4) and use the `py` launcher.
- Optionally disable the stub: Settings → Apps → Advanced app settings → App execution aliases → turn off `python.exe` / `python3.exe`.

### 2.3 PATH not refreshed after an install

Symptom: a tool you just installed is "not recognized".

- Open a **new** terminal window, or refresh PATH in the current session. This version *adds* any missing Machine/User entries and keeps what the session already has (such as an active venv or a portable tool), instead of overwriting PATH:

```powershell
$env:Path = (($env:Path -split ';') + ([Environment]::GetEnvironmentVariable("Path","Machine") -split ';') + ([Environment]::GetEnvironmentVariable("Path","User") -split ';') | Where-Object { $_ } | Select-Object -Unique) -join ';'
```

Add a folder to your user PATH permanently (example: Claude Code's folder):

```powershell
$bin = "$env:USERPROFILE\.local\bin"
$p = [Environment]::GetEnvironmentVariable("Path","User")
if (($p -split ';') -notcontains $bin) {
  [Environment]::SetEnvironmentVariable("Path", ($p.TrimEnd(';') + ";" + $bin), "User")
}
```

Then open a new terminal.

### 2.4 PowerShell opens in `C:\Windows\System32`

Elevated ("Run as administrator") shells start there by default. A non-admin window can also start there when launched from the Windows search box, because the new process inherits the launcher's working directory. In the legacy console (not Windows Terminal), Windows Terminal's "Starting directory" setting doesn't apply.

Check which case you're in:

```powershell
# Admin?
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
# Windows Terminal? (prints a GUID if yes, blank if the legacy console)
$env:WT_SESSION
```

Reliable fix (works however the window was launched; applies to Windows PowerShell 5.1's profile):

```powershell
if (-not (Test-Path $PROFILE)) { New-Item -Force $PROFILE | Out-Null }
Add-Content $PROFILE 'if ($PWD.Path -eq "$env:WINDIR\System32") { Set-Location ~ }'
```

The profile is itself a `.ps1` file, so it only runs if the execution policy allows scripts (section 2.1). If new windows show a red error when they open, fix the policy first.

**Never start an AI coding agent (or run scripts) from System32.** See section 8.

---

## 3. Which tools to install (tiers)

| Tier | Tools | When |
|---|---|---|
| **1: Core** | Git, VS Code, Node.js (LTS), Python (`py`), GitHub CLI (`gh`), uv, PowerShell 7 | Most people |
| **2: Optional languages** | Java JDK, Go, Rust (rustup), .NET SDK | Only if a project or tool needs that language |
| **3: Heavy / admin** | CMake, Visual Studio C++ Build Tools, WSL, Docker Desktop | Only when you hit a specific need |

### What each is for

| Tool | Used for |
|---|---|
| Git | Version control |
| VS Code | Code editor |
| Node.js (+ npm) | Run JavaScript outside the browser; JS packages |
| Python (`py`, pip) | Scripting, data, automation |
| GitHub CLI (`gh`) | Repos, pull requests, GitHub login from the terminal |
| uv | Fast Python package and environment manager (optional) |
| PowerShell 7 | A newer shell than the built-in 5.1 |
| Java (JDK) | Enterprise backends, Android, big-data tools (Spark, Kafka) and build tools; many data tools quietly need it |
| Go | Cloud/backend services and CLI tools (Docker and Kubernetes are written in it) |
| Rust (cargo) | Systems/performance software; many fast modern tools (uv, ripgrep) |
| .NET SDK | C#/F#, Windows and enterprise apps, ASP.NET web APIs |
| CMake / VS Build Tools | Compiling C/C++ and native Python/Node packages |
| WSL | A Linux environment inside Windows |
| Docker Desktop | Containers (needs WSL or virtualization; has licensing terms for companies) |

---

## 4. The plain install script (Tiers 1 and 2)

Paste into a **normal (non-admin)** PowerShell window. Pasting avoids the script execution policy. It installs only what's missing. Delete lines for tools you don't need (Tier 2 is the last four entries).

```powershell
function Test-Tool($cmd) {
  # 'dotnet' can exist as a runtime-only host with no SDK, so check for an SDK explicitly
  if ($cmd -eq 'dotnet') { return ([bool](Get-Command dotnet -ErrorAction SilentlyContinue)) -and ([bool](& dotnet --list-sdks 2>$null)) }
  [bool](Get-Command $cmd -ErrorAction SilentlyContinue)
}

$tools = @(
  # Tier 1: core
  @{ Cmd='git';    Id='Git.Git' },
  @{ Cmd='code';   Id='Microsoft.VisualStudioCode' },
  @{ Cmd='node';   Id='OpenJS.NodeJS.LTS' },
  @{ Cmd='py';     Id='Python.Python.3.13' },   # conservative default; newer versions exist (see note below)
  @{ Cmd='gh';     Id='GitHub.cli' },
  @{ Cmd='uv';     Id='astral-sh.uv' },
  @{ Cmd='pwsh';   Id='Microsoft.PowerShell' },
  # Tier 2: optional languages
  @{ Cmd='java';   Id='EclipseAdoptium.Temurin.21.JDK' },
  @{ Cmd='go';     Id='GoLang.Go' },
  @{ Cmd='rustup'; Id='Rustlang.Rustup' },
  @{ Cmd='dotnet'; Id='Microsoft.DotNet.SDK.10' }
)

foreach ($t in $tools) {
  if (Test-Tool $t.Cmd) { "OK        $($t.Cmd)"; continue }
  "INSTALL   $($t.Cmd)  ($($t.Id))"
  winget install -e --id $t.Id --source winget --accept-package-agreements --accept-source-agreements
}

# Pick up new PATH entries in this session
$env:Path = (($env:Path -split ';') + ([Environment]::GetEnvironmentVariable("Path","Machine") -split ';') + ([Environment]::GetEnvironmentVariable("Path","User") -split ';') | Where-Object { $_ } | Select-Object -Unique) -join ';'

"--- versions ---"
git --version; node --version; npm.cmd --version
py --version; py -m pip --version; code --version | Select-Object -First 1
gh --version | Select-Object -First 1; uv --version
java --version | Select-Object -First 1; go version; dotnet --version
rustup --version
```

Notes:

- If a package ID says "No package found", run `winget search <name>`. IDs change over time (especially version-pinned ones like Python, JDK, .NET). (Note: Replace `<name>` completely without typing the `<` and `>` angle brackets—for example, `winget search firefox`.)
- `--source winget` is deliberate. With `-e` alone, winget also searches the Microsoft Store (`msstore`) source. If that source can't be reached (DNS error `0x80072ee7`), winget stops with "found among the working sources, please specify one using --source", and the package isn't installed. Pinning the source avoids that and avoids the Store agreement prompt.
- Rust: if `rustc --version` fails afterward, run `rustup default stable`. On Windows the default Rust toolchain also needs the Visual Studio C++ Build Tools (Tier 3) to link programs; without them `cargo build` fails with a `link.exe not found` error.
- .NET: a `dotnet` command can exist without an SDK (runtime only). The script checks for an SDK explicitly, but if `dotnet --version` still says "No .NET SDKs were found", install `Microsoft.DotNet.SDK.10`.
- Red text from `java -version` in Windows PowerShell 5.1 is a quirk: Java writes its version to the error stream, and `2>&1` makes PowerShell display it as an error. Java is fine. `java --version` (two dashes) writes to normal output and avoids it.
- Some packages trigger a UAC prompt. You click it. The script doesn't elevate.
- **Python version:** the script pins 3.13 as a conservative default, because it is the safest match for library wheels. Newer releases are available on winget (for example `Python.Python.3.14`, which OpenAI's Windows docs list). To see what's current, run `winget search Python.Python`, then swap the ID in the script. Only one `py` launcher is needed; several versions can sit side by side (`py -0` lists them, `py -3.14` picks one).
- Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once (section 2.1) so plain `npm` works.

### Install one tool by hand

```powershell
winget install -e --id OpenJS.NodeJS.LTS
winget install -e --id Python.Python.3.13
winget install -e --id GitHub.cli
winget search <name>                  # find an ID
```

### Tier 3: heavy / admin installs

| Tool | Command | Notes |
|---|---|---|
| CMake | `winget install -e --id Kitware.CMake` | C/C++ builds only |
| C++ Build Tools | `winget install -e --id Microsoft.VisualStudio.2022.BuildTools --override "--wait --passive --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"` | Several GB. Fixes "Microsoft Visual C++ required" errors when a package compiles native code |
| WSL | `wsl --install` | Admin + reboot |
| Docker Desktop | `winget install -e --id Docker.DockerDesktop` | Large; needs WSL/virtualization |

---

## 5. Update and uninstall

```powershell
winget list                                  # what winget knows about
winget upgrade                               # show available updates
winget upgrade -e --id OpenJS.NodeJS.LTS     # update one
winget upgrade --all                         # update everything
winget uninstall -e --id <Id>
```

`winget upgrade --all` can jump major versions. Skip it on machines where project toolchains are pinned.

---

## 6. Libraries go per project

### Python (virtual environment per project)

```powershell
cd C:\path\to\project
py -m venv .venv
.\.venv\Scripts\Activate.ps1                # needs the execution policy fix (2.1)
python -m pip install --upgrade pip
pip install requests pandas
pip freeze > requirements.txt
# Later / on another machine:
pip install -r requirements.txt
pip show pandas                              # check one package + version
py -0                                        # list installed Python versions
```

Activation isn't required. To work without it (and without touching the execution policy), call the venv's interpreter directly:

```powershell
.\.venv\Scripts\python.exe -m pip install requests pandas
.\.venv\Scripts\python.exe script.py
```

With uv (optional, faster): `uv venv; uv pip install pandas`.

### Node

```powershell
npm init -y
npm install <package>                        # local to the project (node_modules)
npm install -D typescript                    # dev dependency
npm list -g --depth=0                        # global packages
npm install -g <cli-tool>                    # only for standalone CLI tools
```

### Other ecosystems

```powershell
rustup update; cargo install <crate>
go install <module>@latest
dotnet --list-sdks; dotnet tool install -g <tool>
```

**Rule of thumb:** global installs for CLI tools only. Libraries in a per-project venv or `node_modules` avoid version conflicts between projects.

---

## 7. VS Code extensions and Git setup

```powershell
code --list-extensions
code --install-extension ms-python.python
code --install-extension ms-toolsai.jupyter
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
code --install-extension ms-vscode-remote.remote-wsl
code --install-extension ms-azuretools.vscode-docker
code --install-extension eamodio.gitlens
```

First-time Git:

```powershell
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
gh auth login
```

---

## 8. AI coding agents in the terminal

Both agents run shell commands, so they can install packages and libraries on your behalf. You approve what they run.

### 8.1 Claude Code (Anthropic)

Install (PowerShell, no admin needed):

```powershell
irm https://claude.ai/install.ps1 | iex
```

Other options: `winget install Anthropic.ClaudeCode` (no auto-update; run `winget upgrade Anthropic.ClaudeCode`), or `npm install -g @anthropic-ai/claude-code@latest` (needs Node 22+). The native installer is the recommended route.

After install:

1. Add `%USERPROFILE%\.local\bin` to your user PATH if the installer warns it's missing (section 2.3), then open a new terminal.
2. Verify: `claude --version`; for diagnostics, `claude doctor`.
3. Log in by running `claude` and following the browser prompts. A Pro, Max, Team, Enterprise or Console account is required (the free claude.ai plan doesn't include it).
4. Git for Windows is optional but recommended: with it Claude Code can use Git Bash; without it, it uses PowerShell as its shell tool.

Installs are per-user: the binary is under `%USERPROFILE%\.local\bin`, settings and history under `%USERPROFILE%\.claude`. Another Windows account needs its own install and login.

Docs: <https://code.claude.com/docs/en/setup>

### 8.2 Codex CLI (OpenAI, "ChatGPT's CLI")

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
codex --version
codex                                        # first run asks you to sign in
```

Alternative: `npm install -g @openai/codex`. Codex runs natively on Windows (with a sandbox) or inside WSL2. Update by re-running the installer or `npm install -g @openai/codex@latest`.

Docs: <https://developers.openai.com/codex/app/windows>

### 8.3 Safe-use rules for both

- **Start the agent in a project folder, never in `C:\Windows\System32` or your whole home folder.** The launch folder is its workspace, so it can read and edit files there.
- Use a **normal, non-admin** PowerShell. Use admin only for specific system-wide installs.
- Read each command before approving it. Avoid blanket "always allow" settings at first.
- Agents can't click UAC prompts. You do.

```powershell
mkdir $env:USERPROFILE\projects\env-setup
cd $env:USERPROFILE\projects\env-setup
claude
```

### 8.4 Prompt: have Claude Code set up Python and Node

Use only if you'd rather have the agent do it than run the section 4 script. Start `claude` in an empty project folder, then paste:

```text
Set up a Python and Node.js development environment on this Windows machine (Windows PowerShell 5.1, normal non-admin user). Work only inside this project folder, except for the user-scope installs listed below.

KNOWN STATE (verify, don't assume): check which of node, npm, git, winget, VS Code and Python are installed. `npm` may fail because PowerShell blocks npm.ps1 (script execution policy). Python may be missing or only the Microsoft Store stub.

RULES
- Check what exists before installing anything. Don't reinstall what already works.
- Never use admin/elevation, sudo, or edit the system (Machine) PATH. User-scope only. If something needs UAC or admin, stop and tell me what it is and why.
- Show me each command before running it, and ask before any install or any change to settings, execution policy, or PATH.
- After an install, refresh PATH in this session instead of asking me to restart:
  $env:Path = (($env:Path -split ';') + ([Environment]::GetEnvironmentVariable("Path","Machine") -split ';') + ([Environment]::GetEnvironmentVariable("Path","User") -split ';') | Where-Object { $_ } | Select-Object -Unique) -join ';'
- Prefer plain, deterministic tools (winget, py, venv, npm) over extra frameworks. No unnecessary tools.

STEPS
1. Diagnose: run `node --version`, `npm.cmd --version`, `Get-ExecutionPolicy -List`, `where.exe python`, `where.exe py`, `winget --version`. Summarize in a short table.
2. npm: if `npm.cmd` works but `npm` is blocked by policy, propose `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` and ask me before applying. If npm is truly missing, propose `winget install -e --id OpenJS.NodeJS.LTS`.
3. Python: if no real Python exists (or only the Store stub), propose `winget install -e --id Python.Python.3.13 --scope user` (fall back to without --scope if winget rejects it), then verify `py --version` and `py -m pip --version`.
4. Python test project in .\py-test: create a venv (`py -m venv .venv`). Do NOT rely on Activate.ps1 (the execution policy may block it); call the venv interpreter directly: `.\.venv\Scripts\python.exe -m pip install --upgrade pip`, then `.\.venv\Scripts\python.exe -m pip install requests pandas`. Write a small script that imports both and prints their versions plus one pandas operation, run it with `.\.venv\Scripts\python.exe`, and save `requirements.txt` with `.\.venv\Scripts\python.exe -m pip freeze`.
5. Node test project in .\node-test: `npm init -y`, install `typescript` as a dev dependency, write a tiny script, run it, and confirm `package.json` and `package-lock.json` exist.
6. Stress test: re-run the checks from a fresh `powershell -NoProfile` process (to confirm PATH persisted, not just this session), and confirm that deleting `.venv` and recreating it from `requirements.txt` works.
7. Final report: a table of tool / version / install location / status; every change made outside this folder (execution policy, PATH, installs); and anything that still needs a manual step from me. Do not claim success for any step you did not actually verify by running it.

Ask me only if a decision blocks you; otherwise proceed with these defaults.
```

The `py-test` and `node-test` folders are throwaways. Delete them afterward.

---

## 9. Troubleshooting: "not found / not recognized"

| Symptom | Likely cause | Fix |
|---|---|---|
| Tool just installed but "not recognized" | Terminal opened before install | New terminal, or refresh PATH (2.3) |
| `npm` fails but `node` works | Script execution policy blocks `npm.ps1` | `npm.cmd`, or `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` (2.1) |
| `python` opens Microsoft Store | Store stub alias | Install Python; use `py`; disable alias (2.2) |
| `claude` not recognized | `%USERPROFILE%\.local\bin` not on PATH | Add it to user PATH (2.3) |
| `Activate.ps1` blocked | Execution policy | Same as above, or skip activation and call `.venv\Scripts\python.exe` directly (section 6) |
| Build error "Microsoft Visual C++ required" | Native package needs a compiler | Install VS C++ Build Tools (Tier 3) |
| `java: command not found` in a data tool | Tool needs a JDK | Install Temurin JDK (Tier 2) |
| `rustc` not found after Rustup | No default toolchain | `rustup default stable` |
| winget "No package found" | ID changed | `winget search <name>` |
| winget: "Failed when searching source: msstore" / "found among the working sources" | Store source unreachable; `-e` also queries it | Re-run with `--source winget` |
| `dotnet`: "No .NET SDKs were found" | Only the runtime/host is installed | `winget install -e --id Microsoft.DotNet.SDK.10 --source winget` |
| Red `NativeCommandError` from `java -version` | PowerShell 5.1 shows stderr as errors | Harmless; use `java --version` |
| Shell starts in System32 | Elevated, or inherited working directory | Profile guard (2.4) |
| Install fails on a work PC | Policy blocks winget, installers, or remote scripts | See "Managed or corporate machines" below |

### Managed or corporate machines

Work PCs often add controls this guide doesn't assume. Any of these can fail even when you follow the steps exactly:

- `winget` may be disabled or limited to an approved catalog.
- Remote-script installs (`irm ... | iex`, used for Claude Code and Codex in section 8) are commonly blocked by endpoint protection or application control (for example AppLocker or Defender policies).
- `Set-ExecutionPolicy` can be overridden by Group Policy. A value under `MachinePolicy` or `UserPolicy` in `Get-ExecutionPolicy -List` means your change won't stick.
- Network filtering can block package registries, so `pip` and `npm` installs fail.
- Company policy may restrict AI coding agents or what code and data you may expose to them.

What to do: check your company's policy first, use the approved software portal where there is one, and ask IT. Where agents are permitted but the script installer is blocked, the other documented routes are `winget install Anthropic.ClaudeCode` or the npm packages (sections 8.1 and 8.2). Don't try to bypass or weaken endpoint protection yourself. Those controls belong to IT, and working around them can violate policy.

---

## 10. Cloud agents vs. your local machine

Cloud agent sandboxes usually install libraries (`pip`, `npm`) without help, because the registries are reachable and there's no UAC. A human is still needed for:

- Blocked network domains (sandboxes often allow only standard registries and GitHub).
- Credentials, accounts, licensed or private software.
- GUI installers, GPU or driver setup.
- Command approvals, depending on configuration.
- Very large installs (time/disk/memory limits).

Cloud installs usually last only for the session, so put the setup in the project (`requirements.txt`, lockfile, or a setup script) so a fresh session can reproduce it. Your local machine keeps installs permanently but is subject to UAC and the execution policy.

---

## Appendix: quick reference

```powershell
# Check
winget --version; git --version; node --version; npm.cmd --version; py --version; code --version

# Install one thing
winget install -e --id <Id>

# Refresh PATH in this session
$env:Path = (($env:Path -split ';') + ([Environment]::GetEnvironmentVariable("Path","Machine") -split ';') + ([Environment]::GetEnvironmentVariable("Path","User") -split ';') | Where-Object { $_ } | Select-Object -Unique) -join ';'

# Per-project Python
py -m venv .venv; .\.venv\Scripts\Activate.ps1; pip install -r requirements.txt

# Update everything (use with care)
winget upgrade --all
```

**Sources**

- Claude Code setup: <https://code.claude.com/docs/en/setup>
- Codex on Windows: <https://developers.openai.com/codex/app/windows>
- Codex CLI repository README: <https://github.com/openai/codex>
