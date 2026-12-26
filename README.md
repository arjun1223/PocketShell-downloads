<p align="center">
  <img src="assets/icon.png" width="112" alt="PocketShell app icon">
</p>
<h1 align="center">PocketShell</h1>
<p align="center">Your favorite terminal commands, one click away in the Mac menu bar.</p>
<p align="center">
  <a href="https://github.com/arjun1223/PocketShell-downloads/releases/latest"><img alt="Download PocketShell for macOS" src="https://img.shields.io/badge/Download_for_macOS-Apple_silicon-299F69?style=for-the-badge&amp;logo=apple&amp;logoColor=white"></a>
</p>
<p align="center">macOS 15+ · Apple silicon · No account required</p>

## Screenshots

| KeepAlive | Settings |
| --- | --- |
| <img src="assets/keepalive.png" width="315" alt="KeepAlive timer and activation controls"> | <img src="assets/settings.png" width="410" alt="PocketShell settings and session options"> |

## Download and install

1. Download **PocketShell-1.2-arm64.dmg** from the [latest release](https://github.com/arjun1223/PocketShell-downloads/releases/latest).
2. Open the DMG and drag **PocketShell.app** into **Applications**.
3. Eject the disk image, open PocketShell, and click its prompt icon in the menu bar.

This build requires macOS 15 or later on Apple silicon. It is ad hoc signed, so Gatekeeper may block the first launch. The release includes a SHA-256 checksum for the DMG.

## Features

| Feature | What you get |
| --- | --- |
| Saved commands | Add commands with a name and working folder, then run them from the menu bar. |
| Running Now | See what’s running, inspect output, and stop commands individually. |
| Mini terminal | Use an interactive shell, then continue the same session in Terminal.app. |
| KeepAlive | Run tasks with the lid closed for a set duration. Each activation shows a warning and requires administrator approval. |
| Create with AI | Copy a Mac-specific prompt, then preview and save the command your AI returns. |
| Codex integration | Download the PocketShell skill to list and control saved commands on the same Mac. |

## Use PocketShell with coding agents

In PocketShell, choose **… → Agent access → Download Codex skill**. The exported folder includes installation instructions. Once installed, mention `$pocketshell` in a fresh local Codex chat.

> When you finish this task, use $pocketshell to stop PocketShell’s Caffeinate commands.

### Claude Code

In PocketShell, choose **… → Agent access → Download Claude Code plugin** and pick a folder. Open the exported folder’s README for setup. Launch Claude Code with `claude --plugin-dir /path/to/pocketshell-claude`, then use `/pocketshell:control`. Keep PocketShell open on the same Mac.
