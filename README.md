<p align="center">
  <a href="https://1aivault.com"><img src="images/banner.png" alt="1AIVault: Keep what your AI tools learn about your company." width="100%"></a>
</p>

<h1 align="center">1AIVault</h1>

<p align="center"><strong>One memory vault for every AI tool you use.</strong></p>

<p align="center">
  <a href="https://github.com/stoicsoft/1aivault-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stoicsoft/1aivault-releases?label=latest&color=1D4E89"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-1D4E89">
</p>

<p align="center">
  <a href="https://github.com/stoicsoft/1aivault-releases/releases/latest"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://1aivault.com">Website</a>
  &nbsp;·&nbsp;
  <a href="https://1aivault.com/download#changelog">Changelog</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/stoicsoft/1aivault-releases/issues">Report an issue</a>
</p>

---

1AIVault is a local-first desktop app that collects what you tell your AI tools and gives it back to all of them. It imports your conversations from Claude Code, Codex, Cursor, Gemini CLI and other tools, sorts them into topics, and serves them over MCP, so the next session in any tool starts already knowing your projects, decisions and preferences. It is for people who use more than one AI tool and are tired of explaining the same context again.

- **Your vault stays on your computer.** It is a local SQLite database, with no 1AIVault account and no cloud copy. Search runs on your device.
- **Connect once, recall everywhere.** 1AIVault installs its MCP server into the AI apps it finds, and the server reads the vault even when the app window is closed.
- **Free up to 2,000 entries.** Pro is a one-time license, not a subscription.

## Download

<!-- release:download -->
**Latest: [v1.22.2](https://github.com/stoicsoft/1aivault-releases/releases/tag/v1.22.2)**, released December 5, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`1AIVault-1.22.2-mac-arm64.dmg`](https://github.com/stoicsoft/1aivault-releases/releases/download/v1.22.2/1AIVault-1.22.2-mac-arm64.dmg) | 205 MB |
| macOS, Intel | [`1AIVault-1.22.2-mac-x64.dmg`](https://github.com/stoicsoft/1aivault-releases/releases/download/v1.22.2/1AIVault-1.22.2-mac-x64.dmg) | 213 MB |
| Windows installer | [`1AIVault-Setup-1.22.2.exe`](https://github.com/stoicsoft/1aivault-releases/releases/download/v1.22.2/1AIVault-Setup-1.22.2.exe) | 181 MB |
| Windows, portable | [`1AIVault-1.22.2-portable.exe`](https://github.com/stoicsoft/1aivault-releases/releases/download/v1.22.2/1AIVault-1.22.2-portable.exe) | 180 MB |
| Linux, AppImage | [`1AIVault-1.22.2-x86_64.AppImage`](https://github.com/stoicsoft/1aivault-releases/releases/download/v1.22.2/1AIVault-1.22.2-x86_64.AppImage) | 202 MB |
| Linux, Debian and Ubuntu (.deb) | [`1AIVault-1.22.2-amd64.deb`](https://github.com/stoicsoft/1aivault-releases/releases/download/v1.22.2/1AIVault-1.22.2-amd64.deb) | 126 MB |
<!-- /release:download -->

On a Mac, pick the `.dmg` for your chip (Apple silicon for M-series Macs). On Windows, the `Setup` installer updates itself; the `-portable.exe` is not in the update feed, so you download each new version yourself. On Linux, use the `.deb` on Debian or Ubuntu and the AppImage elsewhere. The same download runs Free and Pro: a license key unlocks Pro.
Older versions are on the [Releases](https://github.com/stoicsoft/1aivault-releases/releases) page.

<!-- release:notes -->
## What's new in 1.22.2

This release also contains the changes from 1.22.0 and 1.22.1, which were not released on their own.

- **One MCP name in every AI tool.** 1AIVault's MCP server is now listed as `stoicsoft_1aivault` and runs through the StoicSoft MCP gateway inside the app. Your existing `oneaivault` entries move over on first start, with every changed file backed up first.
- **Mistral Vibe and DeepSeek Harness join Chat.** When installed, either can answer in Chat, take a Council seat, write the Council's synthesis and draft memory improvements. Both run read-only.
- **Mistral Vibe in Auto-Inject and memory import.** Auto-Inject can write your vault context into Vibe's `AGENTS.md`, and memory import reads that file.
- **More AI tools in Install MCP.** Amp, Command Code, GitHub Copilot CLI and Qwen Code are now listed, and new tools appear as the StoicSoft agent catalog grows.
- **Fixes:** Antigravity now finds 1AIVault in the file it reads; installing into a settings file with comments no longer wipes it; the Intel Mac app no longer carries Apple silicon components.

[Full release notes](https://github.com/stoicsoft/1aivault-releases/releases/tag/v1.22.2)
<!-- /release:notes -->

## Features

### Capture and organize

- **Import your conversations.** Chat history from Claude Code, Codex, Gemini CLI, Cursor, Cline, OpenCode, GitHub Copilot and more, once or live as you work. A browser extension captures ChatGPT, Claude and Grok web chats, and you can bring in ChatGPT exports, claude.ai memory, Obsidian and Notion exports and your `CLAUDE.md` or rules files.
- **Topics that keep themselves current.** Every entry is classified into topics with a running digest, by a local model through Ollama or an AI CLI you already use. Duplicates and contradictions go to a Conflicts list for you to settle.
- **Relationship maps.** Draw how projects, topics and memories relate, and connected AI tools follow those connections when they answer.
- **Workspaces.** Give each project or client its own vault. AI tools working inside a bound project folder read and write that folder's workspace.

### Recall in every tool

- **MCP server in one click.** Connect Claude Code, Claude Desktop, Codex, Cursor, Gemini CLI, Cline, Antigravity and other MCP apps. Tools search the vault with keyword and on-device semantic search.
- **Auto-Inject.** Write a short brief of your most relevant context into each tool's instructions file, so a new session starts caught up. You preview it first, and 1AIVault never touches the parts of the file you wrote.
- **Neuron and Focus Briefs.** See exactly how each recall was made, and build a task-ready brief of the memories that matter for what you are doing now.

### Ask, decide and reuse

- **Chat and Council.** @mention several of your installed coding CLIs in one chat with your vault in every turn, or have a panel of agents vote on a decision that you accept or reject.
- **Skills and MCP Registry.** Keep one library of skills and convert them for other CLIs, and define MCP servers once, then apply them to each AI app after reviewing the diff.
- **Agent Usage.** See sessions, tokens and list-price estimates from the logs your AI tools already write, computed on your machine and off until you turn it on.

### Protect and sync

- **Secret Vault.** API keys, tokens and passwords found in your memories move into an encrypted Secret Vault, and AI tools can use a key by name without the value entering the chat.
- **Folder sync and Vault Lock (Pro).** Keep devices in step through a folder you choose, such as Dropbox, iCloud Drive, OneDrive or your own server, encrypted or readable, and lock the app behind a passphrase.

## Screenshots

<p align="center"><img src="images/screenshots/01-dashboard.jpg" alt="1AIVault dashboard with memory, topic, classification and source totals, a 26-week memory activity heatmap, usage and vault status cards, and a recent activity list of saves from Kimi Code, Codex, Gemini and Cline" width="100%"></p>
<p align="center"><sub><b>Dashboard.</b> Memory and topic counts, a 26-week activity map, sync status and the latest saves from each AI tool, in one window.</sub></p>

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/02-topics.jpg" alt="Entries view with the topics list on the left and a topic called Ledgerline Billing open, showing its digest, aliases, sources and a timeline of 50 entries" width="380"><br><sub><b>Topics.</b> Each topic keeps a running digest, the tools its entries came from and a dated timeline of those entries, and you can refresh or reclassify it.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/03-workspaces.jpg" alt="Workspace switcher open in the sidebar over the Workspaces settings page, listing four workspaces with their entry counts and bound project folders" width="380"><br><sub><b>Workspaces.</b> Keep a separate vault for each project or client, switch from the sidebar, and bind project folders so AI tools working there use that workspace.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/04-mcp-connection.jpg" alt="Connection page on the Install MCP tab, listing AI tools such as ChatGPT, Codex CLI, Gemini CLI, Kimi Code, Antigravity CLI and Cursor with Install or Uninstall buttons" width="380"><br><sub><b>Install MCP.</b> 1AIVault finds the AI tools on your computer and adds its MCP server to each one with a click; Auto-Inject, Activity, Memory Reads and Diagnostics are on the same page.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/05-neuron.jpg" alt="Neuron page with embedding coverage, tokens per recall, semantic health and recall latency cards, a list of recent recalls, and the recall route chart for one query" width="380"><br><sub><b>Neuron.</b> Every recall an AI tool makes is traced, so you can replay how keyword and semantic search found the entries it got back.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/06-chat.jpg" alt="Unified Chat with a question addressed to @claude and @codex, and Claude Code's answer drawn from the vault" width="380"><br><sub><b>Chat.</b> Ask several of your installed coding CLIs at once with @mentions, and each one answers with your vault as context.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/07-council.jpg" alt="Council session on the question Free tier or trial, with Claude Code, Codex, Gemini and OpenCode each voting with a confidence score and the memories they cite" width="380"><br><sub><b>Council.</b> A panel of agents votes on a decision, each citing the memories it used, and you accept or reject the verdict.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/08-skills.jpg" alt="Skills library listing six skills such as code_review_checklist and decision_log, with the selected skill's Markdown open and a Convert button" width="380"><br><sub><b>Skills.</b> Keep one library of skills, edit them in place, and convert a skill for Claude Code, Codex, OpenCode, Gemini or Qwen.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/09-agent-usage.jpg" alt="Agent Usage analysis with session, prompt, token and list-price cards, a heatmap of when you work, and the tool mix between Claude Code and Codex" width="380"><br><sub><b>Agent Usage.</b> Sessions, tokens and list-price estimates read from the logs your AI tools already write, computed on your computer.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/10-secret-vault.jpg" alt="Secrets view with an inbox of three items to review and a table of stored secret names with their kind, how many memories use them, when they were last used and their AI access setting" width="380"><br><sub><b>Secret Vault.</b> Keys found in your memories move here, and when an AI tool asks for one by name you decide, per secret, whether it gets it.</sub></td>
    <td></td>
  </tr>
</table>

## Updates

1AIVault updates itself with [electron-updater](https://www.electron.build/docs/features/auto-update). Each release carries three update files, `latest-mac.yml`, `latest.yml` (Windows) and `latest-linux.yml`, which list the files for that platform with their size and SHA-512 hash; the app checks the hash before it installs an update. `latest-mac.yml` lists the macOS `.zip` and `.dmg` files, `latest.yml` the `Setup` installer, and `latest-linux.yml` the AppImage and `.deb`. The `.blockmap` files attached next to the macOS and Windows builds let the updater download only the parts that changed. Only published releases are served as updates, drafts are not.

## System requirements

| Platform | Requirement |
|---|---|
| macOS | macOS 13 Ventura or later, Apple silicon or Intel. Older Macs can keep using 1AIVault 1.18.0. |
| Windows | Windows 10 or 11, 64-bit |
| Linux | 64-bit (x86_64); `.deb` for Debian/Ubuntu, AppImage for other distributions |

## Pricing

| | Free | Pro |
|---|---|---|
| Price | $0, forever | One-time: $29 for 1 device, $59 for 3, $89 for 5 |
| Entries | 2,000 | Unlimited |
| Topics | 50 | Unlimited |
| Devices | 1 | 1, 3 or 5 |

Free includes every MCP integration, the browser extension, topic classification, skills and JSON export, and reading and deleting stay free past the cap. Pro adds Rich and Max auto-inject, per-project targets, folder sync, Vault Lock and publishing skill packs. Every Pro license includes 12 months of updates; after that the app keeps working on the last version you received, and renewing re-enables updates. Commercial team use is $50 per seat per year. There is a 7-day money-back guarantee, and 1AIVault is also included in StoicSoft bundles. See [1aivault.com/pricing](https://1aivault.com/pricing).

## Support

- **Bugs and requests:** [GitHub Issues](https://github.com/stoicsoft/1aivault-releases/issues)
- **Email:** hello@stoicsoft.com

---

<p align="center">Made by <a href="https://stoicsoft.com">StoicSoft</a> · This repository hosts installers and the update feed; the source code lives elsewhere.</p>
