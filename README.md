# Gamedev Agent Kit — Claude Code skills for Godot 4

Make Claude Code write **typed, Godot 4-correct GDScript** and **scenes that actually load**, and check
its own work in headless Godot before it tells you it's done.

> Working name. Not affiliated with or endorsed by the Godot Foundation or Anthropic.
> "Godot" is a trademark of the Godot Foundation and is used here only to describe compatibility.

## What's inside

| | Lite (free, MIT) | Full |
|---|:-:|:-:|
| `gdscript-style`: static typing, Godot 4 syntax, signals, node refs, file layout | ✓ | ✓ |
| `tscn-editing`: safe hand-editing of `.tscn`/`.tres` (no invented UIDs, correct order) | ✓ | ✓ |
| `setup-godot-project`: writes a tailored `CLAUDE.md` for your project | ✓ | ✓ |
| **Auto-check hook**: every edited `.gd`/`.tscn`/`.tres` is loaded in headless Godot; errors go straight back to Claude | | ✓ |
| `godot-verify`: headless load-check, smoke-run, reading Godot errors | | ✓ |
| `godot-testing`: GUT and gdUnit4 tests, run headless | | ✓ |
| `godot-architecture`: scenes, signals, autoloads, Resources, state machines | | ✓ |
| `godot-addon-dev`: editor plugins, `@tool`, Asset Store packaging | | ✓ |
| `godot-performance`: profiling-first optimisation | | ✓ |
| `godot-export`: headless export and release checklist | | ✓ |
| `gdscript-reviewer` agent: finds bugs and Godot 3 leftovers before you commit | | ✓ |

Requirements: Claude Code, Godot 4.3+ (tested on 4.7). The Full edition's auto-check hook needs **Node.js 22+**.

## Install Lite from GitHub (free)
```
/plugin marketplace add Shortytheman/gamedev-agent-kit
/plugin install gamedev-agent-kit@gamedev-agent-kit-lite
```

## Quick start from the zip (5 steps)

1. Unzip anywhere permanent, e.g. `C:/Tools/gamedev-agent-kit/` or `~/tools/gamedev-agent-kit/`.
2. In Claude Code, add it as a local marketplace (use the path to the unzipped folder):
   ```
   /plugin marketplace add C:/Tools/gamedev-agent-kit
   ```
3. Install the plugin:
   ```
   /plugin install gamedev-agent-kit@gamedev-agent-kit-full
   ```
   (Lite: `@gamedev-agent-kit-lite`.)
4. **Full only:** tell the kit where Godot is. In your game's `.claude/settings.json`:
   ```json
   { "env": { "GODOT_BIN": "C:/Tools/Godot/Godot_v4.7.2-stable_win64_console.exe" } }
   ```
   On Windows use the **`_console.exe`**. On macOS: `/Applications/Godot.app/Contents/MacOS/Godot`.
5. Open your Godot project folder in Claude Code and run `/gamedev-agent-kit:setup-godot-project`.

Skills load automatically when relevant. You can also call them directly, e.g. `/gamedev-agent-kit:godot-verify`.

## How the auto-check works (Full)
After Claude edits a `.gd`, `.tscn` or `.tres` file inside a Godot project, the hook runs
`godot --headless -s check_resource.gd -- res://that/file`. This loads the file with autoloads and `class_name`s
resolved and instantiates scenes. If Godot reports errors, Claude sees them immediately and fixes them.
It takes about 1–3 s per edit. Files outside a Godot project are ignored.

## Upgrading from Lite
Install the Full zip the same way and uninstall the Lite plugin (`/plugin uninstall gamedev-agent-kit@gamedev-agent-kit-lite`).

## Support
See the itch.io page for contact and updates.
