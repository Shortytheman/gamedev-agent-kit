---
name: tscn-editing
description: Rules for safely reading, creating and editing Godot 4 text scene (.tscn) and resource (.tres) files by hand. Use before you create or modify any .tscn or .tres file, or add nodes, scripts, sub-resources or signal connections to a scene.
---

# Editing .tscn / .tres files safely (Godot 4, format=3)

Scenes are plain text, but small mistakes make a scene fail to load and the editor may then
overwrite it. Follow these rules exactly.

## Prefer code over hand-editing when it is simpler
If a node can just as well be created in `_ready()` or by the user in the editor, say so.
Hand-edit for small, well-defined changes: add a node, attach a script, add a connection, change a property.

## File structure (order matters)
```
[gd_scene format=3 uid="uid://b2k3..."]                     ← header (keep the existing uid)

[ext_resource type="Script" uid="uid://c4..." path="res://scripts/player.gd" id="1_abc12"]
[ext_resource type="PackedScene" path="res://scenes/enemy.tscn" id="2_def34"]

[sub_resource type="RectangleShape2D" id="RectangleShape2D_k1m2n"]
size = Vector2(16, 32)

[node name="Main" type="Node2D"]                             ← root: no parent attribute

[node name="Player" type="CharacterBody2D" parent="."]       ← direct child of root
script = ExtResource("1_abc12")
speed = 250.0

[node name="Shape" type="CollisionShape2D" parent="Player"]  ← grandchild: path relative to root
shape = SubResource("RectangleShape2D_k1m2n")

[node name="Enemy" parent="." instance=ExtResource("2_def34")]  ← instanced scene: no type

[connection signal="died" from="Player" to="." method="_on_player_died"]
```
1. Header, then all `ext_resource`, then all `sub_resource`, then `node`s, then `connection`s.
2. A sub_resource must appear **before** anything that references it (including other sub_resources).
3. Parents come before their children. `parent="."` means the root, `parent="A/B"` is a path from the root.
4. Every `id` must be unique within the file. Any unique string works. Follow the existing pattern
   (`"3_xyz"` for ext, `"Type_abcde"` for sub).
5. Property values use Godot's text format: `Vector2(1, 2)`, `Color(1, 0, 0, 1)`, `&"name"` for StringName,
   `NodePath("../Target")`, `[1, 2]`, `{"k": 1}`, `PackedStringArray("a", "b")`.
6. Only write properties that differ from defaults. Property names are snake_case as in the docs.

## UIDs
- **Never invent `uid://` values.** If you don't know the UID of a file, leave the `uid="…"` attribute
  out of the `ext_resource`. Godot falls back to the `path` and fills in the UID when the scene is saved.
- Keep existing `uid` values unchanged, including the header uid.
- Godot 4.4+ creates `.uid` files next to scripts and shaders. Commit them, and move/rename them
  together with their script.
- The `load_steps=N` header attribute is optional. If present and you add resources, you can remove it
  rather than guess the count.

## Editing checklist
- Read the whole file first. Note existing ids and node paths.
- When renaming or moving a node, update every child's `parent=`, every `connection` from/to,
  and every `NodePath(...)` that points to it, including in scripts (`$Path`, `%Unique`).
- When removing an `ext_resource`/`sub_resource`, make sure nothing references its id anymore.
- Connections need the target method to exist in the target's script with a matching signature.
- Don't touch `.godot/` or `*.import` files, and never edit binary `.scn`/`.res` files.

## After editing
Run the headless load check if available (the `godot-verify` skill, or the auto-check hook).
Otherwise ask the user to open the scene in the editor and confirm there are no errors in the Output panel.
