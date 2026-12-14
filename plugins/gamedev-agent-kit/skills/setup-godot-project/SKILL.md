---
name: setup-godot-project
description: Prepares a Godot 4 project for Claude Code by inspecting it and writing a tailored CLAUDE.md (engine version, folders, autoloads, test framework, run commands). Use when the user asks to set up, onboard or initialise Claude for a Godot project, or when a Godot project has no CLAUDE.md.
disable-model-invocation: true
---

# Set up a Godot project for Claude Code

Goal: a short, accurate `CLAUDE.md` in the project root that makes every future session effective.

## Steps
1. Find `project.godot`. If there are several, ask which project to set up.
2. Gather facts. Read, don't guess:
   - Engine version: `config/features=PackedStringArray("4.x", ...)` in `project.godot`.
   - Main scene (`run/main_scene`), autoloads (`[autoload]` section), input actions (`[input]`),
     rendering method, and whether C# is used (`*.csproj`).
   - Folder layout (top two levels, skip `.godot/`), and `addons/`. Note GUT (`addons/gut`) or
     gdUnit4 (`addons/gdUnit4`) for tests.
   - Whether `GODOT_BIN` is set, or `godot`/`godot4` is on PATH. Note it if missing.
3. Read the template in [template.md](template.md). Fill it in with the facts and delete sections
   that don't apply. Keep the result under ~80 lines.
4. If a `CLAUDE.md` already exists, show a diff-style summary and merge instead of overwriting.
5. Suggest these project settings to the user (don't change them yourself):
   - `debug/gdscript/warnings/untyped_declaration` = Error (forces static typing)
   - `debug/gdscript/warnings/inferred_declaration` left at default
6. If Godot was not found, tell the user how to set `GODOT_BIN` in `.claude/settings.json`:
   ```json
   { "env": { "GODOT_BIN": "C:/Tools/Godot/Godot_v4.x-stable_win64_console.exe" } }
   ```
   On Windows, point to the `_console.exe` so output is captured.
