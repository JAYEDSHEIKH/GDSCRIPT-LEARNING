# GDScript Complete Guide — Beginner to Advanced (Godot 4)

> Don't panic. This guide starts from zero and builds up step by step.
> Every concept has a plain English explanation + code. Read it like a story.
> This is GDScript **2.0** — the version that ships with **Godot 4.x**. Not Godot 3.

---

## Table of Contents

### 🟢 Beginner
1. [What is GDScript?](#1-what-is-gdscript)
2. [Setting Up Godot 4](#2-setting-up-godot-4)
3. [Your First Script](#3-your-first-script)
4. [Variables & Data Types](#4-variables--data-types)
5. [Operators](#5-operators)
6. [Making Decisions (if/elif/else + match)](#6-making-decisions-ifelifelse--match)
7. [Loops](#7-loops)
8. [Functions](#8-functions)
9. [Arrays & Dictionaries](#9-arrays--dictionaries)
10. [Strings](#10-strings)

### 🟡 Intermediate
11. [Nodes & the Scene Tree](#11-nodes--the-scene-tree)
12. [Node Lifecycle (The Heartbeat of Every Object)](#12-node-lifecycle)
13. [Signals — Godot's Event System](#13-signals--godots-event-system)
14. [Classes & Inheritance](#14-classes--inheritance)
15. [Annotations (@export, @onready, @tool...)](#15-annotations)
16. [Properties — Getters & Setters](#16-properties--getters--setters)
17. [Input Handling](#17-input-handling)
18. [Resources & Scenes](#18-resources--scenes)
19. [Health System](#19-health-system)
20. [State Machines](#20-state-machines)
21. [Groups](#21-groups)
22. [Inventory System](#22-inventory-system)
23. [UI & HUD Systems](#23-ui--hud-systems)
24. [Enemy AI Basics](#24-enemy-ai-basics)
25. [Collision Layers & Masks](#25-collision-layers--masks)
26. [Spawners & Object Instancing](#26-spawners--object-instancing)
27. [Audio Manager](#27-audio-manager)
28. [Scene Transitions with Animations](#28-scene-transitions-with-animations)
29. [Save & Load System](#29-save--load-system)

### 🔴 Advanced
30. [Static Typing & Performance](#30-static-typing--performance)
31. [Coroutines & await](#31-coroutines--await)
32. [Autoloads (Singletons)](#32-autoloads-singletons)
33. [Camera Effects & Cinematics](#33-camera-effects--cinematics)
34. [Post-Processing & Screen Effects](#34-post-processing--screen-effects)
35. [Shader Basics for GDScript](#35-shader-basics-for-gdscript)
36. [Particles via Code](#36-particles-via-code)
37. [Best Practices & Common Mistakes](#37-best-practices--common-mistakes)
38. [Quick Reference Cheat Sheet](#38-quick-reference-cheat-sheet)

---

# 🟢 BEGINNER

---

## 1. What is GDScript?

**In simple words:** GDScript is a programming language made *specifically* for the Godot game engine. It was built from the ground up to control game objects, handle player input, play animations, and make things move on screen.

**This is NOT like server-side code.** If you're used to C++, Python, or JavaScript on a backend/server, forget half of what you know about "how programs start". In GDScript:
- There is **no `main()` function**. Godot's engine is the main loop.
- There are **no `#include` headers**. Everything is built in.
- You don't run your file directly. You **attach it to a game object (Node)** and the engine calls it.
- **Indentation matters** — like Python, no `{}` curly braces for code blocks.

**GDScript vs other languages (game dev context):**

| Language | Where used | Speed | Difficulty | Notes |
|----------|-----------|-------|------------|-------|
| GDScript | Godot only | Fast enough | Easy | Built-in, best support, most tutorials |
| C# | Godot, Unity | Faster | Medium | Good if you know Unity/C# already |
| C++ (GDExtension) | Godot core | Fastest | Very Hard | For performance-critical plugins only |
| Python | Server, AI, tools | Slow | Easy | NOT available in Godot |

**GDScript vs C++ thinking (key mental shift):**

```
C++ mindset:                        GDScript mindset:
─────────────────────────           ─────────────────────────
main() starts program               Engine starts, calls your functions
Manual memory management            Engine handles memory (reference counting)
#include files for tools            Everything built-in (Vector2, Color, etc.)
Compile entire project              Saves and runs instantly in editor
Classes in .h + .cpp files          One .gd file = one class + behavior
Data first, then attach to logic    Node first, attach script to it
```

**Where GDScript is used:**
- All gameplay logic in Godot — movement, combat, UI, AI, cutscenes
- Any 2D or 3D game made with Godot (indie to mid-scale)
- Tools running inside the Godot editor (via `@tool`)

**GDScript is NOT used for:**
- Web servers, databases, desktop apps outside Godot
- Systems programming, drivers, embedded hardware
- Standalone scripts outside the engine

---

## 2. Setting Up Godot 4

**Download Godot 4:**
```
https://godotengine.org/download
```
Pick the **Standard** version (not .NET unless you want C# too).
Godot is a **single executable** — no installation needed. Just double-click it.

**Creating your first project:**
```
1. Open Godot
2. Click "New Project"
3. Give it a name, pick a folder
4. Choose "Compatibility" renderer for 2D games (easiest)
5. Click "Create & Edit"
```

**The Godot editor layout:**
```
┌─────────────────────────────────────────────────────┐
│  Menu bar (Scene, Project, Debug...)                │
├─────────────┬───────────────────────┬───────────────┤
│ Scene Panel │   Viewport (2D/3D)    │  Inspector    │
│ (node tree) │                       │  (properties) │
├─────────────┴───────────────────────┴───────────────┤
│  FileSystem Panel        │  Output / Debugger       │
└──────────────────────────┴──────────────────────────┘
```

**Optional: Use VS Code instead of the built-in editor:**
```
1. Install "godot-tools" extension in VS Code
2. In Godot: Editor > Editor Settings > Text Editor > External
3. Enable "Use External Editor", set path to VS Code
```

---

## 3. Your First Script

**Step 1:** In Godot, create a new scene. Add a `Node` (the simplest type).
**Step 2:** Click the node, go to Inspector, click "Attach Script".
**Step 3:** A `.gd` file is created. Here's what it looks like:

```gdscript
extends Node   # This script belongs to a Node object

func _ready() -> void:
    print("Hello, World!")  # Runs once when the game starts
```

**Run it:** Press **F5** (or the Play button ▶). Check the Output panel at the bottom.

**Line by line:**

| Line | What it means |
|------|---------------|
| `extends Node` | This script is "attached to" and extends a Node |
| `func _ready()` | Godot calls this once when the node is ready |
| `-> void` | This function returns nothing (optional but good practice) |
| `print(...)` | Print to the Output panel (like `cout` in C++) |

**Comments:**
```gdscript
# This is a single-line comment

## This is a documentation comment (shows in editor tooltips)

# There are no multi-line /* */ comments in GDScript
# Just use # on each line
```

**Printing things:**
```gdscript
func _ready() -> void:
    print("Hello!")                    # Hello!
    print("Pi is ", 3.14159)           # Pi is 3.14159
    print("2 + 2 = ", 2 + 2)          # 2 + 2 = 4
    print("Name: ", "Alice")           # Name: Alice
    
    # print() always adds a newline at the end
    # Use prints() to print with spaces between each argument
    prints("one", "two", "three")      # one two three
    
    # Use str() to convert anything to a string
    var x = 42
    print("Value is: " + str(x))       # Value is: 42
```

---

## 4. Variables & Data Types

**What is a variable?**
A named container that holds a value. In GDScript you use `var`.

```
var score = 100
 ↑    ↑      ↑
key  name   value
```

### The Basic Types

```gdscript
# --- INTEGER (whole numbers) ---
var lives: int = 3
var enemy_count: int = 50
var negative: int = -10

# --- FLOAT (decimal numbers) ---
var speed: float = 250.5
var gravity: float = 9.8
var pi: float = 3.14159

# --- BOOL (true or false) ---
var is_dead: bool = false
var can_jump: bool = true
var game_over: bool = false

# --- STRING (text) ---
var player_name: String = "Hero"
var message: String = "Game Over!"

# --- NO TYPE (dynamic — can hold anything) ---
var anything = 42        # starts as int
anything = "now a string"  # totally legal in GDScript
anything = true             # and now a bool
```

### Game-Specific Types (unique to GDScript!)

These are types C++ doesn't give you for free. In GDScript they are **built-in first-class values** — no library needed.

```gdscript
# --- VECTOR2 (2D position, direction, size) ---
var position: Vector2 = Vector2(100.0, 200.0)  # x=100, y=200
var direction: Vector2 = Vector2(1.0, 0.0)     # pointing right
var ZERO: Vector2 = Vector2.ZERO               # shortcut for (0, 0)
var UP: Vector2 = Vector2.UP                   # shortcut for (0, -1)

# Access components
print(position.x)   # 100.0
print(position.y)   # 200.0
print(position.length())  # distance from origin

# --- VECTOR3 (3D position/direction) ---
var pos3d: Vector3 = Vector3(1.0, 2.0, 3.0)
var forward: Vector3 = Vector3.FORWARD

# --- COLOR ---
var red: Color = Color(1.0, 0.0, 0.0, 1.0)   # r, g, b, alpha (0.0 to 1.0)
var blue: Color = Color.BLUE                  # shortcut
var transparent: Color = Color(1, 1, 1, 0)   # white, fully transparent

# --- RECT2 (a rectangle in 2D) ---
var area: Rect2 = Rect2(0, 0, 100, 50)  # x, y, width, height
print(area.size)       # Vector2(100, 50)
print(area.position)   # Vector2(0, 0)

# --- NODE REFERENCES ---
var player: CharacterBody2D  # a reference to a node (explained in section 11)
```

### Type Inference with `:=`

```gdscript
# Instead of writing the type explicitly, let GDScript figure it out
var score := 0           # inferred as int
var speed := 250.5       # inferred as float
var name := "Alice"      # inferred as String
var pos := Vector2(0, 0) # inferred as Vector2

# := means "infer and lock the type"
# After this, you can't assign a different type to it
score = "hello"  # ERROR: score is int, can't assign String
```

### Constants — values that never change

```gdscript
const MAX_HEALTH: int = 100
const GRAVITY: float = 980.0
const GAME_TITLE: String = "Space Shooter"
const PLAYER_SPEED := 300.0  # type inferred

MAX_HEALTH = 200  # ERROR: cannot change a constant
```

### Null — the "nothing" value

```gdscript
var target = null            # points to nothing
var enemy: Node = null       # typed but empty reference

# Check for null before using
if target != null:
    target.do_something()

# Or use the safe call operator ?.
target?.do_something()  # only calls if target is not null, otherwise silently skips
```

### Type sizes (for reference)

| Type | Memory | Range / Notes |
|------|--------|---------------|
| `int` | 64-bit | Very large integer range |
| `float` | 64-bit | Same as C++ `double` |
| `bool` | — | `true` or `false` |
| `String` | dynamic | UTF-32 text |
| `Vector2` | 2 floats | x, y |
| `Vector3` | 3 floats | x, y, z |
| `Color` | 4 floats | r, g, b, a |

---

## 5. Operators

### Math Operators

```gdscript
var a: int = 10
var b: int = 3

print(a + b)   # 13 — addition
print(a - b)   # 7  — subtraction
print(a * b)   # 30 — multiplication
print(a / b)   # 3  — integer division (just like C++, no decimals!)
print(a % b)   # 1  — remainder / modulo

# For decimal division, use floats
var x: float = 10.0
var y: float = 3.0
print(x / y)   # 3.3333...

# Shortcuts — same as C++
a += 5    # a = a + 5
a -= 2    # a = a - 2
a *= 3    # a = a * 3
a /= 2    # a = a / 2
a %= 4    # a = a % 4

# No ++ or -- in GDScript! Use += 1 instead
var n: int = 5
n += 1    # n is now 6  (NOT n++ — that doesn't exist here)
n -= 1    # n is now 5
```

### Comparison Operators

```gdscript
var x = 5
var y = 10

print(x == y)   # false — equal?
print(x != y)   # true  — not equal?
print(x < y)    # true  — less than?
print(x > y)    # false — greater than?
print(x <= 5)   # true  — less than or equal?
print(x >= 5)   # true  — greater than or equal?
```

### Logical Operators

```gdscript
# GDScript uses words instead of symbols (cleaner to read)
var has_key: bool = true
var door_unlocked: bool = false

print(has_key and door_unlocked)   # false  (both must be true) — same as &&
print(has_key or door_unlocked)    # true   (at least one true) — same as ||
print(not has_key)                 # false  (flips bool) — same as !

# Short-circuit evaluation works the same as C++
# If first part of 'and' is false, second part never runs
# If first part of 'or' is true, second part never runs
```

### Vector Math (game-dev specific!)

```gdscript
var a := Vector2(10, 5)
var b := Vector2(3, 2)

print(a + b)           # Vector2(13, 7)  — add vectors
print(a - b)           # Vector2(7, 3)   — subtract
print(a * 2.0)         # Vector2(20, 10) — scale up
print(a / 2.0)         # Vector2(5, 2.5) — scale down
print(a.dot(b))        # dot product (angle between vectors)
print(a.normalized())  # direction only, length becomes 1.0
print(a.length())      # total length of the vector (Pythagorean)
print(a.distance_to(b))  # distance between two points
```

---

## 6. Making Decisions (if/elif/else + match)

### if / elif / else

```gdscript
var health: int = 75

if health <= 0:
    print("You are dead")
elif health < 30:
    print("Critical! Find health!")
elif health < 60:
    print("Getting low...")
else:
    print("You're doing fine")

# Note: GDScript uses elif (not else if like C++)
# And there are NO parentheses needed around the condition (though you can add them)
# And NO curly braces — indentation defines the block
```

**One-liner conditions:**
```gdscript
# Python-style short assignment
var is_alive: bool = health > 0

# Ternary operator
var status: String = "alive" if health > 0 else "dead"
print(status)   # alive
```

### match — like switch but smarter

```gdscript
var state: String = "running"

match state:
    "idle":
        print("Standing still")
    "running":
        print("Moving fast!")
    "jumping":
        print("In the air")
    _:            # _ is the default case (like default: in C++)
        print("Unknown state: ", state)
```

**match with numbers:**
```gdscript
var score: int = 95

match score:
    100:
        print("Perfect!")
    90, 91, 92, 93, 94, 95, 96, 97, 98, 99:   # multiple values, comma-separated
        print("A grade!")
    _:
        print("Keep trying")
```

**match with type checking:**
```gdscript
var value = 42  # could be anything

match typeof(value):
    TYPE_INT:
        print("It's an integer")
    TYPE_FLOAT:
        print("It's a float")
    TYPE_STRING:
        print("It's a string")
```

**Important: match is NOT fall-through like C++ switch.**
In C++ you need `break` to stop. In GDScript each branch stops automatically — no break needed, no accidental fall-through.

---

## 7. Loops

### for loop

```gdscript
# Count from 0 to 4
for i in range(5):
    print(i)   # 0, 1, 2, 3, 4

# Count from 1 to 10
for i in range(1, 11):
    print(i)   # 1, 2, 3, 4, ... 10

# Count backwards from 10 to 1
for i in range(10, 0, -1):
    print(i)   # 10, 9, 8, ... 1

# Loop through an array
var enemies = ["Goblin", "Orc", "Dragon"]
for enemy in enemies:
    print("Fighting: ", enemy)

# Loop through a dictionary
var stats = {"health": 100, "mana": 50, "stamina": 75}
for key in stats:
    print(key, " = ", stats[key])
```

### while loop

```gdscript
var count: int = 0
while count < 5:
    print(count)
    count += 1   # remember: no count++ in GDScript!

# Infinite loop (be careful — must have a way to break out)
while true:
    if some_condition:
        break   # exit the loop
    if other_condition:
        continue  # skip rest of this iteration, go to next
```

### break and continue

```gdscript
# break — exits the loop entirely
for i in range(10):
    if i == 5:
        break     # stops when i is 5
    print(i)      # prints 0, 1, 2, 3, 4

# continue — skips to next iteration
for i in range(10):
    if i % 2 == 0:
        continue  # skip even numbers
    print(i)      # prints 1, 3, 5, 7, 9
```

### Looping by reference vs copy (IMPORTANT!)

```gdscript
var positions: Array = [Vector2(1, 0), Vector2(2, 0), Vector2(3, 0)]

# This does NOT modify the original array
for pos in positions:
    pos = Vector2(0, 0)   # pos is a copy — original unchanged

# To modify, use index
for i in positions.size():
    positions[i] = Vector2(0, 0)   # modifies original
```

---

## 8. Functions

```gdscript
# Basic function — no return value
func greet() -> void:
    print("Hello, player!")

# Function with parameters
func greet_player(player_name: String) -> void:
    print("Hello, ", player_name, "!")

# Function that returns a value
func add(a: int, b: int) -> int:
    return a + b

# Function with default parameter values
func move_to(target: Vector2, speed: float = 200.0) -> void:
    # if speed is not provided, it defaults to 200.0
    position = position.move_toward(target, speed)

# Calling functions
greet()
greet_player("Alice")
var result = add(3, 5)  # result = 8
move_to(Vector2(100, 200))         # uses default speed
move_to(Vector2(100, 200), 400.0)  # uses custom speed
```

**Multiple return values (use Array or Dictionary):**
```gdscript
func get_player_stats() -> Dictionary:
    return {"health": 100, "mana": 50, "gold": 250}

func get_min_max(arr: Array) -> Array:
    return [arr.min(), arr.max()]

# Usage
var stats = get_player_stats()
print(stats["health"])   # 100

var bounds = get_min_max([3, 1, 7, 2, 9])
print(bounds[0])  # 1 (min)
print(bounds[1])  # 9 (max)
```

**Lambda functions (inline, anonymous functions):**
```gdscript
# Useful for one-liners passed as callbacks
var double = func(x: int) -> int: return x * 2
print(double.call(5))    # 10

# Common with array methods
var numbers = [1, 2, 3, 4, 5]
var doubled = numbers.map(func(n): return n * 2)
print(doubled)   # [2, 4, 6, 8, 10]

var evens = numbers.filter(func(n): return n % 2 == 0)
print(evens)     # [2, 4]
```

**Static functions (belong to the class, not an instance):**
```gdscript
static func clamp_health(value: int) -> int:
    return clamp(value, 0, 100)

# Called like: MyClass.clamp_health(150)
```

---

## 9. Arrays & Dictionaries

### Arrays

```gdscript
# Untyped array
var items = ["sword", "shield", "potion"]

# Typed array (preferred — better performance and autocomplete)
var scores: Array[int] = [95, 82, 77, 100]
var positions: Array[Vector2] = [Vector2(0, 0), Vector2(10, 5)]

# Create empty and add later
var enemies: Array[String] = []
enemies.append("Goblin")        # add to end
enemies.append("Orc")
enemies.push_front("Skeleton")  # add to beginning

print(enemies.size())           # 3
print(enemies[0])               # "Skeleton"
print(enemies[-1])              # last element: "Orc"

# Remove elements
enemies.remove_at(0)            # remove by index
enemies.erase("Orc")            # remove by value

# Check if contains
if enemies.has("Goblin"):
    print("Goblin is here!")

# Loop
for enemy in enemies:
    print(enemy)

# Sort
scores.sort()                              # ascending
scores.sort_custom(func(a, b): return a > b)  # descending
```

**Useful Array methods:**
```gdscript
var arr: Array[int] = [3, 1, 4, 1, 5, 9, 2, 6]

print(arr.size())          # 8
print(arr.is_empty())      # false
print(arr.min())           # 1
print(arr.max())           # 9
print(arr.find(4))         # 2 (index of value 4)
print(arr.count(1))        # 2 (how many times 1 appears)
arr.shuffle()              # random order
arr.reverse()              # flip order
var copy = arr.duplicate() # makes a copy (not a reference)
arr.clear()                # empty the array
```

### Dictionaries

```gdscript
# Key-value pairs — like a map or JSON object
var player: Dictionary = {
    "name": "Alice",
    "health": 100,
    "level": 5,
    "position": Vector2(200, 150)
}

# Access values
print(player["name"])      # Alice
print(player.health)       # 100 (dot notation also works!)

# Add / modify
player["gold"] = 500       # add new key
player.health = 80         # modify existing key

# Check if key exists
if player.has("gold"):
    print("Player has gold: ", player.gold)

# Remove a key
player.erase("level")

# Loop through all key-value pairs
for key in player:
    print(key, " → ", player[key])

# Get all keys or values
print(player.keys())    # ["name", "health", "position", "gold"]
print(player.values())  # ["Alice", 80, Vector2(200, 150), 500]
```

**get() — safe access with a default:**
```gdscript
var damage = player.get("attack_power", 10)
# If "attack_power" doesn't exist, returns default 10 instead of crashing
```

---

## 10. Strings

```gdscript
var s: String = "Hello, World!"

# Basic operations
print(s.length())           # 13
print(s.to_upper())         # HELLO, WORLD!
print(s.to_lower())         # hello, world!
print(s.reverse())          # !dlroW ,olleH
print(s.strip_edges())      # removes leading/trailing whitespace

# Searching
print(s.contains("World"))  # true
print(s.begins_with("He"))  # true
print(s.ends_with("!"))     # true
print(s.find("World"))      # 7 (index), or -1 if not found

# Slicing
print(s.substr(7, 5))       # World  (start, length)
print(s.left(5))            # Hello
print(s.right(6))           # orld!

# Replacing
print(s.replace("World", "GDScript"))  # Hello, GDScript!

# Splitting and joining
var parts = "one,two,three".split(",")
print(parts)         # ["one", "two", "three"]

var joined = ",".join(["one", "two", "three"])
print(joined)        # one,two,three

# Converting types
var num: int = 42
var num_str: String = str(num)        # int → String
var back: int = int("42")             # String → int
var f: float = float("3.14")          # String → float

# Checking type
print("123".is_valid_int())           # true
print("12.5".is_valid_float())        # true
```

### String Formatting (very useful for UI/debug)

```gdscript
var name: String = "Alice"
var score: int = 1500
var health: float = 75.3

# Method 1: % formatting (like C printf)
print("Player: %s, Score: %d, Health: %.1f" % [name, score, health])
# → Player: Alice, Score: 1500, Health: 75.3

# Method 2: String formatting (GDScript 4 style, cleaner)
# Not a built-in — just use str() or manual concatenation
print("Player: " + name + ", Score: " + str(score))

# Method 3: format string with named keys
var template = "Name: {name}, Level: {lvl}"
print(template.format({"name": "Alice", "lvl": 5}))
# → Name: Alice, Level: 5
```

---

# 🟡 INTERMEDIATE

---

## 11. Nodes & the Scene Tree

**The most important concept in Godot.** Everything in a Godot game is a **Node**. The game world is a **tree of nodes**.

```
Main (Node)
├── Player (CharacterBody2D)
│   ├── Sprite2D
│   ├── CollisionShape2D
│   └── Camera2D
├── Level (Node2D)
│   ├── Ground (StaticBody2D)
│   └── Enemies (Node)
│       ├── Goblin (CharacterBody2D)
│       └── Orc (CharacterBody2D)
└── UI (CanvasLayer)
    ├── HealthBar (ProgressBar)
    └── ScoreLabel (Label)
```

**Getting references to nodes:**
```gdscript
extends Node

func _ready() -> void:
    # Method 1: $ shortcut (most common) — gets direct child by name
    var player = $Player
    var label = $UI/ScoreLabel    # path through children
    
    # Method 2: get_node() — same as $ but as a string
    var player2 = get_node("Player")
    var label2 = get_node("UI/ScoreLabel")
    
    # Method 3: get_parent() — get the node above you
    var parent = get_parent()
    
    # Method 4: find_child() — search by name anywhere below
    var hp_bar = find_child("HealthBar")
    
    # The scene root
    var root = get_tree().current_scene
```

**@onready — the safe way to get references:**
```gdscript
extends CharacterBody2D

# These are evaluated AFTER _ready() is called (when all nodes exist)
# Much safer than declaring them as plain var at the top
@onready var sprite: Sprite2D = $Sprite2D
@onready var collision: CollisionShape2D = $CollisionShape2D
@onready var health_bar: ProgressBar = %HealthBar  # % finds by Unique Name

func _ready() -> void:
    # sprite, collision, health_bar are all valid here
    sprite.modulate = Color.RED
```

**Adding and removing nodes at runtime:**
```gdscript
# Load a scene file
var bullet_scene: PackedScene = preload("res://bullet.tscn")

func shoot() -> void:
    # Create an instance of the scene
    var bullet = bullet_scene.instantiate()
    bullet.position = position
    bullet.velocity = Vector2(500, 0)
    
    # Add it to the scene tree
    get_parent().add_child(bullet)

# Remove a node safely (at end of frame)
func die() -> void:
    queue_free()   # ← ALWAYS use this, not free()

# Immediately free (dangerous — only use if you know what you're doing)
# node.free()
```

---

## 12. Node Lifecycle

**The engine calls these special functions automatically.** You override them to add your behavior.

```
Object created in memory
        ↓
   _init()            ← runs immediately when object is created
        ↓
Node added to scene tree
        ↓
   _enter_tree()      ← node is now in the tree, but children may not be
        ↓
All children are ready
        ↓
   _ready()           ← MOST USED — all nodes ready, safe to reference anything
        ↓
Every frame (render):
   _process(delta)    ← runs every render frame (60fps, 144fps, etc.)
        ↓
Every fixed tick (physics):
   _physics_process(delta)  ← runs at fixed rate (default 60Hz, always consistent)
        ↓
Input event received:
   _input(event)      ← runs when any input happens
   _unhandled_input(event)  ← runs only if no other node handled the input
        ↓
Node removed from tree
        ↓
   _exit_tree()       ← cleanup before removal
        ↓
   Object freed from memory
```

**Code example:**
```gdscript
extends Node2D

func _init() -> void:
    print("I was created!")

func _enter_tree() -> void:
    print("I joined the tree!")

func _ready() -> void:
    print("Everything is ready! Game starts here.")

func _process(delta: float) -> void:
    position.x += 100.0 * delta   # moves 100 pixels per second

func _physics_process(delta: float) -> void:
    velocity.x = 200.0
    move_and_slide()

func _exit_tree() -> void:
    print("I am being removed!")
```

**delta — the most important parameter:**
```gdscript
# BAD: speed depends on framerate
func _process(delta: float) -> void:
    position.x += 5   # moves 5 pixels per FRAME — inconsistent!

# GOOD: frame-rate independent
func _process(delta: float) -> void:
    position.x += 300.0 * delta  # always 300 pixels per SECOND
```

**_process vs _physics_process — when to use which:**

| Use `_process` | Use `_physics_process` |
|----------------|------------------------|
| Animations | Character movement |
| UI updates | Collision logic |
| Camera follow | Rigidbody forces |
| Timers/cooldowns | `move_and_slide()` |
| Non-physics lerps | Jumping / gravity |

---

## 13. Signals — Godot's Event System

**Signals are Godot's version of events/callbacks.** Instead of one node directly calling another's function (tight coupling), it *emits* a signal and other nodes *connect* to it.

### Built-in Signals

```gdscript
@onready var button: Button = $Button

func _ready() -> void:
    button.pressed.connect(_on_button_pressed)
    button.pressed.connect(func(): print("Button clicked!"))

func _on_button_pressed() -> void:
    print("Button was pressed!")
```

### Defining Your Own Signals

```gdscript
extends CharacterBody2D

signal health_changed(new_health: int)
signal died
signal collected_item(item_name: String, value: int)

var health: int = 100

func take_damage(amount: int) -> void:
    health -= amount
    health_changed.emit(health)
    
    if health <= 0:
        died.emit()
        queue_free()
```

**Connecting to a custom signal:**
```gdscript
extends Node

@onready var player: CharacterBody2D = $Player
@onready var health_bar: ProgressBar = $UI/HealthBar

func _ready() -> void:
    player.health_changed.connect(_on_player_health_changed)
    player.died.connect(_on_player_died)

func _on_player_health_changed(new_health: int) -> void:
    health_bar.value = new_health

func _on_player_died() -> void:
    get_tree().reload_current_scene()
```

**One-shot connection (auto-disconnects after first emit):**
```gdscript
some_signal.connect(my_func, CONNECT_ONE_SHOT)
```

---

## 14. Classes & Inheritance

**Every `.gd` file is implicitly a class.**

```gdscript
# enemy.gd
class_name Enemy
extends CharacterBody2D

var health: int = 50
var speed: float = 100.0
signal died

func take_damage(amount: int) -> void:
    health -= amount
    if health <= 0:
        died.emit()
        queue_free()
```

```gdscript
# boss.gd
class_name Boss
extends Enemy

func _ready() -> void:
    health = 500
    speed = 50.0

func take_damage(amount: int) -> void:
    super.take_damage(amount / 2)   # boss takes half damage
```

### is — type checking

```gdscript
var node = $SomeNode

if node is Goblin:
    var goblin = node as Goblin
    goblin.attack_damage = 20

if node is Enemy:
    (node as Enemy).take_damage(10)
```

---

## 15. Annotations

```gdscript
extends CharacterBody2D

@export var speed: float = 200.0
@export var health: int = 100
@export_range(0, 100) var volume: float = 75.0
@export_range(0, 500, 10) var damage: int = 50
@export var tint: Color = Color.WHITE
@export var target_node: Node2D
@export var spawn_points: Array[Vector2] = []

@onready var sprite: Sprite2D = $Sprite2D
@onready var anim_player: AnimationPlayer = $AnimationPlayer
@onready var health_bar: ProgressBar = %HealthBar  # Unique Name
```

---

## 16. Properties — Getters & Setters

```gdscript
extends Node

var _health: int = 100

var health: int:
    get:
        return _health
    set(value):
        _health = clamp(value, 0, 100)
        health_changed.emit(_health)

signal health_changed(new_health: int)

# score — auto-update UI label when it changes
var _score: int = 0
var score: int:
    get:
        return _score
    set(value):
        _score = max(0, value)
        $UI/ScoreLabel.text = "Score: " + str(_score)
```

---

## 17. Input Handling

```gdscript
extends CharacterBody2D

@export var speed: float = 200.0
@export var jump_force: float = 400.0
const GRAVITY: float = 980.0

func _physics_process(delta: float) -> void:
    if not is_on_floor():
        velocity.y += GRAVITY * delta
    
    var direction: float = 0.0
    if Input.is_action_pressed("ui_left"):
        direction = -1.0
    if Input.is_action_pressed("ui_right"):
        direction = 1.0
    velocity.x = direction * speed
    
    if Input.is_action_just_pressed("ui_accept") and is_on_floor():
        velocity.y = -jump_force
    
    move_and_slide()
```

**Input types:**

| Method | When it fires | Use for |
|--------|--------------|---------|
| `Input.is_action_pressed("x")` | Every frame while held | Movement |
| `Input.is_action_just_pressed("x")` | Only the frame you press | Jump, shoot |
| `Input.is_action_just_released("x")` | Only the frame you release | Charge attacks |

---

## 18. Resources & Scenes

```gdscript
# weapon_data.gd
class_name WeaponData
extends Resource

@export var weapon_name: String = "Sword"
@export var damage: int = 25
@export var attack_speed: float = 1.5
@export var is_ranged: bool = false
```

```gdscript
# player.gd
@export var equipped_weapon: WeaponData

func attack() -> void:
    if equipped_weapon:
        deal_damage(equipped_weapon.damage)
```

**Loading & Instancing Scenes:**
```gdscript
var bullet_scene: PackedScene = preload("res://scenes/bullet.tscn")

func spawn_bullet(spawn_pos: Vector2, direction: Vector2) -> void:
    var bullet = bullet_scene.instantiate()
    bullet.position = spawn_pos
    get_parent().add_child(bullet)

# Changing scenes
get_tree().change_scene_to_file("res://scenes/main_menu.tscn")
get_tree().reload_current_scene()
get_tree().quit()
```

---

## 19. Health System

A health system is one of the first things every game needs. Here's a complete, reusable setup.

**Scene structure:**
```
Player (CharacterBody2D)
├── Sprite2D
├── CollisionShape2D
├── InvincibilityTimer (Timer)
└── HurtFlashTimer (Timer)
```

```gdscript
# health_component.gd — reusable component you can attach to any enemy or player
class_name HealthComponent
extends Node

signal health_changed(current: int, maximum: int)
signal died
signal damage_taken(amount: int)
signal healed(amount: int)

@export var max_health: int = 100
@export var invincibility_duration: float = 1.0  # seconds of i-frames after hit

var current_health: int
var is_invincible: bool = false

func _ready() -> void:
    current_health = max_health

func take_damage(amount: int) -> void:
    if is_invincible or amount <= 0:
        return
    
    current_health -= amount
    current_health = max(current_health, 0)
    damage_taken.emit(amount)
    health_changed.emit(current_health, max_health)
    
    if current_health <= 0:
        died.emit()
        return
    
    # Start invincibility frames
    if invincibility_duration > 0.0:
        _start_invincibility()

func heal(amount: int) -> void:
    if amount <= 0:
        return
    current_health += amount
    current_health = min(current_health, max_health)
    healed.emit(amount)
    health_changed.emit(current_health, max_health)

func set_health(value: int) -> void:
    current_health = clamp(value, 0, max_health)
    health_changed.emit(current_health, max_health)

func get_health_percent() -> float:
    return float(current_health) / float(max_health)

func is_dead() -> bool:
    return current_health <= 0

func _start_invincibility() -> void:
    is_invincible = true
    await get_tree().create_timer(invincibility_duration).timeout
    is_invincible = false
```

**Attaching the health component to a player:**
```gdscript
# player.gd
extends CharacterBody2D

@onready var health: HealthComponent = $HealthComponent
@onready var sprite: Sprite2D = $Sprite2D
@onready var health_bar: ProgressBar = %HealthBar

func _ready() -> void:
    health.health_changed.connect(_on_health_changed)
    health.died.connect(_on_died)
    health.damage_taken.connect(_on_damage_taken)
    
    # Initialize the health bar
    health_bar.max_value = health.max_health
    health_bar.value = health.current_health

func _on_health_changed(current: int, maximum: int) -> void:
    health_bar.value = current

func _on_damage_taken(amount: int) -> void:
    # Flash the sprite red briefly
    _flash_hurt()

func _on_died() -> void:
    # Play death animation, then remove
    $AnimationPlayer.play("death")
    await $AnimationPlayer.animation_finished
    queue_free()

func _flash_hurt() -> void:
    sprite.modulate = Color.RED
    await get_tree().create_timer(0.1).timeout
    sprite.modulate = Color.WHITE

# Call this when a hazard or enemy hits the player
func _on_hitbox_body_entered(body: Node) -> void:
    if body.has_method("get_damage"):
        health.take_damage(body.get_damage())
```

**Damage numbers (floating text):**
```gdscript
# damage_number.gd — a Label3D or Label that floats up and fades
extends Label

func show_damage(amount: int, position: Vector2) -> void:
    text = str(amount)
    global_position = position
    
    var tween = create_tween()
    tween.set_parallel(true)
    tween.tween_property(self, "position:y", position.y - 50, 0.8)
    tween.tween_property(self, "modulate:a", 0.0, 0.8)
    await tween.finished
    queue_free()
```

---

## 20. State Machines

A state machine is how you manage complex behavior cleanly — no giant if/elif chains.

**Simple enum-based state machine:**
```gdscript
extends CharacterBody2D

enum State { IDLE, RUNNING, JUMPING, FALLING, ATTACKING, DEAD }

var current_state: State = State.IDLE
var previous_state: State = State.IDLE

@onready var anim: AnimationPlayer = $AnimationPlayer
@onready var sprite: Sprite2D = $Sprite2D

const SPEED: float = 200.0
const JUMP_FORCE: float = 450.0
const GRAVITY: float = 980.0

func _physics_process(delta: float) -> void:
    _handle_state(delta)
    move_and_slide()

func _handle_state(delta: float) -> void:
    match current_state:
        State.IDLE:
            _state_idle(delta)
        State.RUNNING:
            _state_running(delta)
        State.JUMPING:
            _state_jumping(delta)
        State.FALLING:
            _state_falling(delta)
        State.ATTACKING:
            _state_attacking(delta)
        State.DEAD:
            _state_dead(delta)

func _change_state(new_state: State) -> void:
    if new_state == current_state:
        return
    previous_state = current_state
    current_state = new_state
    _on_state_entered(new_state)

func _on_state_entered(state: State) -> void:
    match state:
        State.IDLE:
            anim.play("idle")
            velocity.x = 0
        State.RUNNING:
            anim.play("run")
        State.JUMPING:
            anim.play("jump")
            velocity.y = -JUMP_FORCE
        State.FALLING:
            anim.play("fall")
        State.ATTACKING:
            anim.play("attack")
        State.DEAD:
            anim.play("death")
            set_physics_process(false)

# --- State logic functions ---

func _state_idle(delta: float) -> void:
    _apply_gravity(delta)
    if not is_on_floor():
        _change_state(State.FALLING)
        return
    var dir = _get_input_direction()
    if dir != 0:
        _change_state(State.RUNNING)
    if Input.is_action_just_pressed("jump"):
        _change_state(State.JUMPING)
    if Input.is_action_just_pressed("attack"):
        _change_state(State.ATTACKING)

func _state_running(delta: float) -> void:
    _apply_gravity(delta)
    var dir = _get_input_direction()
    velocity.x = dir * SPEED
    if dir == 0:
        _change_state(State.IDLE)
    if Input.is_action_just_pressed("jump"):
        _change_state(State.JUMPING)
    if not is_on_floor():
        _change_state(State.FALLING)

func _state_jumping(delta: float) -> void:
    _apply_gravity(delta)
    var dir = _get_input_direction()
    velocity.x = dir * SPEED
    if velocity.y > 0:
        _change_state(State.FALLING)

func _state_falling(delta: float) -> void:
    _apply_gravity(delta)
    var dir = _get_input_direction()
    velocity.x = dir * SPEED
    if is_on_floor():
        _change_state(State.IDLE)

func _state_attacking(delta: float) -> void:
    velocity.x = 0  # stop moving while attacking
    # Attack ends when animation finishes (connect signal)

func _state_dead(_delta: float) -> void:
    pass  # do nothing — set_physics_process(false) already called

# --- Helpers ---

func _get_input_direction() -> float:
    return Input.get_axis("move_left", "move_right")

func _apply_gravity(delta: float) -> void:
    if not is_on_floor():
        velocity.y += GRAVITY * delta

func die() -> void:
    _change_state(State.DEAD)

func _on_attack_animation_finished() -> void:
    _change_state(State.IDLE)
```

---

## 21. Groups

Groups let you tag multiple nodes and call functions on all of them at once — like broadcasting a message.

```gdscript
# Adding nodes to groups:
# Method 1: In the Godot editor — select a node → Node tab → Groups → Add

# Method 2: In code
func _ready() -> void:
    add_to_group("enemies")
    add_to_group("damageable")

# Checking if in a group
if is_in_group("enemies"):
    print("I am an enemy")

# Removing from a group
remove_from_group("enemies")
```

**Calling a function on all nodes in a group:**
```gdscript
# From any script — call "take_damage" on every node in the "enemies" group
func explode_bomb() -> void:
    get_tree().call_group("enemies", "take_damage", 50)

# Send a signal to every node in a group
get_tree().call_group("ui_elements", "hide")
get_tree().call_group("lights", "turn_off")

# Get all nodes in a group as an array
var all_enemies: Array = get_tree().get_nodes_in_group("enemies")
print("Enemies alive: ", all_enemies.size())

for enemy in all_enemies:
    enemy.set_target(player)
```

**Practical group patterns:**
```gdscript
# Pause all enemies when pausing the game
func pause_game() -> void:
    get_tree().call_group("enemies", "set_physics_process", false)
    get_tree().call_group("enemies", "set_process", false)

# Heal all players in co-op game
func heal_all_players(amount: int) -> void:
    var players = get_tree().get_nodes_in_group("players")
    for p in players:
        if p.has_method("heal"):
            p.heal(amount)

# Check if any enemy is alive
func any_enemy_alive() -> bool:
    return get_tree().get_nodes_in_group("enemies").size() > 0
```

---

## 22. Inventory System

A basic slot-based inventory using an array of dictionaries.

```gdscript
# inventory.gd
class_name Inventory
extends Node

signal item_added(item: Dictionary)
signal item_removed(item: Dictionary)
signal item_used(item: Dictionary)
signal inventory_full

@export var max_slots: int = 20

var slots: Array[Dictionary] = []

func add_item(item_name: String, quantity: int = 1, item_data: Dictionary = {}) -> bool:
    # Try to stack with existing item first
    for slot in slots:
        if slot["name"] == item_name and slot.get("stackable", true):
            slot["quantity"] += quantity
            item_added.emit(slot)
            return true
    
    # Add new slot
    if slots.size() >= max_slots:
        inventory_full.emit()
        return false
    
    var item = {"name": item_name, "quantity": quantity}
    item.merge(item_data)
    slots.append(item)
    item_added.emit(item)
    return true

func remove_item(item_name: String, quantity: int = 1) -> bool:
    for i in slots.size():
        if slots[i]["name"] == item_name:
            slots[i]["quantity"] -= quantity
            if slots[i]["quantity"] <= 0:
                var removed = slots[i]
                slots.remove_at(i)
                item_removed.emit(removed)
            return true
    return false  # item not found

func use_item(item_name: String) -> bool:
    for slot in slots:
        if slot["name"] == item_name:
            item_used.emit(slot)
            remove_item(item_name, 1)
            return true
    return false

func has_item(item_name: String, quantity: int = 1) -> bool:
    for slot in slots:
        if slot["name"] == item_name and slot["quantity"] >= quantity:
            return true
    return false

func get_item(item_name: String) -> Dictionary:
    for slot in slots:
        if slot["name"] == item_name:
            return slot
    return {}

func get_total_quantity(item_name: String) -> int:
    for slot in slots:
        if slot["name"] == item_name:
            return slot["quantity"]
    return 0

func clear() -> void:
    slots.clear()
```

**Using the inventory:**
```gdscript
# player.gd
@onready var inventory: Inventory = $Inventory

func _ready() -> void:
    inventory.item_added.connect(_on_item_added)
    inventory.inventory_full.connect(func(): print("Inventory full!"))

func pick_up_item(item_name: String) -> void:
    var success = inventory.add_item(item_name, 1)
    if success:
        print("Picked up: ", item_name)

func use_health_potion() -> void:
    if inventory.use_item("health_potion"):
        $HealthComponent.heal(50)

func _on_item_added(item: Dictionary) -> void:
    print("Got: ", item["name"], " x", item["quantity"])
```

---

## 23. UI & HUD Systems

### Health Bar

```gdscript
# health_bar.gd — attach to a ProgressBar node
extends ProgressBar

@export var smooth_speed: float = 5.0  # how fast bar fills/drains visually

var _target_value: float = 0.0

func _ready() -> void:
    _target_value = value

func set_health(current: int, maximum: int) -> void:
    max_value = maximum
    _target_value = current

func _process(delta: float) -> void:
    # Smooth bar animation
    value = lerp(value, _target_value, smooth_speed * delta)
    
    # Change color based on health percent
    var percent = value / max_value
    if percent > 0.5:
        modulate = Color.GREEN
    elif percent > 0.25:
        modulate = Color.YELLOW
    else:
        modulate = Color.RED
```

### Score Counter

```gdscript
# score_label.gd
extends Label

var _displayed_score: int = 0
var _target_score: int = 0

func add_score(points: int) -> void:
    _target_score += points
    _animate_score()

func _animate_score() -> void:
    var tween = create_tween()
    tween.tween_method(_set_displayed_score, _displayed_score, _target_score, 0.4)

func _set_displayed_score(value: int) -> void:
    _displayed_score = value
    text = "Score: %d" % _displayed_score
```

### Pause Menu

```gdscript
# pause_menu.gd
extends CanvasLayer

@onready var panel: Panel = $Panel

func _ready() -> void:
    panel.hide()

func _unhandled_input(event: InputEvent) -> void:
    if event.is_action_just_pressed("ui_cancel"):
        toggle_pause()

func toggle_pause() -> void:
    get_tree().paused = !get_tree().paused
    panel.visible = get_tree().paused

func _on_resume_pressed() -> void:
    toggle_pause()

func _on_quit_pressed() -> void:
    get_tree().paused = false
    get_tree().change_scene_to_file("res://scenes/main_menu.tscn")

func _on_restart_pressed() -> void:
    get_tree().paused = false
    get_tree().reload_current_scene()
```

> **Important:** Any node you want to keep running during pause must have `process_mode = ALWAYS` set in the Inspector.

### Game Over Screen

```gdscript
# game_over.gd
extends CanvasLayer

@onready var score_label: Label = $Panel/ScoreLabel
@onready var high_score_label: Label = $Panel/HighScoreLabel

func _ready() -> void:
    hide()

func show_game_over(final_score: int, high_score: int) -> void:
    show()
    score_label.text = "Score: %d" % final_score
    high_score_label.text = "Best: %d" % high_score
    
    # Animate in
    modulate.a = 0.0
    var tween = create_tween()
    tween.tween_property(self, "modulate:a", 1.0, 0.5)

func _on_retry_pressed() -> void:
    get_tree().reload_current_scene()

func _on_menu_pressed() -> void:
    get_tree().change_scene_to_file("res://scenes/main_menu.tscn")
```

---

## 24. Enemy AI Basics

### Chase & Patrol AI

```gdscript
# enemy_ai.gd
extends CharacterBody2D

enum AIState { PATROL, CHASE, ATTACK, RETURN }

@export var patrol_speed: float = 80.0
@export var chase_speed: float = 160.0
@export var detection_range: float = 200.0
@export var attack_range: float = 40.0
@export var patrol_distance: float = 150.0
@export var attack_cooldown: float = 1.5

var ai_state: AIState = AIState.PATROL
var player: Node2D = null
var patrol_origin: Vector2
var patrol_direction: float = 1.0
var attack_timer: float = 0.0

const GRAVITY: float = 980.0

func _ready() -> void:
    patrol_origin = global_position
    # Find the player node — assumes it's in the "players" group
    var players = get_tree().get_nodes_in_group("players")
    if players.size() > 0:
        player = players[0]

func _physics_process(delta: float) -> void:
    if not is_on_floor():
        velocity.y += GRAVITY * delta
    
    attack_timer -= delta
    
    match ai_state:
        AIState.PATROL:
            _do_patrol(delta)
        AIState.CHASE:
            _do_chase(delta)
        AIState.ATTACK:
            _do_attack(delta)
        AIState.RETURN:
            _do_return(delta)
    
    move_and_slide()

func _do_patrol(_delta: float) -> void:
    velocity.x = patrol_speed * patrol_direction
    
    # Flip direction at patrol boundary
    var dist_from_origin = global_position.x - patrol_origin.x
    if abs(dist_from_origin) >= patrol_distance:
        patrol_direction *= -1.0
    
    # Check for player
    if player and _can_see_player():
        ai_state = AIState.CHASE

func _do_chase(_delta: float) -> void:
    if not is_instance_valid(player):
        ai_state = AIState.RETURN
        return
    
    var dist = global_position.distance_to(player.global_position)
    
    if dist <= attack_range:
        ai_state = AIState.ATTACK
        velocity.x = 0
        return
    
    if dist > detection_range * 1.5:
        ai_state = AIState.RETURN
        return
    
    # Move toward player
    var dir = sign(player.global_position.x - global_position.x)
    velocity.x = chase_speed * dir

func _do_attack(_delta: float) -> void:
    velocity.x = 0
    
    if not is_instance_valid(player):
        ai_state = AIState.PATROL
        return
    
    var dist = global_position.distance_to(player.global_position)
    if dist > attack_range:
        ai_state = AIState.CHASE
        return
    
    if attack_timer <= 0.0:
        _perform_attack()
        attack_timer = attack_cooldown

func _do_return(_delta: float) -> void:
    var dir = sign(patrol_origin.x - global_position.x)
    velocity.x = patrol_speed * dir
    
    if global_position.distance_to(patrol_origin) < 5.0:
        ai_state = AIState.PATROL
        velocity.x = 0

func _can_see_player() -> bool:
    if not is_instance_valid(player):
        return false
    return global_position.distance_to(player.global_position) <= detection_range

func _perform_attack() -> void:
    if player and player.has_method("take_damage"):
        player.take_damage(10)
    $AnimationPlayer.play("attack")
```

---

## 25. Collision Layers & Masks

Godot has 32 collision layers. **Layer** = what this object IS. **Mask** = what this object DETECTS.

```
Layer 1 — Player
Layer 2 — Enemies
Layer 3 — Player Bullets
Layer 4 — Enemy Bullets
Layer 5 — World / Ground
Layer 6 — Pickups / Items
```

**Set in code:**
```gdscript
# Set layer and mask using bit flags
# Bit 0 = Layer 1, Bit 1 = Layer 2, etc.

func _ready() -> void:
    # Player is on layer 1, detects enemies (2) and world (5) and pickups (6)
    collision_layer = 1          # binary: ...00001
    collision_mask  = 0b110010   # layers 2, 5, 6

    # Or set individual bits:
    set_collision_layer_value(1, true)   # layer 1 ON
    set_collision_mask_value(2, true)    # detect layer 2
    set_collision_mask_value(5, true)    # detect layer 5

# Enemy bullet: is on layer 4, only hits player (layer 1)
func setup_enemy_bullet() -> void:
    collision_layer = 8   # layer 4 (2^3)
    collision_mask  = 1   # layer 1

# Pickup: on layer 6, detected only by player
func setup_pickup() -> void:
    collision_layer = 32   # layer 6 (2^5)
    collision_mask  = 0    # doesn't detect anything itself

# Check collision layer in code
if body.collision_layer & 2:  # bitwise AND — checks if layer 2 is set
    print("Hit an enemy!")
```

**Why this matters:**
- Player bullets should NOT hit the player
- Enemy bullets should NOT hit other enemies
- Pickups should NOT block movement
- Setting masks correctly = huge performance gain (skips useless checks)

---

## 26. Spawners & Object Instancing

### Basic Spawner

```gdscript
# spawner.gd
extends Node2D

@export var scene_to_spawn: PackedScene
@export var spawn_interval: float = 2.0
@export var max_alive: int = 10
@export var spawn_radius: float = 0.0  # 0 = at this node's position

var _alive_count: int = 0

func _ready() -> void:
    _start_spawn_loop()

func _start_spawn_loop() -> void:
    while true:
        await get_tree().create_timer(spawn_interval).timeout
        if _alive_count < max_alive:
            _spawn_one()

func _spawn_one() -> void:
    if not scene_to_spawn:
        return
    
    var instance = scene_to_spawn.instantiate()
    
    # Random position within radius
    var offset = Vector2.ZERO
    if spawn_radius > 0.0:
        offset = Vector2(randf_range(-spawn_radius, spawn_radius),
                         randf_range(-spawn_radius, spawn_radius))
    
    instance.global_position = global_position + offset
    get_parent().add_child(instance)
    _alive_count += 1
    
    # Track when it dies
    if instance.has_signal("died"):
        instance.died.connect(func(): _alive_count -= 1)
    instance.tree_exited.connect(func(): _alive_count = max(_alive_count - 1, 0))
```

### Object Pool (for bullets / particles — avoid instantiate every frame)

```gdscript
# object_pool.gd
class_name ObjectPool
extends Node

@export var scene: PackedScene
@export var pool_size: int = 30

var _pool: Array[Node] = []

func _ready() -> void:
    for i in pool_size:
        var obj = scene.instantiate()
        obj.visible = false
        obj.set_physics_process(false)
        add_child(obj)
        _pool.append(obj)

func get_object() -> Node:
    for obj in _pool:
        if not obj.visible:
            obj.visible = true
            obj.set_physics_process(true)
            return obj
    # Pool exhausted — optionally expand it
    var new_obj = scene.instantiate()
    add_child(new_obj)
    _pool.append(new_obj)
    return new_obj

func return_object(obj: Node) -> void:
    obj.visible = false
    obj.set_physics_process(false)
    obj.position = Vector2.ZERO

# Usage example — bullets:
# var bullet = bullet_pool.get_object()
# bullet.global_position = gun_position
# bullet.direction = aim_direction
# When bullet hits: bullet_pool.return_object(bullet)
```

---

## 27. Audio Manager

A singleton that handles all sound/music — so you never have to drag AudioStreamPlayer nodes around manually.

```gdscript
# audio_manager.gd — set this as an Autoload named "AudioManager"
extends Node

@export var music_bus: String = "Music"
@export var sfx_bus: String = "SFX"

var _music_player: AudioStreamPlayer
var _sfx_players: Array[AudioStreamPlayer] = []
const SFX_POOL_SIZE: int = 8

func _ready() -> void:
    # Music player
    _music_player = AudioStreamPlayer.new()
    _music_player.bus = music_bus
    add_child(_music_player)
    
    # SFX pool (play multiple sounds at once)
    for i in SFX_POOL_SIZE:
        var p = AudioStreamPlayer.new()
        p.bus = sfx_bus
        add_child(p)
        _sfx_players.append(p)

# --- Music ---

func play_music(stream: AudioStream, fade_in: float = 1.0) -> void:
    if _music_player.stream == stream and _music_player.playing:
        return
    _music_player.stream = stream
    _music_player.volume_db = -80.0
    _music_player.play()
    
    var tween = create_tween()
    tween.tween_property(_music_player, "volume_db", 0.0, fade_in)

func stop_music(fade_out: float = 1.0) -> void:
    var tween = create_tween()
    tween.tween_property(_music_player, "volume_db", -80.0, fade_out)
    await tween.finished
    _music_player.stop()

func set_music_volume(volume_db: float) -> void:
    AudioServer.set_bus_volume_db(AudioServer.get_bus_index(music_bus), volume_db)

# --- SFX ---

func play_sfx(stream: AudioStream, volume_db: float = 0.0, pitch: float = 1.0) -> void:
    var player = _get_free_sfx_player()
    if not player:
        return
    player.stream = stream
    player.volume_db = volume_db
    player.pitch_scale = pitch
    player.play()

func play_sfx_random_pitch(stream: AudioStream, pitch_min: float = 0.9, pitch_max: float = 1.1) -> void:
    play_sfx(stream, 0.0, randf_range(pitch_min, pitch_max))

func set_sfx_volume(volume_db: float) -> void:
    AudioServer.set_bus_volume_db(AudioServer.get_bus_index(sfx_bus), volume_db)

func _get_free_sfx_player() -> AudioStreamPlayer:
    for p in _sfx_players:
        if not p.playing:
            return p
    return null  # all busy — optionally expand pool
```

**Using AudioManager from anywhere:**
```gdscript
# Preload sounds at top of your script
const SFX_JUMP: AudioStream = preload("res://audio/jump.wav")
const SFX_HIT: AudioStream = preload("res://audio/hit.wav")
const MUSIC_LEVEL1: AudioStream = preload("res://audio/level1.ogg")

func _ready() -> void:
    AudioManager.play_music(MUSIC_LEVEL1)

func jump() -> void:
    AudioManager.play_sfx(SFX_JUMP)

func take_damage(amount: int) -> void:
    AudioManager.play_sfx_random_pitch(SFX_HIT, 0.85, 1.15)
```

---

## 28. Scene Transitions with Animations

A polished fade-to-black transition between scenes.

```gdscript
# scene_transition.gd — Autoload named "SceneTransition"
extends CanvasLayer

@onready var overlay: ColorRect = $Overlay
@onready var anim: AnimationPlayer = $AnimationPlayer

var _is_transitioning: bool = false

func _ready() -> void:
    overlay.modulate.a = 0.0
    overlay.color = Color.BLACK

func change_scene(path: String, fade_duration: float = 0.4) -> void:
    if _is_transitioning:
        return
    _is_transitioning = true
    
    # Fade to black
    var fade_out = create_tween()
    fade_out.tween_property(overlay, "modulate:a", 1.0, fade_duration)
    await fade_out.finished
    
    # Change scene
    get_tree().change_scene_to_file(path)
    
    # Wait one frame for scene to load
    await get_tree().process_frame
    
    # Fade back in
    var fade_in = create_tween()
    fade_in.tween_property(overlay, "modulate:a", 0.0, fade_duration)
    await fade_in.finished
    
    _is_transitioning = false

func flash(color: Color = Color.WHITE, duration: float = 0.2) -> void:
    overlay.color = color
    var tween = create_tween()
    tween.tween_property(overlay, "modulate:a", 1.0, duration * 0.1)
    tween.tween_property(overlay, "modulate:a", 0.0, duration * 0.9)
    overlay.color = Color.BLACK
```

**Using it:**
```gdscript
# From anywhere — smooth scene change
SceneTransition.change_scene("res://scenes/level_2.tscn")

# Flash white on hit
SceneTransition.flash(Color.WHITE, 0.15)
```

---

## 29. Save & Load System

```gdscript
# save_system.gd — Autoload named "SaveSystem"
extends Node

const SAVE_PATH: String = "user://save.json"

func save(data: Dictionary) -> bool:
    var file = FileAccess.open(SAVE_PATH, FileAccess.WRITE)
    if not file:
        push_error("Could not open save file for writing")
        return false
    file.store_string(JSON.stringify(data, "\t"))
    return true

func load() -> Dictionary:
    if not FileAccess.file_exists(SAVE_PATH):
        return {}
    var file = FileAccess.open(SAVE_PATH, FileAccess.READ)
    if not file:
        return {}
    var text = file.get_as_text()
    var result = JSON.parse_string(text)
    if result == null:
        push_error("Corrupt save file")
        return {}
    return result

func delete_save() -> void:
    if FileAccess.file_exists(SAVE_PATH):
        DirAccess.remove_absolute(SAVE_PATH)

func has_save() -> bool:
    return FileAccess.file_exists(SAVE_PATH)
```

**Using the save system:**
```gdscript
# Save game state
func save_game() -> void:
    var data = {
        "player_health": $Player.health.current_health,
        "score": GameManager.score,
        "level": GameManager.current_level,
        "inventory": $Player.inventory.slots,
        "player_position": {
            "x": $Player.global_position.x,
            "y": $Player.global_position.y
        }
    }
    SaveSystem.save(data)
    print("Game saved!")

# Load game state
func load_game() -> void:
    var data = SaveSystem.load()
    if data.is_empty():
        print("No save found")
        return
    
    $Player.health.set_health(data.get("player_health", 100))
    GameManager.score = data.get("score", 0)
    GameManager.current_level = data.get("level", 1)
    
    var pos = data.get("player_position", {"x": 0, "y": 0})
    $Player.global_position = Vector2(pos["x"], pos["y"])
```

---

# 🔴 ADVANCED

---

## 30. Static Typing & Performance

GDScript is "gradually typed" — you can mix typed and untyped code. But **typed code is faster and safer.**

```gdscript
# UNTYPED — flexible, but slower and no autocomplete
var speed = 200
func move(delta):
    position.x += speed * delta

# TYPED — better performance, full autocomplete, compile-time errors
var speed: float = 200.0
func move(delta: float) -> void:
    position.x += speed * delta
```

**Typed vs untyped arrays:**
```gdscript
var untyped_array: Array = [1, 2, 3, 4, 5]       # slower
var typed_array: Array[int] = [1, 2, 3, 4, 5]    # faster

# Much faster when iterating — engine knows each element is int
for n in typed_array:
    pass
```

**int vs float — avoid accidental integer division:**
```gdscript
var a: int = 7
var b: int = 2

print(a / b)               # 3  — integer division!
print(float(a) / float(b)) # 3.5 — correct
print(a / 2.0)             # 3.5 — mixing int and float gives float
```

**Performance tips:**
```gdscript
# Cache node references — don't call get_node() every frame
@onready var sprite := $Sprite2D

# Disable processing when not needed
func pause_enemy() -> void:
    set_process(false)
    set_physics_process(false)

# Use is_instance_valid() for freed nodes
if is_instance_valid(enemy):
    enemy.take_damage(10)
```

---

## 31. Coroutines & await

**Pause a function and wait for something without freezing the game.**

### Waiting for a timer

```gdscript
func _ready() -> void:
    print("3...")
    await get_tree().create_timer(1.0).timeout
    print("2...")
    await get_tree().create_timer(1.0).timeout
    print("1...")
    await get_tree().create_timer(1.0).timeout
    print("GO!")
```

### Waiting for a signal

```gdscript
func do_attack_sequence() -> void:
    $AnimationPlayer.play("attack")
    await $AnimationPlayer.animation_finished
    $AnimationPlayer.play("idle")
```

### Cutscene example

```gdscript
func play_intro_cutscene() -> void:
    $FadePanel.visible = true
    await get_tree().create_timer(1.0).timeout
    
    var tween = create_tween()
    tween.tween_property($FadePanel, "modulate:a", 0.0, 1.5)
    await tween.finished
    
    $DialogBox.show_text("Welcome, brave hero...")
    await $DialogBox.dialog_finished
    
    $Player.can_move = true
```

### Tween animations in code

```gdscript
func bounce_object() -> void:
    var tween = create_tween()
    tween.set_ease(Tween.EASE_OUT)
    tween.set_trans(Tween.TRANS_BOUNCE)
    tween.tween_property(self, "position:y", position.y - 100.0, 0.5)
    tween.tween_property(self, "position:y", position.y, 0.5)
    await tween.finished
```

---

## 32. Autoloads (Singletons)

**An Autoload** is a script loaded once and accessible from **anywhere** in your project.

**Setting up:**
```
Project > Project Settings > Autoload
→ Add a .gd file → Give it a name → Available globally
```

```gdscript
# game_manager.gd
extends Node

var score: int = 0
var lives: int = 3
var high_score: int = 0
var current_level: int = 1

signal score_changed(new_score: int)

func add_score(points: int) -> void:
    score += points
    if score > high_score:
        high_score = score
    score_changed.emit(score)

func lose_life() -> void:
    lives -= 1
    if lives <= 0:
        get_tree().change_scene_to_file("res://scenes/game_over.tscn")

func next_level() -> void:
    current_level += 1
    get_tree().change_scene_to_file("res://scenes/level_%d.tscn" % current_level)
```

**Using it anywhere:**
```gdscript
func collect_coin() -> void:
    GameManager.add_score(10)

func _ready() -> void:
    GameManager.score_changed.connect(_on_score_changed)
```

---

## 33. Camera Effects & Cinematics

Cameras are where feel comes from. A good camera makes your game feel alive — a bad one makes it feel stiff.

### Screen Shake

```gdscript
# camera_shake.gd — attach to your Camera2D
extends Camera2D

var _shake_strength: float = 0.0
var _shake_decay: float = 5.0   # how fast shake fades
var _noise: FastNoiseLite

func _ready() -> void:
    _noise = FastNoiseLite.new()
    _noise.seed = randi()
    _noise.frequency = 0.5

func shake(strength: float, duration: float = 0.0) -> void:
    _shake_strength = strength
    if duration > 0.0:
        await get_tree().create_timer(duration).timeout
        _shake_strength = 0.0

func _process(delta: float) -> void:
    if _shake_strength > 0.0:
        var time = Time.get_ticks_msec() / 1000.0
        offset = Vector2(
            _noise.get_noise_2d(time * 50.0, 0.0),
            _noise.get_noise_2d(0.0, time * 50.0)
        ) * _shake_strength
        _shake_strength = max(0.0, _shake_strength - _shake_decay * delta)
    else:
        offset = Vector2.ZERO
```

**Using shake:**
```gdscript
# On explosion
$Camera2D.shake(15.0, 0.4)

# On hit
$Camera2D.shake(5.0)
```

### Smooth Camera Follow with Lag

```gdscript
extends Camera2D

@export var target: Node2D
@export var follow_speed: float = 5.0       # lower = more lag
@export var look_ahead_distance: float = 80.0  # offset toward movement direction

var _velocity_smoothed: Vector2 = Vector2.ZERO

func _process(delta: float) -> void:
    if not is_instance_valid(target):
        return
    
    # Smooth velocity estimate for look-ahead
    if target.has_method("get_velocity"):
        var vel = target.get_velocity()
        _velocity_smoothed = _velocity_smoothed.lerp(vel, 5.0 * delta)
    
    var look_ahead = _velocity_smoothed.normalized() * look_ahead_distance
    var target_pos = target.global_position + look_ahead
    
    global_position = global_position.lerp(target_pos, follow_speed * delta)
```

### Camera Zoom (smooth)

```gdscript
extends Camera2D

@export var default_zoom: float = 1.0
@export var zoomed_in: float = 1.5
@export var zoom_speed: float = 4.0

var _target_zoom: float = 1.0

func _ready() -> void:
    zoom = Vector2(default_zoom, default_zoom)
    _target_zoom = default_zoom

func zoom_in() -> void:
    _target_zoom = zoomed_in

func zoom_out() -> void:
    _target_zoom = default_zoom

func zoom_to(value: float) -> void:
    _target_zoom = value

func _process(delta: float) -> void:
    var current = zoom.x
    var new_zoom = lerp(current, _target_zoom, zoom_speed * delta)
    zoom = Vector2(new_zoom, new_zoom)
```

### Camera Pan / Cutscene (Tween-based)

```gdscript
extends Camera2D

var _original_position: Vector2

func pan_to(target_pos: Vector2, duration: float = 1.0) -> void:
    _original_position = global_position
    var tween = create_tween()
    tween.set_ease(Tween.EASE_IN_OUT)
    tween.set_trans(Tween.TRANS_CUBIC)
    tween.tween_property(self, "global_position", target_pos, duration)
    await tween.finished

func pan_back(duration: float = 1.0) -> void:
    var tween = create_tween()
    tween.set_ease(Tween.EASE_IN_OUT)
    tween.set_trans(Tween.TRANS_CUBIC)
    tween.tween_property(self, "global_position", _original_position, duration)
    await tween.finished

# Example cutscene
func play_cutscene() -> void:
    position_smoothing_enabled = false   # disable smooth follow during cutscene
    await pan_to(boss_spawn_position, 1.5)
    await get_tree().create_timer(1.0).timeout
    await pan_back(1.0)
    position_smoothing_enabled = true
```

### Camera Limits (clamp to world bounds)

```gdscript
extends Camera2D

func set_world_bounds(rect: Rect2) -> void:
    limit_left   = int(rect.position.x)
    limit_top    = int(rect.position.y)
    limit_right  = int(rect.position.x + rect.size.x)
    limit_bottom = int(rect.position.y + rect.size.y)

# Or set in _ready from a TileMap:
func _ready() -> void:
    var tilemap: TileMap = $TileMap
    var map_rect = tilemap.get_used_rect()
    var tile_size = tilemap.tile_set.tile_size
    
    limit_left   = map_rect.position.x * tile_size.x
    limit_top    = map_rect.position.y * tile_size.y
    limit_right  = map_rect.end.x * tile_size.x
    limit_bottom = map_rect.end.y * tile_size.y
```

### Camera Impulse (hit feedback snap)

```gdscript
extends Camera2D

func impulse(direction: Vector2, strength: float) -> void:
    # Snap camera in a direction then spring back
    var tween = create_tween()
    tween.set_ease(Tween.EASE_OUT)
    tween.set_trans(Tween.TRANS_SPRING)
    tween.tween_property(self, "offset", direction * strength, 0.08)
    tween.tween_property(self, "offset", Vector2.ZERO, 0.3)

# Usage: camera.impulse(Vector2.LEFT, 12.0)  # recoil when shooting right
```

### Cinematic Letterbox (black bars)

```gdscript
# letterbox.gd — attach to a CanvasLayer with two ColorRect bars
extends CanvasLayer

@onready var top_bar: ColorRect = $TopBar
@onready var bot_bar: ColorRect = $BottomBar

const BAR_HEIGHT: float = 60.0

func _ready() -> void:
    # Start hidden
    top_bar.size.y = 0
    bot_bar.size.y = 0

func show_letterbox(duration: float = 0.4) -> void:
    var tween = create_tween()
    tween.set_parallel(true)
    tween.tween_property(top_bar, "size:y", BAR_HEIGHT, duration)
    tween.tween_property(bot_bar, "size:y", BAR_HEIGHT, duration)

func hide_letterbox(duration: float = 0.4) -> void:
    var tween = create_tween()
    tween.set_parallel(true)
    tween.tween_property(top_bar, "size:y", 0.0, duration)
    tween.tween_property(bot_bar, "size:y", 0.0, duration)
```

### Camera Tilt (on turn / drift)

```gdscript
extends Camera2D

@export var max_tilt_degrees: float = 4.0
@export var tilt_speed: float = 3.0

var _target_rotation: float = 0.0

func tilt_from_velocity(velocity_x: float, max_speed: float) -> void:
    # Tilt right when moving right, left when moving left
    var tilt_ratio = clamp(velocity_x / max_speed, -1.0, 1.0)
    _target_rotation = deg_to_rad(tilt_ratio * max_tilt_degrees)

func _process(delta: float) -> void:
    rotation = lerp(rotation, _target_rotation, tilt_speed * delta)

# In your player script:
# func _physics_process(delta):
#     move_and_slide()
#     $Camera2D.tilt_from_velocity(velocity.x, SPEED)
```

---

## 34. Post-Processing & Screen Effects

Most of these use **shaders** (see section 35) or **WorldEnvironment**. Here's how to control them from GDScript.

### Screen Flash (hit / heal / level up)

```gdscript
# screen_flash.gd — attach to a CanvasLayer with a full-screen ColorRect
extends CanvasLayer

@onready var rect: ColorRect = $ColorRect

func _ready() -> void:
    rect.modulate.a = 0.0
    rect.mouse_filter = Control.MOUSE_FILTER_IGNORE

func flash(color: Color = Color.WHITE, peak_alpha: float = 0.6, duration: float = 0.2) -> void:
    rect.color = color
    var tween = create_tween()
    # Quick flash in, slow fade out
    tween.tween_property(rect, "modulate:a", peak_alpha, duration * 0.1)
    tween.tween_property(rect, "modulate:a", 0.0, duration * 0.9)

# Common usages:
# flash(Color.WHITE, 0.5, 0.2)   — hit flash
# flash(Color.RED, 0.4, 0.3)     — damage flash
# flash(Color.GREEN, 0.3, 0.4)   — heal flash
# flash(Color.BLACK, 1.0, 0.5)   — death blackout
```

### Bloom Control via WorldEnvironment

```gdscript
# Control bloom intensity from code (e.g., on nitro / speed boost)
extends Node

@onready var env: WorldEnvironment = $WorldEnvironment

func set_bloom(intensity: float) -> void:
    env.environment.glow_enabled = intensity > 0.0
    env.environment.glow_intensity = intensity
    env.environment.glow_bloom = clamp(intensity * 0.5, 0.0, 1.0)

func bloom_spike(peak: float = 2.0, duration: float = 0.3) -> void:
    var tween = create_tween()
    tween.tween_method(set_bloom, env.environment.glow_intensity, peak, duration * 0.2)
    tween.tween_method(set_bloom, peak, 0.3, duration * 0.8)

# On nitro boost:
# $EffectsManager.bloom_spike(3.0, 0.5)
```

### Color Grading / Tone Mapping

```gdscript
# Fade between two color grades (e.g., normal → danger zone)
extends Node

@onready var env: WorldEnvironment = $WorldEnvironment

func set_saturation(value: float) -> void:
    env.environment.adjustment_saturation = value

func set_brightness(value: float) -> void:
    env.environment.adjustment_brightness = value

func set_contrast(value: float) -> void:
    env.environment.adjustment_contrast = value

func transition_to_danger_look(duration: float = 1.0) -> void:
    var tween = create_tween()
    tween.set_parallel(true)
    tween.tween_method(set_saturation, 1.0, 0.3, duration)  # desaturate
    tween.tween_method(set_brightness, 1.0, 0.8, duration)  # darken
    tween.tween_method(set_contrast, 1.0, 1.4, duration)    # high contrast

func transition_to_normal(duration: float = 1.0) -> void:
    var tween = create_tween()
    tween.set_parallel(true)
    tween.tween_method(set_saturation, 0.3, 1.0, duration)
    tween.tween_method(set_brightness, 0.8, 1.0, duration)
    tween.tween_method(set_contrast, 1.4, 1.0, duration)
```

### Chromatic Aberration (shader-controlled from GDScript)

> Requires the shader below. Attach it to a `ColorRect` covering the full screen.

```gdscript
# chromatic_aberration_controller.gd
extends ColorRect

# Assumes shader is already applied to this ColorRect's material
func set_aberration(strength: float) -> void:
    material.set_shader_parameter("strength", strength)

func aberration_pulse(peak: float = 0.008, duration: float = 0.3) -> void:
    var tween = create_tween()
    tween.tween_method(set_aberration, 0.0, peak, duration * 0.15)
    tween.tween_method(set_aberration, peak, 0.0, duration * 0.85)
```

### Speed Lines (2D — particle-based)

```gdscript
# speed_lines_controller.gd
extends GPUParticles2D

@export var max_speed: float = 400.0   # player max speed to compare against

func set_speed_intensity(current_speed: float) -> void:
    var ratio = clamp(current_speed / max_speed, 0.0, 1.0)
    amount_ratio = ratio                       # more particles at high speed
    emitting = ratio > 0.1
    
    # Scale alpha and speed with intensity
    var mat = process_material as ParticleProcessMaterial
    if mat:
        mat.initial_velocity_min = lerp(50.0, 500.0, ratio)
        mat.initial_velocity_max = lerp(100.0, 800.0, ratio)

# In player _physics_process:
# $SpeedLines.set_speed_intensity(velocity.length())
```

### Vignette (dark edges — shader-controlled)

```gdscript
# vignette_controller.gd
extends ColorRect

# Shader parameter: "intensity" (0.0 = none, 1.0 = full)
func set_vignette(intensity: float) -> void:
    material.set_shader_parameter("intensity", clamp(intensity, 0.0, 1.0))

func pulse_vignette(strength: float = 0.6, duration: float = 0.5) -> void:
    var tween = create_tween()
    tween.tween_method(set_vignette, get_vignette(), strength, duration * 0.3)
    tween.tween_method(set_vignette, strength, get_vignette(), duration * 0.7)

func get_vignette() -> float:
    return material.get_shader_parameter("intensity")
```

### FOV Push on Acceleration (3D)

```gdscript
# camera_fov_controller.gd — attach to Camera3D
extends Camera3D

@export var default_fov: float = 75.0
@export var max_extra_fov: float = 20.0   # added fov at max speed
@export var fov_lerp_speed: float = 4.0
@export var max_speed: float = 50.0        # player max speed

var _target_fov: float

func _ready() -> void:
    _target_fov = default_fov
    fov = default_fov

func set_speed_ratio(current_speed: float) -> void:
    var ratio = clamp(current_speed / max_speed, 0.0, 1.0)
    _target_fov = default_fov + (max_extra_fov * ratio)

func _process(delta: float) -> void:
    fov = lerp(fov, _target_fov, fov_lerp_speed * delta)

# In player _physics_process:
# $Camera3D.set_speed_ratio(velocity.length())
```

---

## 35. Shader Basics for GDScript

Shaders are small programs that run on the GPU. GDScript controls them through **shader parameters**. You write shaders in `.gdshader` files and attach them to a `ShaderMaterial`.

### Creating a basic shader

**Step 1:** Create a `ColorRect` (for fullscreen effects) or any `MeshInstance2D` / `Sprite2D`.
**Step 2:** In the Inspector → Material → New ShaderMaterial → New Shader.
**Step 3:** Write your `.gdshader` file. GDScript then sets parameters on it.

### Shader structure (for 2D canvas items)

```glsl
/* my_effect.gdshader */
shader_type canvas_item;

// These are the parameters GDScript can set from code
uniform float strength : hint_range(0.0, 1.0) = 0.0;
uniform vec4 tint_color : source_color = vec4(1.0, 1.0, 1.0, 1.0);
uniform sampler2D screen_texture : hint_screen_texture, filter_linear_mipmap;

void fragment() {
    // FRAGCOORD = pixel position on screen
    // UV = 0.0 to 1.0 across the surface
    // COLOR = the node's original color / texture sample
    
    vec4 original = texture(TEXTURE, UV);
    COLOR = original * tint_color;
}
```

### Chromatic Aberration shader

```glsl
/* chromatic_aberration.gdshader */
shader_type canvas_item;

uniform float strength : hint_range(0.0, 0.05) = 0.003;
uniform sampler2D screen_texture : hint_screen_texture, filter_linear_mipmap;

void fragment() {
    vec2 uv = SCREEN_UV;
    
    // Offset each color channel in opposite directions
    float r = texture(screen_texture, uv + vec2(strength, 0.0)).r;
    float g = texture(screen_texture, uv).g;
    float b = texture(screen_texture, uv - vec2(strength, 0.0)).b;
    float a = texture(screen_texture, uv).a;
    
    COLOR = vec4(r, g, b, a);
}
```

### Vignette shader

```glsl
/* vignette.gdshader */
shader_type canvas_item;

uniform float intensity : hint_range(0.0, 1.0) = 0.4;
uniform float smoothness : hint_range(0.0, 1.0) = 0.5;

void fragment() {
    vec2 uv = UV - 0.5;          // center origin
    float dist = length(uv);     // distance from center
    float vignette = smoothstep(0.5, 0.5 - smoothness, dist * intensity);
    COLOR = vec4(0.0, 0.0, 0.0, 1.0 - vignette);
}
```

### Speed lines shader (2D)

```glsl
/* speed_lines.gdshader */
shader_type canvas_item;

uniform float speed : hint_range(0.0, 5.0) = 1.0;
uniform float density : hint_range(0.0, 100.0) = 40.0;
uniform float intensity : hint_range(0.0, 1.0) = 0.5;
uniform vec4 line_color : source_color = vec4(1.0, 1.0, 1.0, 1.0);

void fragment() {
    vec2 uv = UV - 0.5;
    float angle = atan(uv.y, uv.x);
    float dist = length(uv);
    
    float lines = abs(sin(angle * density + TIME * speed));
    lines = step(1.0 - intensity, lines);
    
    float fade = smoothstep(0.0, 0.4, dist) * smoothstep(0.7, 0.4, dist);
    COLOR = line_color * vec4(lines * fade);
}
```

### Setting shader parameters from GDScript

```gdscript
# Get and set any shader parameter from GDScript
@onready var effect_rect: ColorRect = $EffectRect

func _ready() -> void:
    # Create a ShaderMaterial and assign the shader
    var mat = ShaderMaterial.new()
    mat.shader = preload("res://shaders/chromatic_aberration.gdshader")
    effect_rect.material = mat

func set_ca_strength(value: float) -> void:
    effect_rect.material.set_shader_parameter("strength", value)

func get_ca_strength() -> float:
    return effect_rect.material.get_shader_parameter("strength")

# Animate a shader parameter with Tween
func pulse_effect() -> void:
    var tween = create_tween()
    tween.tween_method(set_ca_strength, 0.0, 0.015, 0.1)
    tween.tween_method(set_ca_strength, 0.015, 0.0, 0.3)
```

### Making a sprite flash (outline / color shift)

```glsl
/* sprite_flash.gdshader */
shader_type canvas_item;

uniform vec4 flash_color : source_color = vec4(1.0, 1.0, 1.0, 1.0);
uniform float flash_amount : hint_range(0.0, 1.0) = 0.0;

void fragment() {
    vec4 original = texture(TEXTURE, UV);
    if (original.a > 0.0) {
        COLOR = mix(original, flash_color, flash_amount);
        COLOR.a = original.a;
    } else {
        COLOR = original;
    }
}
```

```gdscript
# player.gd — flash white on hit
func flash_white() -> void:
    var mat = $Sprite2D.material as ShaderMaterial
    var tween = create_tween()
    tween.tween_method(func(v): mat.set_shader_parameter("flash_amount", v), 0.0, 1.0, 0.05)
    tween.tween_method(func(v): mat.set_shader_parameter("flash_amount", v), 1.0, 0.0, 0.15)
```

---

## 36. Particles via Code

Godot's `GPUParticles2D` is GPU-powered and extremely fast. You can spawn and control particles entirely from GDScript.

### One-shot burst (explosion, hit effect)

```gdscript
# particle_burst.gd — preload this scene and instantiate when needed
extends GPUParticles2D

func _ready() -> void:
    one_shot = true
    emitting = false

func burst(pos: Vector2, color: Color = Color.WHITE) -> void:
    global_position = pos
    
    # Tint the particles
    var mat = process_material as ParticleProcessMaterial
    if mat:
        mat.color = color
    
    emitting = true
    
    # Auto-destroy after particles finish
    await get_tree().create_timer(lifetime * 2.0).timeout
    queue_free()
```

**Using it:**
```gdscript
const HIT_PARTICLES: PackedScene = preload("res://effects/hit_particles.tscn")

func on_enemy_hit(hit_position: Vector2) -> void:
    var burst = HIT_PARTICLES.instantiate()
    get_tree().current_scene.add_child(burst)
    burst.burst(hit_position, Color.RED)
```

### Controlling particles in code

```gdscript
extends GPUParticles2D

@onready var mat: ParticleProcessMaterial = process_material as ParticleProcessMaterial

func set_gravity(grav: Vector3) -> void:
    mat.gravity = grav

func set_speed(min_speed: float, max_speed: float) -> void:
    mat.initial_velocity_min = min_speed
    mat.initial_velocity_max = max_speed

func set_spread(degrees: float) -> void:
    mat.spread = degrees

func set_particle_color(color: Color) -> void:
    mat.color = color

func set_emission_count(count: int) -> void:
    amount = count

# Trail effect — on high speed
func enable_trail(length: int = 8) -> void:
    trail_enabled = true
    trail_length_secs = length / float(amount)

# Stop emitting but let existing particles finish
func stop_emitting() -> void:
    emitting = false
```

### Footstep / Impact dust particles

```gdscript
# dust_spawner.gd — attach to player
extends Node2D

const DUST_SCENE: PackedScene = preload("res://effects/dust.tscn")

var _was_on_floor: bool = false

func _physics_process(_delta: float) -> void:
    var parent = get_parent() as CharacterBody2D
    if not parent:
        return
    
    # Spawn dust on landing
    if parent.is_on_floor() and not _was_on_floor:
        _spawn_dust(parent.global_position)
    
    _was_on_floor = parent.is_on_floor()

func _spawn_dust(pos: Vector2) -> void:
    var dust = DUST_SCENE.instantiate()
    get_tree().current_scene.add_child(dust)
    dust.global_position = pos
    dust.emitting = true
```

---

## 37. Best Practices & Common Mistakes

### ✅ Good habits

```gdscript
# 1. Always use static typing
var speed: float = 200.0

# 2. Use @onready instead of getting nodes in _ready()
@onready var sprite: Sprite2D = $Sprite2D

# 3. Always multiply movement by delta
position.x += speed * delta

# 4. Use queue_free(), never free() for nodes
queue_free()

# 5. Use signals to communicate between nodes
health_changed.emit(new_health)   # loose coupling

# 6. Preload what you know you'll always need
var bullet_scene: PackedScene = preload("res://bullet.tscn")

# 7. Use const for magic numbers
const JUMP_FORCE: float = 400.0

# 8. Use %UniqueNode for critical references
@onready var health_bar: ProgressBar = %HealthBar

# 9. Early return to avoid deep nesting
func take_damage(amount: int) -> void:
    if is_invincible:
        return
    if amount <= 0:
        return
    health -= amount

# 10. is_instance_valid() before accessing freed nodes
if is_instance_valid(enemy):
    enemy.take_damage(10)
```

### ❌ Common mistakes

```gdscript
# 1. Modifying a node before it's in the tree
func _init() -> void:
    $Sprite2D.modulate = Color.RED   # CRASH — use _ready() instead

# 2. Not multiplying by delta
func _process(delta: float) -> void:
    position.x += 5        # WRONG — framerate-dependent
    position.x += 5 * delta # CORRECT

# 3. free() instead of queue_free()
free()       # DANGEROUS
queue_free() # SAFE

# 4. Assignment vs comparison
if health = 0:    # WRONG — assignment
if health == 0:   # CORRECT

# 5. Integer division surprise
var half = 5 / 2        # 2, NOT 2.5
var half2 = 5.0 / 2.0   # 2.5

# 6. While loop inside _process (freezes game)
func _process(delta: float) -> void:
    while some_condition:    # NEVER do this
        do_something()

# 7. Creating nodes every frame
func _process(delta: float) -> void:
    var bullet = bullet_scene.instantiate()  # BAD — use object pools

# 8. Connecting signals in _process (connects EVERY frame)
func _process(delta: float) -> void:
    button.pressed.connect(my_func)  # HORRIBLE — connect once in _ready()
```

---

## 38. Quick Reference Cheat Sheet

### Core Types

| Type | Example | Notes |
|------|---------|-------|
| `int` | `var x: int = 42` | 64-bit integer |
| `float` | `var f: float = 3.14` | 64-bit (like C++ double) |
| `bool` | `var b: bool = true` | `true` / `false` |
| `String` | `var s: String = "hi"` | UTF-32 text |
| `Vector2` | `Vector2(x, y)` | 2D coordinates / direction |
| `Vector3` | `Vector3(x, y, z)` | 3D coordinates / direction |
| `Color` | `Color(r, g, b, a)` | 0.0–1.0 each channel |
| `Array[T]` | `Array[int] = [1,2,3]` | Typed list |
| `Dictionary` | `{"key": value}` | Key-value map |

### Node Lifecycle Order

```
_init() → _enter_tree() → _ready() → _process()/_physics_process() → _exit_tree()
```

### Signal cheatsheet

```gdscript
signal my_signal                    # declare (no args)
signal damage_taken(amount: int)    # declare (with args)

my_signal.emit()                    # emit
damage_taken.emit(25)               # emit with value

my_signal.connect(my_func)          # connect
my_signal.disconnect(my_func)       # disconnect
my_signal.is_connected(my_func)     # check
```

### Camera effects quick reference

| Effect | Method | Key parameter |
|--------|--------|---------------|
| Screen shake | `camera.shake(strength, duration)` | strength = pixels of offset |
| Smooth follow | `lerp(position, target, speed * delta)` | speed = 1–10 |
| Zoom | `camera.zoom = Vector2(value, value)` | lerp to target |
| Pan | `tween_property(camera, "global_position", target, time)` | TRANS_CUBIC |
| Impulse | `tween offset → 0 with TRANS_SPRING` | offset = direction * strength |
| Tilt | `camera.rotation = lerp(rotation, target_rad, speed * delta)` | max ~5 degrees |
| Letterbox | `tween bar height 0 → 60px` | ColorRect top and bottom |

### Shader parameters quick reference

| Effect | Shader uniform | GDScript control |
|--------|---------------|-----------------|
| Chromatic aberration | `strength: float` | 0.0 – 0.015 |
| Vignette | `intensity: float` | 0.0 – 1.0 |
| Sprite flash | `flash_amount: float` | 0.0 – 1.0 |
| Speed lines | `intensity: float` | 0.0 – 1.0 |
| Bloom | `env.glow_intensity` | 0.5 – 3.0 |
| Color grade | `env.adjustment_saturation` | 0.0 – 2.0 |

### Useful built-in functions

```gdscript
# Math
abs(x)              # absolute value
sign(x)             # -1, 0, or 1
clamp(x, min, max)  # keep x in range
lerp(a, b, t)       # linear interpolation
smoothstep(a, b, t) # smooth lerp
sqrt(x)             # square root
pow(x, y)           # x to the power y
floor(x) / ceil(x) / round(x)
randi() / randf()
randf_range(a, b) / randi_range(a, b)

# Strings
str(x)              # anything → String
int("42") / float("3.14")

# Nodes
is_instance_valid(x) # is node still alive?
queue_free()         # safe delete
get_tree().quit()    # quit game

# Scene
get_tree().change_scene_to_file("res://scene.tscn")
get_tree().reload_current_scene()
get_tree().create_timer(1.5).timeout  # for await

# Groups
add_to_group("enemies")
get_tree().call_group("enemies", "take_damage", 10)
get_tree().get_nodes_in_group("enemies")
```

### Common Vector2 shortcuts

```gdscript
Vector2.ZERO / .ONE / .UP / .DOWN / .LEFT / .RIGHT

v.normalized()           # same direction, length = 1
v.length()               # distance from origin
v.distance_to(other)     # distance between two points
v.dot(other)             # dot product
v.lerp(other, t)         # interpolate
v.move_toward(target, d) # move by d units toward target
```

### Input system quick reference

```gdscript
Input.is_action_pressed("action")       # held down
Input.is_action_just_pressed("action")  # first frame only
Input.is_action_just_released("action") # release frame only
Input.get_axis("left", "right")         # -1.0 to 1.0
Input.get_vector("l","r","u","d")       # Vector2 from -1,-1 to 1,1
get_global_mouse_position()             # mouse in world coords
```

### Annotation quick reference

| Annotation | Purpose |
|-----------|---------|
| `@export` | Show variable in Inspector |
| `@export_range(min, max)` | Inspector slider |
| `@onready` | Initialize after _ready() |
| `@tool` | Run script in editor |
| `@static_unload` | Free static vars when unused |
| `@warning_ignore("...")` | Suppress a specific warning |

---

*You made it. Now open Godot, break something, fix it, and ship a game. That's how you actually learn GDScript.*
