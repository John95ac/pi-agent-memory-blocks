# 🧠 Pi Agent Memory Blocks

![Banner](assets/pi-agent-memory-blocks-banner.png)

[![npm](https://img.shields.io/npm/v/@john95ac/pi-agent-memory-blocks)](https://www.npmjs.com/package/@john95ac/pi-agent-memory-blocks) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![Pi Package](https://img.shields.io/badge/pi-package-blueviolet)](https://pi.dev/packages) [![Patreon](https://img.shields.io/badge/Patreon-John95ac-orange.svg)](https://patreon.com/John95ac) [![](https://img.shields.io/badge/ko--fi-FF5E5B?style=flat&logo=ko-fi&logoColor=white&label=john95ac)](https://ko-fi.com/john95ac)

---

## Overview

Give your AI assistant a memory — and control exactly what it remembers.

Memory Blocks lets you create different "memory cards" for your assistant: personality, work style, project details, error notes, and more. You decide which cards load and how big they can grow.

The problem it solves: most memory systems keep growing until your 200K-token assistant chokes. Memory Blocks lets you set strict limits — from under 5K tokens up to 1M — so nothing breaks.

Use it to give your assistant a consistent personality, different working modes, and instant access to your rules — without eating up your token budget.

I also built this to make my personal assistant system functional — the kind that understands how to work with workflows and keeps them in memory constantly. If you want to connect it to a robot or any machine, you can program some of the Memory Blocks so it knows how to interact with external elements and understand their ecosystem. This has a lot of potential uses. Right now it works great as a memory block system, and in the future it will be part of integrating Pi with robotics.

---

## Video Presentation

https://github.com/user-attachments/assets/3bd88edd-8df4-4278-b137-b843843a0a3a

## Features

- 📝 **10 managed blocks** — 9 global + 1 project-scoped
- 🔒 **Read-only protection** — inject but prevent accidental edits
- 🧩 **YAML frontmatter** — structured metadata per block
- 🔧 **CRUD tools** — list, read, set, replace, backup
- 📦 **Zero config** — works out of the box after install
- ⚡ **Inject Select** — choose which blocks inject per session
- 🎨 **Status bar hub** — customize emoji and color
- 🔄 **Limit cycling** — interactive limit adjustment per block
- 🛡️ **Protection toggle** — lock/unlock blocks from editing

---

## Install

```bash
pi install npm:@john95ac/pi-agent-memory-blocks
```

---

## Quick Start

### Block Format

Every `.md` file starts with frontmatter:

```yaml
---
block: .persona - "Identity and modes of the agent"
scope: global
limit: 16384
read_only: false
---
```

| Field | Description |
|-------|-------------|
| `block` | Name + description |
| `scope` | `global` or `project` |
| `limit` | Max characters injected into context |
| `read_only` | `true` = protected from edits |

### JSON Config

`~/.pi/agent/pi-agent-memory-blocks.json`:

```json
{
  "enabled": true,
  "name": "Inject Block",
  "emoji": "⚡",
  "color": "0,128,128",
  "hub": true,
  "injectedBlocks": {
    ".coding-style": true,
    ".human": true,
    ".persona": true,
    ".room": true,
    ".workflow": true,
    ".failures": false,
    ".memory": false,
    ".tech-stack": false,
    ".user": false,
    ".project": false
  }
}
```

---

## Commands

| Command | Action |
|---------|--------|
| `/memory-block-list` | List all blocks with status |
| `/memory-block-inject` | Select which blocks to inject per session |
| `/memory-block-view <block> [scope]` | Read a block |
| `/memory-block-edit <block> [scope]` | Edit in modal |
| `/memory-block-help` | Show complete reference guide |
| `/memory-block-limits` | Cycle limit preset per block interactively |
| `/memory-block-protection` | Toggle read_only protection per block |
| `/memory-block-config-hub` | Configure status bar, emoji, and color |
| `/memory-block-backup-global` | Backup global blocks |
| `/memory-block-backup-project` | Backup project blocks |

---

## Screenshots - Tools

<p>
  <img src="assets/NVIDIA_Overlay_DHMkzCymSl.png" width="300">
  <img src="assets/NVIDIA_Overlay_PfHAdeG6M6.png" width="300">
  <img src="assets/NVIDIA_Overlay_YdRDtOqBjd.png" width="300">
</p>
<p>
  <img src="assets/NVIDIA_Overlay_ibuNbcRyyW.png" width="300">
  <img src="assets/NVIDIA_Overlay_tCMCpuvFaS.png" width="300">
  <img src="assets/NVIDIA_Overlay_tW2Acr8OHf.png" width="300">
</p>

---

## Inject Select

Control which blocks inject into the LLM context. Not all blocks needed in every session.

### /memory-block-inject

Opens a menu to toggle blocks ON/OFF:

```
Memory Block Inject — Enter = action, Esc = exit

 → [ON]  .coding-style ~1.4k
   [OFF] .failures     ~2.6k
   [ON]  .human        ~1.2k
   ...
   [Save & Exit]
   [Enable All]
   [Disable All]
```

### How It Works

1. **Per-session selection** — choose blocks before each LLM request
2. **Selective injection** — only ON blocks appear in `## ABSOLUTE CONSTRAINTS`
3. **Token budget** — each block shows estimated tokens (`~Xk`) for context planning
4. **Hub status bar** — shows active blocks count + token total in pi status bar

### Block Status

| Status | Injected? | Visual |
|--------|-----------|--------|
| ON | ✅ Yes | Green `[ON]` |
| OFF | ❌ No | Gray `[OFF]` |

### Token Calculation

- Formula: `chars / 4 = tokens`
- Display: `~125`, `~1.2k`, `~51.2k`, `~1.0m`
- Hub shows total of ALL active blocks

### Hub Integration

Status bar shows: `⚡ Inject Block ~9.8k`
- Emoji + name + total tokens
- Color matches `color` field (RGB 24-bit)
- Only shows if at least 1 block is ON

---

## Status Bar Hub

Customize the status bar appearance.

### /memory-block-config-hub

Interactive menu to configure:

- **Status Bar Toggle** — Enable/disable the Inject Block status bar
- **Emoji Selection** — 14 professional emojis:
  `⚡ 🧠 💾 📦 🗃️ 📋 📝 🗂️ 📚 🔮 💡 🔑 🏷️ 📌`
- **Color Selection** — 10 RGB colors:
  Teal, Purple, Green, Blue, Cyan, Yellow, Red, Orange, Magenta, Gray
- **Custom Edit** — Direct JSON config at `~/.pi/agent/pi-agent-memory-blocks.json`

```
Inject Block Hub Config

☑ Disable Status Bar
─────────────────────
Pick Emoji:
⚡ 🧠 💾 📦 🗃️ 📋 📝 🗂️ 📚 🔮 💡 🔑 🏷️ 📌
─────────────────────
Pick Color:
 Teal (0,128,128) ◄
 Purple (128,0,128)
...
─────────────────────
Custom: edit ~/.pi/agent/pi-agent-memory-blocks.json
─────────────────────
[Back]
```

---

## Limit Cycling

Quickly adjust how much content each block can inject.

### /memory-block-limits

Interactive menu with cycling presets:

```
Memory Block Limits — Enter = cycle, Esc = exit

.coding-style (global): 1.5K/16K chars
.failures (global): 2.6K/16K chars
.human (global): 1.2K/16K chars
...
[Done]
```

**Available presets** (cycles in order):
- 131K / 65K / 32K / 16K / 8K / 4K / 2K / 1K

**Color coding**:
- Green = block fits within limit
- Red = block exceeds limit (shows overage)

Example: `.workflow: 11K/8K chars` (RED) means block has 11K chars but limit is only 8K.

---

## Protection System

Lock blocks to prevent accidental edits.

### /memory-block-protection

Interactive menu to toggle read_only per block:

```
Memory Block Protection — Enter = toggle, Esc = exit

.coding-style (global): [LOCKED]
.failures (global): [OPEN]
.human (global): [OPEN]
...
[Done]
```

| Status | Can Edit? | Visual |
|--------|-----------|--------|
| LOCKED | ❌ No | Red `[LOCKED]` |
| OPEN | ✅ Yes | Green `[OPEN]` |

Locked blocks reject:
- `memory_block_set`
- `memory_block_replace`
- `/memory-block-edit`

---

## Global Blocks

| Block | Purpose |
|-------|---------|
| `.memory` | Documentation about this system |
| `.user` | User identity and preferences |
| `.coding-style` | Code style and routing rules |
| `.failures` | Recurring errors to avoid |
| `.human` | Human interaction rules |
| `.persona` | Agent identity and modes |
| `.tech-stack` | Tools, IDEs, hardware |
| `.workflow` | 6-step work process |
| `.room` | Physical agent description |

**Project block:** `.project`

---

## Tools

| Tool | Action |
|------|--------|
| `memory_block_list` | List blocks with scope, size, validity |
| `memory_block_read` | Read full content |
| `memory_block_set` | Overwrite entire block |
| `memory_block_replace` | Patch specific text |
| `memory_block_backup_global` | Copy to `memory/backup/` |
| `memory_block_backup_project` | Copy to `.pi/memory/backup/` |

---

## Compatibility

| System | Description | Status |
|--------|-------------|--------|
| Windows | Node.js 20+, PowerShell 7+ | Designed natively |
| Linux / WSL | Node.js 20+, any modern distro | ✅ Works |
| macOS | Node.js 20+, any terminal | ✅ Works |

### Requirements

- **Node.js** >= 20
- **Pi Coding Agent** (any version with extension support)
- **`.md` files only** — markdown with YAML frontmatter

---

## License

MIT © 2026 [John95ac](https://github.com/John95ac)

If this plugin helps you, consider [buying me a coffee](https://ko-fi.com/john95ac) or [supporting on Patreon](https://patreon.com/John95ac).
