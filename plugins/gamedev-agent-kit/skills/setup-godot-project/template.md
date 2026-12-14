# CLAUDE.md — <Project name>

Godot **<4.x>** project, GDScript<, C#>. Main scene: `<res://...>`.

## Rules
- Godot 4 syntax only. Static typing everywhere (see the gdscript-style skill).
- Follow the tscn-editing skill before touching `.tscn`/`.tres`. Never invent `uid://` values.
- Don't edit `.godot/`, `*.import`, or anything under `addons/` unless asked (third-party code).
- Small changes, one feature at a time. Explain scene changes the user must make in the editor.

## Layout
- `<scenes/>`: <what lives here>
- `<scripts/>`: <...>
- `<assets/>`: <...>

## Autoloads
- `<Name>` (`<res://path>`): <purpose>

## Input actions
<list the custom actions, e.g. move_left, jump, attack>

## Commands
- Godot binary: `<GODOT_BIN or path>`
- Load-check files: use the godot-verify skill (Full version) or open them in the editor
- Run tests: `<GUT or gdUnit4 command, or "none yet">`
- Run game headless for N frames: `"$GODOT_BIN" --headless --path . --quit-after 300`

## Conventions specific to this project
- <e.g. "Enemies extend BaseEnemy in scripts/enemies/base_enemy.gd">
- <e.g. "All game data lives in Resources under data/">
