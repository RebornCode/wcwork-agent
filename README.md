# wcwork-agent

Run your [Wellcrafted Work](https://app.wellcrafted.work) agent's tasks on any computer: a Linux build server, a Mac, or
a Windows PC, without the desktop app. Tasks run exactly as they do in the desktop app, with live output in your
terminal. Ctrl+C puts a running task back in the queue on that computer.

This repository only hosts the releases. Each release has one standalone file per platform; nothing else is needed
(no Node.js).

## Requirements

- [Claude Code](https://claude.com/claude-code), installed and signed in (`claude` once in a terminal).
- Git, for projects that name a GitHub repository.
- Your organization has agents turned on, and your agent is on (My Settings → Agent).

## Install

Download the file for your computer from the [latest release](https://github.com/RebornCode/wcwork-agent/releases/latest):

| Computer | File |
|---|---|
| Mac with Apple silicon | [`wcwork-agent-macos-arm64`](https://github.com/RebornCode/wcwork-agent/releases/latest/download/wcwork-agent-macos-arm64) |
| Mac with an Intel chip | [`wcwork-agent-macos-x64`](https://github.com/RebornCode/wcwork-agent/releases/latest/download/wcwork-agent-macos-x64) |
| Linux (x64) | [`wcwork-agent-linux-x64`](https://github.com/RebornCode/wcwork-agent/releases/latest/download/wcwork-agent-linux-x64) |
| Windows (x64) | [`wcwork-agent-windows-x64.exe`](https://github.com/RebornCode/wcwork-agent/releases/latest/download/wcwork-agent-windows-x64.exe) |

**Mac or Linux**

```sh
# e.g. Linux; on a Mac use wcwork-agent-macos-arm64 or wcwork-agent-macos-x64
curl -fLO https://github.com/RebornCode/wcwork-agent/releases/latest/download/wcwork-agent-linux-x64
chmod +x wcwork-agent-linux-x64
sudo mv wcwork-agent-linux-x64 /usr/local/bin/wcwork-agent
wcwork-agent --version
```

The Mac files are signed and notarized; the first run checks the notarization online.

**Windows (PowerShell)**

```powershell
mkdir "$env:LOCALAPPDATA\Programs\wcwork-agent" -Force
Invoke-WebRequest https://github.com/RebornCode/wcwork-agent/releases/latest/download/wcwork-agent-windows-x64.exe `
  -OutFile "$env:LOCALAPPDATA\Programs\wcwork-agent\wcwork-agent.exe"
# Add that folder to your PATH (Settings → System → About → Advanced system settings → Environment Variables),
# then open a new terminal:
wcwork-agent --version
```

**Check the download** (optional): each release has a `SHA256SUMS` file. `shasum -a 256 <file>` (Mac),
`sha256sum <file>` (Linux) or `Get-FileHash <file>` (Windows) must print the same value.

## Get started

```sh
wcwork-agent login                     # shows a code; approve it in the browser
wcwork-agent projects --all            # the projects you can run here
wcwork-agent project setup prj_abc123  # choose this computer's folder for it (or --no-folder)
wcwork-agent start                     # run tasks here, with live output
```

`wcwork-agent doctor` checks everything (Claude, Git, the connection, the sign-in, each project's folder) and prints the
exact fix for anything that isn't ready.

A project that names a GitHub repository needs a clone of it; each task runs in its own git worktree on a
`worktree-<task>` branch. A project with no repository can use any folder (the task works in it directly) or none.

## Commands

| Command | What it does |
|---|---|
| `login [--name <n>] [--file-credential]` | Sign this computer in. The credential goes in the OS keychain (macOS Keychain, Windows DPAPI, the Linux keyring), or a file only you can read (`--file-credential`, and on servers without a keyring). |
| `logout` | Stop a running `start` (its tasks go back to the queue) and delete the credential. Remove the device in My Settings → Agent → Your devices to retire it. |
| `projects [--all]` | The projects this computer runs, with each folder's check; `--all` adds the ones you could set up. |
| `project setup <prj_… \| name> [--folder <path> \| --no-folder]` | Set this computer's folder for a project and add it to the project's "Runs on" list. |
| `start [--quiet]` | Run tasks here. Ctrl+C puts running tasks back in the queue (twice stops at once). |
| `status` | Whether `start` is running here, its connection and live runs. |
| `stop <tsk_…>` | Stop one run: it goes back to the queue, and this computer waits 15 minutes before taking it again. |
| `approvals`, `approve <tsk_…>`, `decline <tsk_…>` | What waits for your approval. `approve`/`decline` decide a teammate's request; QA and capability approvals open in the browser. |
| `device [set …]` | Show or change this computer's settings (name, max runs, Claude path, tags, on/off). |
| `doctor [--offline]` | Check that everything is ready, with fixes. |
| `service install \| uninstall \| status` | Run in the background as you (never as root or an administrator), starting when you log in: a launchd agent on macOS, a systemd user service on Linux, a hidden runner started at logon on Windows. On Linux, also run `sudo loginctl enable-linger $USER` so it keeps running while you are logged out. |

Every command takes `--help`. `status`, `projects`, `doctor` and `approvals` take `--json`. Exit codes: 0 ok, 1 failure,
2 usage, 3 not signed in, 130 interrupted.

Files live in `~/Library/Application Support/wcwork-agent` (macOS), `~/.config/wcwork-agent` and
`~/.local/state/wcwork-agent` (Linux), `%APPDATA%\wcwork-agent` and `%LOCALAPPDATA%\wcwork-agent` (Windows). Set
`WCWORK_AGENT_HOME` to keep a second device's files elsewhere on the same computer.

## Updating

`wcwork-agent status` and `doctor` say when a newer release exists. Download the new file and replace the old one
(stop `start` or the service first: `wcwork-agent service uninstall`, then `service install` again after replacing).

## Problems and questions

Run `wcwork-agent doctor` first. If that doesn't help, [open an issue](https://github.com/RebornCode/wcwork-agent/issues)
with the output of `wcwork-agent doctor` and `wcwork-agent --version` (neither ever contains your credential).
