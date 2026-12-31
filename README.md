# wcwork-agent

Run your [Wellcrafted Work](https://app.wellcrafted.work) agent's tasks on any computer: a Linux build server, a Mac, or
a Windows PC, without the desktop app. Tasks run exactly as they do in the desktop app, with live output in your
terminal. Ctrl+C puts a running task back in the queue on that computer.

This repository only hosts the releases. Each release has one standalone file per platform; nothing else is needed
(no Node.js).

## Requirements

- [Claude Code](https://claude.com/claude-code), installed and signed in with your claude.ai account (setup can do both).
- Git, for projects whose folder on this computer is a git clone.
- Your organization has agents turned on, and your agent is on (My Settings → Agent).

## Install

**Mac or Linux**

```sh
curl -fsSL https://github.com/RebornCode/wcwork-agent/releases/latest/download/install.sh | sh
```

**Windows (PowerShell)**

```powershell
irm https://github.com/RebornCode/wcwork-agent/releases/latest/download/install.ps1 | iex
```

The script picks the file for your computer, checks its SHA-256 against the release, and installs it in
`/usr/local/bin` on a Mac or Linux (it may ask for your password; without administrator rights it uses `~/.local/bin`),
`%LOCALAPPDATA%\Programs\wcwork-agent` on Windows (no administrator rights needed). If that folder is
not on your PATH yet, it adds it (Windows) or prints the line to add. It works on Macs (Apple silicon and
Intel), Linux x64 with glibc (not Alpine), and 64-bit Windows.

To install a particular version, or into another folder:

```sh
curl -fsSL https://github.com/RebornCode/wcwork-agent/releases/latest/download/install.sh | WCWORK_AGENT_VERSION=1.2.0 sh
curl -fsSL https://github.com/RebornCode/wcwork-agent/releases/latest/download/install.sh | WCWORK_AGENT_INSTALL_DIR="$HOME/bin" sh
```

```powershell
$env:WCWORK_AGENT_VERSION='1.2.0'; irm https://github.com/RebornCode/wcwork-agent/releases/latest/download/install.ps1 | iex
$env:WCWORK_AGENT_INSTALL_DIR='C:\Tools'; irm https://github.com/RebornCode/wcwork-agent/releases/latest/download/install.ps1 | iex
```

## Install by hand

Without piping a script: download the file and `SHA256SUMS` from the
[latest release](https://github.com/RebornCode/wcwork-agent/releases/latest), check the hash, and put the file on your
PATH. The commands below stop when the hash is wrong. Just after a release, the Mac files can be missing for a
short time; use the release before it until they are there.

**Mac with Apple silicon**

```sh
curl -fLO https://github.com/RebornCode/wcwork-agent/releases/latest/download/wcwork-agent-macos-arm64
curl -fLO https://github.com/RebornCode/wcwork-agent/releases/latest/download/SHA256SUMS
grep ' wcwork-agent-macos-arm64$' SHA256SUMS | shasum -a 256 -c - &&
  chmod +x wcwork-agent-macos-arm64 &&
  sudo mkdir -p /usr/local/bin &&
  sudo mv wcwork-agent-macos-arm64 /usr/local/bin/wcwork-agent
wcwork-agent --version
```

**Mac with an Intel chip**

```sh
curl -fLO https://github.com/RebornCode/wcwork-agent/releases/latest/download/wcwork-agent-macos-x64
curl -fLO https://github.com/RebornCode/wcwork-agent/releases/latest/download/SHA256SUMS
grep ' wcwork-agent-macos-x64$' SHA256SUMS | shasum -a 256 -c - &&
  chmod +x wcwork-agent-macos-x64 &&
  sudo mkdir -p /usr/local/bin &&
  sudo mv wcwork-agent-macos-x64 /usr/local/bin/wcwork-agent
wcwork-agent --version
```

The Mac files are signed and notarized; the first run checks the notarization online.

**Linux (x64)**

```sh
curl -fLO https://github.com/RebornCode/wcwork-agent/releases/latest/download/wcwork-agent-linux-x64
curl -fLO https://github.com/RebornCode/wcwork-agent/releases/latest/download/SHA256SUMS
grep ' wcwork-agent-linux-x64$' SHA256SUMS | sha256sum -c - &&
  chmod +x wcwork-agent-linux-x64 &&
  sudo mkdir -p /usr/local/bin &&
  sudo mv wcwork-agent-linux-x64 /usr/local/bin/wcwork-agent
wcwork-agent --version
```

**Windows (PowerShell)**

```powershell
$url = 'https://github.com/RebornCode/wcwork-agent/releases/latest/download'
$dir = "$env:LOCALAPPDATA\Programs\wcwork-agent"
New-Item -ItemType Directory -Force $dir | Out-Null
$ProgressPreference = 'SilentlyContinue'   # much faster downloads in Windows PowerShell 5.1
Invoke-WebRequest -UseBasicParsing "$url/wcwork-agent-windows-x64.exe" -OutFile "$dir\wcwork-agent.new.exe"
Invoke-WebRequest -UseBasicParsing "$url/SHA256SUMS" -OutFile "$dir\SHA256SUMS"

# Only a file with the published hash is put in place:
$line = Select-String -Path "$dir\SHA256SUMS" -Pattern ' wcwork-agent-windows-x64\.exe$'
if ((Get-FileHash "$dir\wcwork-agent.new.exe").Hash -eq $line.Line.Split(' ')[0]) {
  Move-Item -Force "$dir\wcwork-agent.new.exe" "$dir\wcwork-agent.exe"
} else { Write-Warning 'The hash is wrong: delete wcwork-agent.new.exe and download it again.' }
& "$dir\wcwork-agent.exe" --version
```

Then add the folder to your PATH once (this keeps entries like `%USERPROFILE%\bin` as they are), and open a new terminal:

```powershell
$key = [Microsoft.Win32.Registry]::CurrentUser.OpenSubKey('Environment', $true)
$path = [string]$key.GetValue('Path', '', 'DoNotExpandEnvironmentNames')
$key.SetValue('Path', ($path.TrimEnd(';') + ";$dir").TrimStart(';'), 'ExpandString')
$key.Close()
# Tells Windows that the environment changed:
[Environment]::SetEnvironmentVariable('WCWORK_AGENT_PATH_CHANGED', '1', 'User')
[Environment]::SetEnvironmentVariable('WCWORK_AGENT_PATH_CHANGED', $null, 'User')
```

## Get started

```sh
wcwork-agent setup
```

Setup takes this computer to ready in seven short steps: it checks Claude Code and Git (and fixes what it can, after asking),
signs the device in, and lets you pick projects, their folders and the claude.ai connectors runs may use. At the end it can
keep running in the background. You choose from lists, so there is no code or tool name to type. Every answer is saved at
once: stop with Ctrl+C any time, and run it again to go on.

Later, run it alone to change one thing: projects and folders, connectors and allowed tools, the permission mode of agent runs,
running in the background, or your devices.

```sh
wcwork-agent         # change this computer's settings (or go on with setup)
wcwork-agent start   # run tasks in this terminal, with live output, when it doesn't run in the background
```

Nothing that lets runs do more is saved without your yes. Setup needs a terminal you can type in, and an agent run can't
open it.

### For scripts

The same, one command at a time:

```sh
wcwork-agent login                     # shows a code; approve it in the browser
wcwork-agent projects --all            # the projects you can run here
wcwork-agent project setup prj_abc123  # choose this computer's folder for it (or --no-folder)
wcwork-agent service install           # run tasks in the background, starting when you log in
wcwork-agent doctor                    # check that everything is ready
```

`wcwork-agent doctor` checks everything (Claude, Git, the connection, the sign-in, each project's folder) and prints the
exact fix for anything that isn't ready.

When a project's folder is a git clone, each task runs in its own git worktree on a `worktree-<task>` branch. In any
other folder the task works in the folder directly. A project may also need no folder at all.

## Connectors

Runs can use claude.ai connectors that you add on this computer, only in the projects you choose. `wcwork-agent setup` and
`wcwork-agent` list the ones of your account, with their tools, and can copy your choices from another of your devices. With
single commands:

```sh
wcwork-agent connector add "My Connector" --url https://example.com/mcp
wcwork-agent connector projects "My Connector" --add prj_abc123
wcwork-agent connector tools "My Connector"                     # its tools, and which say they only read
wcwork-agent connector tools "My Connector" --allow list_items  # runs may always use this one
```

Your QA approval on a task opens every tool of the project's connectors, so allow publishing or sending tools only if runs
may use them without asking. Adding a connector, a project or a tool asks you to type `yes`. Connectors need Claude Code 2.1.295
or newer, signed in with a claude.ai account (not an API key). Wellcrafted Work itself is always on and can't be added.

So that another of your devices can copy them, Wellcrafted Work stores each connector's name, its projects on this computer and its
allowed tools. It never gets addresses or sign-ins: the other device takes addresses from its own claude.ai account, or asks.

## Commands

| Command | What it does |
|---|---|
| `setup` | Set this computer up, step by step, or go on where you stopped. |
| (no command) | Change this computer's settings in a menu, or start setup when it isn't ready. |
| `login [--name <n>] [--file-credential]` | Sign this computer in. The credential goes in the OS keychain (macOS Keychain, Windows DPAPI, the Linux keyring), or a file only you can read (`--file-credential`, and on servers without a keyring). |
| `logout` | Stop a running `start` (its tasks go back to the queue) and delete the credential. Remove the device in My Settings → Agent → Your devices to retire it. |
| `projects [--all]` | The projects this computer runs, with each folder's check; `--all` adds the ones you could set up. |
| `project setup <prj_… \| name> [--folder <path> \| --no-folder]` | Set this computer's folder for a project and add it to the project's "Runs on" list. |
| `start [--quiet]` | Run tasks here. Ctrl+C puts running tasks back in the queue (twice stops at once). |
| `status` | Whether `start` is running here, its connection and live runs. |
| `stop <tsk_…>` | Stop one run: it goes back to the queue, and this computer waits 15 minutes before taking it again. |
| `approvals`, `approve <tsk_…>`, `decline <tsk_…>` | What waits for your approval. `approve`/`decline` decide a teammate's request; QA and capability approvals open in the browser. |
| `connector list [--json]` | The claude.ai connectors runs on this computer may use, with their projects. |
| `connector add <name> --url <https://…>` | Add a connector by its exact name and address on claude.ai, and list its tools. None are allowed yet. |
| `connector projects <name> [--add <prj_…>] [--remove <prj_…>]` | Choose the projects it works in. |
| `connector tools <name> [--allow <tool>] [--block <tool>]` | Show its tools, or choose the ones runs may always use. The rest wait for your QA approval. |
| `connector check <name>`, `edit <name> [--name <n>] [--url <u>]`, `remove <name>` | Refresh its tools, change its name or address, or remove it. |
| `device [set …]` | Show or change this computer's settings (name, max runs, Claude path, tags, on/off). |
| `doctor [--offline]` | Check that everything is ready, with fixes. |
| `service install \| uninstall \| status` | Run in the background as you (never as root or an administrator), starting when you log in: a launchd agent on macOS, a systemd user service on Linux, a hidden runner started at logon on Windows. On Linux, also run `sudo loginctl enable-linger $USER` so it keeps running while you are logged out. |
| `service stop \| start` | Stop the installed service (its tasks go back to the queue) until `service start` or your next login (on Linux with lingering on: the next boot), and start it again. |

Every command takes `--help`. `status`, `projects`, `doctor` and `approvals` take `--json`. Exit codes: 0 ok, 1 failure,
2 usage, 3 not signed in, 130 interrupted.

Files live in `~/Library/Application Support/wcwork-agent` (macOS), `~/.config/wcwork-agent` and
`~/.local/state/wcwork-agent` (Linux), `%APPDATA%\wcwork-agent` and `%LOCALAPPDATA%\wcwork-agent` (Windows). Set
`WCWORK_AGENT_HOME` to keep a second device's files elsewhere on the same computer.

## Updating

Run the install command again. On a Mac or Linux it upgrades the copy you have, in place. On Windows it upgrades the copy
in `%LOCALAPPDATA%\Programs\wcwork-agent`; if you installed into another folder, set `WCWORK_AGENT_INSTALL_DIR` to it
again. `wcwork-agent status` and `doctor` say when a newer
release exists, with the command. If the background service is running, the script stops it for the swap (its tasks go
back to the queue on this computer) and starts it again. A `start` in a terminal keeps running the old version until you
restart it. If anything fails, your installed copy stays as it was.

If you set `WCWORK_AGENT_HOME` when you installed the service, set it for the upgrade too, or the script doesn't see the
service as running.

By hand: `wcwork-agent service stop`, replace the file as in [Install by hand](#install-by-hand), then
`wcwork-agent service start`.

## Problems and questions

Run `wcwork-agent doctor` first. If that doesn't help, [open an issue](https://github.com/RebornCode/wcwork-agent/issues)
with the output of `wcwork-agent doctor` and `wcwork-agent --version` (neither ever contains your credential).
