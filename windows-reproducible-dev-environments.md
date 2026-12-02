# Reproducible Dev Environments on Windows

**Part 1: Version management, lockfiles, and reproducible machine setup**

A follow-up to *Windows Dev Environment Setup Guide* (Guide 1). Guide 1 gets tools installed so commands stop failing. This guide makes the setup **repeatable**: the same Python and Node versions per project, the same dependencies on every machine, and a machine you can rebuild from a repo.

*Draft written 2026-12-01. Sections 1 and 2 are written. Sections 3 to 6 are outlined at the end and not yet drafted.*

---

## 0. Read this first

**Who does what**

| You (human) | Scripts / tools (machine) |
|---|---|
| Decide which versions a project uses, commit the lockfiles, approve installs, click UAC prompts, test on a clean machine | `uv` and the Node version manager fetch the right versions; lockfiles pin exact dependencies; `winget` installs the tools; the bootstrap script checks the result |

**Assumptions**

- You finished Guide 1: `winget`, Git, VS Code, Node, and Python (`py`) work, and the PowerShell execution policy is set so `.ps1` files run (Guide 1, section 2.1).
- Normal (non-admin) PowerShell, Windows 10 1809+ or Windows 11.
- You work on more than one project, or want to rebuild your machine without guessing. If you only run one small script, Guide 1 is enough.

**What I did and did not verify**

- Facts about `uv`, `winget export/import/configure`, and Windows Sandbox come from the vendors' docs, linked in the sources list.
- The Node version manager comparison comes mostly from blog posts, not official docs. Treat it as a starting point and check the project pages.
- I did not run these commands on a Windows machine. Items I could not confirm are marked **(verify)**.

**Core idea: four layers, each pinned**

| Layer | What it is | How you pin it |
|---|---|---|
| 1. Machine tools | Git, VS Code, uv, fnm, etc. | `winget` list or config file (section 2) |
| 2. Language versions | Which Python and Node a project uses | `.python-version`, `.node-version` (section 1) |
| 3. Project dependencies | Libraries a project imports | `uv.lock`, `package-lock.json` (section 1) |
| 4. Settings | Shell profile, Git config, editor settings | Dotfiles in a repo (section 2.6) |

---

## 1. Version management and lockfiles

### 1.1 Why Guide 1's approach stops being enough

Guide 1 installs one global Python and one global Node. That works until:

- Project A needs Python 3.12 and project B needs 3.14.
- A teammate (or you, six months from now) runs the project and gets different library versions, so it behaves differently or breaks.
- A global install quietly changes under you after `winget upgrade --all`.

The fix has two parts: a **version manager** picks the language version per project, and a **lockfile** records the exact library versions that worked.

### 1.2 Python with uv

`uv` is a Python package, project, and version manager. If you installed it with Guide 1 (`winget install -e --id astral-sh.uv`), you have it already. Check with `uv --version`.

#### Install and manage Python versions

```powershell
uv python install              # latest Python
uv python install 3.12         # a specific version
uv python install 3.11 3.12    # several versions
uv python list                 # available and installed versions
uv python upgrade 3.12         # latest patch of one version
uv python upgrade              # upgrade all uv-managed versions
```

Behavior from uv's docs:

- By default, uv downloads a Python version automatically when a command needs one. If no Python is present, `uv venv` installs one before creating the environment.
- uv uses an existing system Python if it satisfies the request. `--no-managed-python` forces the system one.
- uv adds installed versions to PATH under **versioned names** such as `python3.15`. To also get plain `python` and `python3`, use `uv python install --default`, which the docs label experimental.

**Coexisting with Guide 1's Python:** you don't need to uninstall the winget Python. Both can coexist. For projects, call Python through `uv run` and don't depend on which `python` is first on PATH.

#### Pin a project's Python version

`.python-version` holds the project's default version, and uv uses it when creating the virtual environment. `uv init` creates this file for you. To change it later, edit the file, or use `uv python pin 3.12` **(verify with `uv python pin --help`; the pages I read didn't cover this command)**.

#### A project workflow that reproduces anywhere

```powershell
# New project
uv init my-project
cd my-project

# Add and remove dependencies
uv add requests pandas                   # updates pyproject.toml, uv.lock, and .venv
uv add 'requests==2.31.0'                # with a version constraint
uv remove pandas

# Run code in the project's environment (no activation needed)
uv run python script.py
uv run script.py

# Upgrade one package without touching the rest
uv lock --upgrade-package requests
```

What the files are:

| File | Role | Commit it? |
|---|---|---|
| `pyproject.toml` | Project metadata and dependencies; uv settings go under `[tool.uv]` | Yes |
| `.python-version` | Default Python version for the project | Yes |
| `uv.lock` | Cross-platform lockfile with exact resolved versions. Managed by uv; don't edit by hand | **Yes** |
| `.venv/` | The isolated environment, created on first `uv run`, `uv sync` or `uv lock` | No (it's rebuilt from the lockfile) |

`uv init` also creates `README.md`, `.gitignore`, and a `src/` package, and initializes a Git repository. Before each `uv run`, uv checks that the lockfile matches `pyproject.toml` and that the environment matches the lockfile.

#### Rebuild on another machine

```powershell
git clone <repo-url>
cd <repo>
uv sync            # creates .venv from uv.lock, installing the pinned Python if needed
uv run script.py
```

#### Migrate an existing `requirements.txt` project

```powershell
uv init                                  # inside the existing folder
uv add -r requirements.txt               # imports the dependencies
```

Keep the old `requirements.txt` until you've confirmed the new environment works.

#### Activation and the execution policy

You rarely need to activate. If you do, `uv sync` then `.venv\Scripts\activate` works in PowerShell, and it needs the script policy fix from Guide 1. `uv run` avoids the problem, because it uses the project environment without activation. Without `uv run`, the environment must be active.

### 1.3 Node versions

The goal is the same: each project says which Node it needs, and your machine switches to it. Three options (comparison from third-party sources; check each project's page):

| Tool | Windows support | Version file | Notes |
|---|---|---|---|
| **fnm** (Fast Node Manager) | Native | `.nvmrc`, `.node-version` | Rust binary, fast; switches via a shell hook (`--use-on-cd`). Commonly recommended for personal machines |
| **Volta** | Native | `volta` field in `package.json` | Pins Node and package managers per project through shims, so teams get identical versions without a shell hook |
| **nvm-windows** | Windows-only, separate project from Unix `nvm` | Own commands | Microsoft's Windows Node docs call it the most popular option. Uninstall any existing Node.js first to avoid PATH conflicts |

My default for a personal machine is **fnm** (it reads the same `.nvmrc` files that nvm users already have, and starts fast). For a team repo where you want Node and the package manager enforced, consider **Volta**. These recommendations come from comparison articles, not from official docs.

#### Setup with fnm

```powershell
winget install -e --id Schniz.fnm            # (verify the ID with: winget search fnm)
```

Add the shell hook to your PowerShell profile so versions switch automatically when you `cd` into a project **(verify against the fnm README for your version)**:

```powershell
Add-Content $PROFILE 'fnm env --use-on-cd --shell powershell | Out-String | Invoke-Expression'
```

Then open a new window and use it:

```powershell
fnm install --lts
fnm use lts-latest
fnm default <version>        # the version new windows start with
fnm list
```

Pin a project by putting a version in `.node-version` (or `.nvmrc`):

```powershell
Set-Content .node-version 24       # example; use the line you actually need
```

Which line is current: a mid-2026 article lists Node 24 as Active LTS, 22 as Maintenance LTS, and 26 as the Current release. LTS status changes on a schedule, so check the Node.js release page before pinning.

**Coexisting with Guide 1's Node:** if the winget `OpenJS.NodeJS.LTS` install is still present, make sure fnm's version is the one in use: `(Get-Command node).Source` and `where.exe node` show which copy wins. Once fnm works, uninstalling the winget Node removes the ambiguity.

#### Dependencies: lockfile and clean installs

```powershell
npm install <package>      # adds it and updates package-lock.json
npm ci                     # installs exactly what package-lock.json says (use on a fresh clone and in CI)
```

Commit `package.json` and `package-lock.json`. Don't commit `node_modules/`. `npm ci` is the Node equivalent of `uv sync`: it fails if the lockfile and `package.json` disagree instead of silently fixing it.

Optionally declare the Node range your project supports in `package.json`:

```json
{ "engines": { "node": ">=24" } }
```

### 1.4 What to commit, what to ignore

| Commit | Ignore (`.gitignore`) |
|---|---|
| `pyproject.toml`, `uv.lock`, `.python-version` | `.venv/` |
| `package.json`, `package-lock.json`, `.node-version` | `node_modules/` |
| Setup docs and scripts | `.env` and anything holding secrets |

### 1.5 Check that it really reproduces (stress test)

A lockfile that was never tested on a fresh checkout is a guess. Run these:

1. **Fresh clone test.** Clone the repo to a new empty folder, then `uv sync` and `uv run <entry script>`, and `npm ci` for Node projects. It must work with no manual steps.
2. **Delete and rebuild.** Delete `.venv` (or `node_modules`), rebuild from the lockfile, and re-run.
3. **Two projects, two versions.** Make one project pin Python 3.12 and another 3.14, and confirm each runs on its own version (`uv run python --version`).
4. **Drift check.** Add a dependency by editing `pyproject.toml` by hand and confirm uv refreshes the lock on the next run, instead of using a stale one.
5. **Offline surprise.** Note which commands need network access (version downloads, installs). A setup that fails halfway on a blocked network should say why.

---

## 2. Reproducible machine setup

### 2.1 The goal

If your PC died tomorrow, how long would it take to get back to a working dev machine? A reproducible setup turns that into: install Windows, clone one repo, run one script. This section covers layer 1 (machine tools) and layer 4 (settings).

Three approaches, from simplest to most capable:

| Approach | What it is | Best when |
|---|---|---|
| **A. `winget export` / `import`** | A JSON list of packages | You just want your apps back |
| **B. `winget configure`** | A YAML desired-state file (PowerShell DSC) | You also want settings applied and a way to test the state |
| **C. Your own bootstrap script** | A `.ps1` that installs, checks, and reports | You want full control and plain, readable steps |

They combine well: a repo can hold a package list, a bootstrap script that applies it, and a verification step.

### 2.2 Approach A: `winget export` and `import`

Docs: the export and import commands let you batch-install applications. They're often used to share a file with other developers or to restore your build environment.

```powershell
winget export -o packages.json                       # all installed packages winget can match
winget export -o packages.json --include-versions    # also record installed versions
winget import -i packages.json --accept-package-agreements --accept-source-agreements
```

Useful import options: `--ignore-unavailable` (don't error if a package is gone), `--ignore-versions` (install the latest instead of the recorded version), and `--no-upgrade` (skip packages already installed).

**Practical notes:**

- Export tries to capture **everything** installed. Open the JSON and **delete the entries you don't want** (games, drivers, one-off tools). A short, curated list is easier to trust and maintain.
- Apps winget can't match to a source produce a warning on export and are left out.
- Pinning versions (`--include-versions`) gives reproducibility, but old versions may disappear from the source, so imports can fail later. Decide whether you want exact versions or "latest."
- The default import is serial, so a long list takes a while, and an app that's already installed is skipped.

### 2.3 Approach B: `winget configure`

A WinGet Configuration file is a YAML file (convention: the `.winget` extension) that describes the desired state of the machine. It uses PowerShell Desired State Configuration (DSC) and is applied with `winget configure`. A project can keep its file at `./.config/configuration.winget`.

```powershell
winget configure validate -f dev-setup.winget   # is the file well-formed?
winget configure show     -f dev-setup.winget   # what will it do?
winget configure test     -f dev-setup.winget   # how far is this machine from the file?
winget configure          -f dev-setup.winget   # apply it
```

A minimal file in the older schema (0.2). **Check Microsoft's docs for the current schema before relying on it:**

```yaml
# yaml-language-server: $schema=https://aka.ms/configuration-dsc-schema/0.2
properties:
  resources:
    - resource: Microsoft.WinGet.DSC/WinGetPackage
      id: git
      directives:
        description: Install Git
      settings:
        id: Git.Git
        source: winget
    - resource: Microsoft.WinGet.DSC/WinGetPackage
      id: uv
      settings:
        id: astral-sh.uv
        source: winget
  configurationVersion: 0.2.0
```

**Things to know:**

- Requires WinGet v1.6.2631 or later. (Your earlier output showed v1.29.380.)
- Microsoft's dev blog says to install the WinGet DSC module first, from an **admin** PowerShell: `Install-Module Microsoft.WinGet.DSC -Force`. So this path isn't purely no-admin.
- There are two YAML layouts: schema 0.2 (PowerShell DSC) and DSC v3. In winget 1.29.380, `winget configure export` writes the DSC v3 layout, so don't mix files between the two layouts without checking.
- The first run is slower because winget caches the DSC modules from the PowerShell Gallery.
- Microsoft warns that configuration files and their DSC resources should be checked for trustworthiness before applying. They can change system settings. **Read any file you didn't write, line by line.**
- `winget configure test` is the useful part for reproducibility: it tells you whether a machine still matches the file.

### 2.4 Approach C: your own bootstrap script

This is Guide 1's install script, improved: driven by the package list, checks real exit codes, and ends with a pass/fail report. Save as `bootstrap.ps1` next to `packages.json` and run it from the repo folder in a normal PowerShell.

```powershell
# bootstrap.ps1 - rebuild a dev machine from packages.json, then verify.
# Run from the repo root in a NORMAL (non-admin) PowerShell.

# 1. Install the packages
winget import -i .\packages.json `
  --accept-package-agreements --accept-source-agreements `
  --no-upgrade --ignore-unavailable
if ($LASTEXITCODE -ne 0) {
  Write-Warning "winget import exited with code $LASTEXITCODE (some packages may have failed)."
}

# 2. Pick up new PATH entries without discarding this session's own
$env:Path = (($env:Path -split ';') +
  ([Environment]::GetEnvironmentVariable("Path","Machine") -split ';') +
  ([Environment]::GetEnvironmentVariable("Path","User") -split ';') |
  Where-Object { $_ } | Select-Object -Unique) -join ';'

# 3. Verify the tools you require (edit this list)
$required = 'git','code','node','py','uv','gh'
$missing  = $required | Where-Object { -not (Get-Command $_ -ErrorAction SilentlyContinue) }
if ($missing) {
  Write-Warning "Missing after bootstrap: $($missing -join ', ')"
  Write-Warning "If a tool was just installed, open a new terminal and re-run the checks."
  exit 1
}
"All required tools found."
git --version; node --version; py --version; uv --version
```

Why this shape: `winget` is a native program, so PowerShell's `$ErrorActionPreference` does not catch its failures; the script checks `$LASTEXITCODE` instead. The final check is separate from the install, so a "successful" install that left a tool off PATH is still caught.

### 2.5 Which one to pick

| Question | Answer |
|---|---|
| Just want my apps back after a reinstall | A (export/import) |
| Want to *test* whether a machine matches, and apply Windows settings too | B (configure), if you accept the DSC module setup and admin step |
| Want to read every step and add custom checks | C (script), usually on top of A |
| Sharing with a team | A or C for simplicity; B if the team already uses DSC |

My default for a personal machine: **A for the package list, C for the bootstrap and verification**. Add B only if you need the settings and drift-testing.

### 2.6 A `dev-setup` repo and your dotfiles

A small repo ties it together:

```text
dev-setup/
  README.md                  # this guide, trimmed to your choices
  packages.json              # winget export, trimmed (approach A)
  bootstrap.ps1              # install + verify (approach C)
  .config/configuration.winget   # optional (approach B)
  dotfiles/
    Microsoft.PowerShell_profile.ps1   # your profile (includes the fnm hook, System32 guard)
    .gitconfig                          # name, editor, aliases; NO secrets
```

**Dotfiles: what belongs and what doesn't**

- **Yes:** PowerShell profile, Git config (name, email, aliases, default branch), editor settings, the list of VS Code extensions (`code --list-extensions > extensions.txt`).
- **No:** tokens, SSH private keys, `.env` files, credentials, anything that grants access. Use `gh auth login` and Git Credential Manager on each machine instead of copying secrets. Keep the repo private until you've audited it for these.

Restore VS Code extensions from the list:

```powershell
Get-Content extensions.txt | ForEach-Object { code --install-extension $_ }
```

### 2.7 Test it on a clean machine: Windows Sandbox

A bootstrap you've only run on the machine that already has everything proves little. Windows Sandbox gives you a disposable, pristine Windows to run it in.

**Requirements and facts (from Microsoft's docs):**

- Supported on Windows Pro, Enterprise, Education (and Pro Education/SE). **Not on Home.** Virtualization must be enabled.
- It's off by default. Enable it from Windows Features, or from an admin PowerShell (then reboot):

```powershell
Enable-WindowsOptionalFeature -FeatureName "Containers-DisposableClientVM" -All -Online
```

- Networking is enabled by default (you need it to download packages). Only one sandbox instance runs at a time.
- When the sandbox closes, everything installed in it is deleted.

**A `.wsb` configuration file** (XML; double-click to launch). This one maps your repo read-only into the sandbox and runs the bootstrap at logon:

```xml
<Configuration>
  <Networking>Enable</Networking>
  <MappedFolders>
    <MappedFolder>
      <HostFolder>C:\Users\YOUR-NAME\projects\dev-setup</HostFolder>
      <SandboxFolder>C:\dev-setup</SandboxFolder>
      <ReadOnly>true</ReadOnly>
    </MappedFolder>
  </MappedFolders>
  <LogonCommand>
    <Command>powershell.exe -NoExit -ExecutionPolicy Bypass -File C:\dev-setup\bootstrap.ps1</Command>
  </LogonCommand>
</Configuration>
```

Notes:

- Replace `YOUR-NAME` and the path with your own. Microsoft's own sample uses `-ExecutionPolicy Bypass` in a logon command; do that **only inside the disposable sandbox**, never as a habit on your real machine.
- The sandbox starts as a fresh Windows image. **Check whether `winget` is present in it (verify).** If it isn't, the bootstrap must install App Installer first, and that is exactly the kind of gap this test is meant to find.
- A fresh sandbox has no admin-approved tools, no PATH extras, and no execution-policy changes, so it shows the first-run experience a new teammate would get.

**If you're on Windows Home** (no Sandbox): use a virtual machine (VirtualBox, for example), a second Windows user account (tests the per-user parts only, since machine-wide installs are shared), or a spare PC.

### 2.8 Stress-test the setup (adversarial checks)

Run these in the sandbox or VM, not on your daily machine:

| Test | What it proves |
|---|---|
| Run `bootstrap.ps1` **twice** | It's idempotent: the second run changes nothing and still passes |
| Run with **network disabled** (`<Networking>Disable</Networking>`) | Failure is loud and clear instead of a silent half-install |
| Remove one package ID from `packages.json` to something invalid | `--ignore-unavailable` and the missing-tool check behave as expected |
| Run as a **non-admin** user | No step secretly needs elevation |
| Run from a path with **spaces** | Quoting is correct |
| Open a **new terminal** after the run | PATH changes persisted, not just the current session |
| Deliberately leave **one required tool off** the list | The verification step catches it |

If any of these fail, fix the script and re-run the whole test from a fresh sandbox. A setup that only works on the second try isn't reproducible.

---

## Outline of the remaining sections (not yet drafted)

3. **Isolated environments: WSL2 and dev containers.** When to use Linux inside Windows, keeping projects on the Linux filesystem for speed, VS Code remote workflows, `.devcontainer` so a project defines its own environment.
4. **Automation and quality gates.** Task runner (`just`, Task, or a Makefile), `pre-commit`, linters and formatters, GitHub Actions that mirror the local setup.
5. **Security and supply chain.** Secrets handling, Git Credential Manager and `gh auth`, SSH keys, dependency auditing (`pip-audit`, `npm audit`), checking installers instead of blind `curl | iex`, and least privilege.
6. **Working with AI agents in a reproducible environment.** `CLAUDE.md` or `AGENTS.md` that tells the agent how to run, test, and install; permission allowlists; running agents inside a container or sandbox; why a predictable environment makes agents more reliable.

---

## Sources

- uv: projects guide: <https://docs.astral.sh/uv/guides/projects/>
- uv: installing Python: <https://docs.astral.sh/uv/guides/install-python/>
- WinGet configuration overview: <https://learn.microsoft.com/windows/package-manager/configuration>
- Creating a WinGet configuration file: <https://learn.microsoft.com/windows/package-manager/configuration/create>
- `winget configure` command: <https://learn.microsoft.com/windows/package-manager/winget/configure>
- `winget export`: <https://learn.microsoft.com/windows/package-manager/winget/export>
- `winget import`: <https://learn.microsoft.com/windows/package-manager/winget/import>
- WinGet Configuration (Microsoft developer blog, Feb 2026): <https://developer.microsoft.com/blog/winget-configuration-set-up-your-dev-machine-in-one-command/>
- Windows Sandbox overview and requirements: <https://learn.microsoft.com/windows/security/application-security/application-isolation/windows-sandbox/>
- Windows Sandbox `.wsb` configuration: <https://learn.microsoft.com/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-configure-using-wsb-file>
- Microsoft Learn: Node.js on native Windows: <https://learn.microsoft.com/windows/nodejs/setup-on-windows>
- Node version manager comparisons (third-party, secondary): <https://www.deployhq.com/guides/node-version-managers>, <https://techearl.com/nvm-vs-fnm-vs-volta>
- nvm-windows notes (third-party): <https://dev.to/zsevic/node-version-manager-nvm-for-windows-50e6>
