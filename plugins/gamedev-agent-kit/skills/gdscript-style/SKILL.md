---
name: gdscript-style
description: House style for writing GDScript in Godot 4 projects, covering static typing, signals, exports, node references, await and naming. Use whenever you write or change any .gd file.
---

# GDScript style for Godot 4

Write Godot **4.x** GDScript. Never use Godot 3 syntax (`yield`, `export var`, `onready var`,
`connect("sig", obj, "method")`, `KinematicBody2D`, `instance()`, `PoolStringArray`, `tool` keyword).

## Static typing: always
- Type every variable, parameter and return value: `var speed: float = 200.0`, `func hit(amount: int) -> void:`.
- Use `:=` only when the type is obvious from the right side: `var dir := Vector2.ZERO`, `var timer := Timer.new()`.
  Write explicit types for values from `get_node`, dictionaries, arrays and `load()`.
- Use typed collections: `var enemies: Array[Enemy] = []`, `var stats: Dictionary[StringName, int] = {}` (Godot 4.4+).
- Cast deliberately: `var body := area as CharacterBody2D` and then check for `null`.
- Give reusable scripts a `class_name` so other scripts can type against them.
- Typed code runs faster (typed VM instructions) and lets the editor catch mistakes. Untyped code is a bug.

## File layout (official style-guide order)
```gdscript
@tool                                  # only if needed
class_name Player
extends CharacterBody2D
## Docstring: what this node does, in one or two lines.

signal died
signal health_changed(new_health: int)

enum State { IDLE, RUN, JUMP }

const MAX_SPEED: float = 300.0

@export var max_health: int = 100
@export_range(0.0, 1000.0, 1.0) var jump_force: float = 400.0

var health: int = max_health
var _state: State = State.IDLE

@onready var _sprite: AnimatedSprite2D = %Sprite
@onready var _hurtbox: Area2D = $Hurtbox


func _ready() -> void:
	_hurtbox.area_entered.connect(_on_hurtbox_area_entered)


func _physics_process(delta: float) -> void:
	pass


func take_damage(amount: int) -> void:
	health = maxi(health - amount, 0)
	health_changed.emit(health)
	if health == 0:
		died.emit()


func _on_hurtbox_area_entered(area: Area2D) -> void:
	pass
```
Order: annotations/class_name/extends, docstring, signals, enums, constants, `@export`, public vars, private
vars (`_prefix`), `@onready`, built-in callbacks (`_init`, `_ready`, `_process`, `_physics_process`, `_input`…),
public methods, private methods, signal handlers. Two blank lines between functions. Tabs for indentation.

## Naming
- Files: `snake_case.gd`, `snake_case.tscn`. Class names: `PascalCase`. Functions/vars: `snake_case`.
- Constants and enum values: `CONSTANT_CASE`. Signals: past tense (`died`, `item_picked_up`).
- Private members start with `_`. Signal handlers: `_on_<node>_<signal>`.
- Use `StringName` literals (`&"jump"`) for input actions, groups and animation names you use a lot.

## Signals and connections
- Declare typed signals: `signal hit(damage: int, source: Node)`. Emit with `hit.emit(5, self)`.
- Connect in code with callables: `button.pressed.connect(_on_button_pressed)`.
  Use `.bind(x)` for extra arguments and `CONNECT_ONE_SHOT` for one-time connections.
- "Call down, signal up": parents call methods on children, children emit signals to parents.
  Don't reach up with `get_parent().get_parent()`.

## Node references
- Cache in `@onready` vars. Never call `get_node()` / `$` inside `_process`.
- For important nodes, prefer scene-unique names (`%HealthBar`, set "Access as Unique Name" in the scene).
- Never hardcode absolute paths like `/root/Main/Player`. Use groups, signals, exported `NodePath`/node references (`@export var target: Node2D`) or autoloads.

## Async and timing
- `await get_tree().create_timer(0.5).timeout`, `await some_signal`, `await get_tree().process_frame`.
- Tweens: `var tw := create_tween()` then `tw.tween_property(self, "modulate:a", 0.0, 0.3)`.
- After any `await`, check `is_instance_valid(self)` / `is_inside_tree()` if the node can be freed meanwhile.

## Misc rules
- Use `queue_free()`, not `free()`, for nodes in the tree.
- Use `PackedScene.instantiate()`, and type the result: `var e := ENEMY_SCENE.instantiate() as Enemy`.
- Use `preload()` for resources needed at compile time (const), `load()` for dynamic paths.
- Use `maxi/mini/clampi` for ints, `maxf/minf/clampf` for floats. The untyped variants return Variant.
- Prefer `is_zero_approx` / `is_equal_approx` over `==` for float comparisons.
- `@warning_ignore("…")` only with a comment explaining why.
- Comments explain *why*. Doc comments use `##`.
- Don't leave `print()` debugging in finished code. Use `push_warning` / `push_error` for real problems.

## Before you finish
Re-read what you wrote: no untyped declarations, no Godot 3 syntax, no node lookups in hot loops,
and every new signal has a handler or is documented as part of the public API.
