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

### 🔴 Advanced
19. [Static Typing & Performance](#19-static-typing--performance)
20. [Coroutines & await](#20-coroutines--await)
21. [Autoloads (Singletons)](#21-autoloads-singletons)
22. [Best Practices & Common Mistakes](#22-best-practices--common-mistakes)
23. [Quick Reference Cheat Sheet](#23-quick-reference-cheat-sheet)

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
    # Called when the object is first created
    # Don't reference other nodes here — tree isn't ready yet
    print("I was created!")

func _enter_tree() -> void:
    # Node entered the scene tree
    # Children might not be ready yet — be careful
    print("I joined the tree!")

func _ready() -> void:
    # All nodes in the scene are now ready
    # SAFE to reference $ChildNode and other nodes here
    print("Everything is ready! Game starts here.")

func _process(delta: float) -> void:
    # Called every RENDER frame
    # delta = time in seconds since last frame (e.g., 0.016 at 60fps)
    # Use for: animations, UI updates, non-physics movement
    position.x += 100.0 * delta   # moves 100 pixels per second, frame-rate independent

func _physics_process(delta: float) -> void:
    # Called every PHYSICS frame (fixed rate — default 60 per second)
    # delta is always the same value here: 1/physics_fps
    # Use for: CharacterBody2D movement, collision detection, rigidbody forces
    velocity.x = 200.0
    move_and_slide()   # CharacterBody2D's built-in movement

func _exit_tree() -> void:
    # Node is about to be removed
    # Disconnect signals, save state, clean up
    print("I am being removed!")
```

**delta — the most important parameter:**
```gdscript
# BAD: speed depends on framerate
func _process(delta: float) -> void:
    position.x += 5   # moves 5 pixels per FRAME — 300px/s at 60fps, 750px/s at 150fps!

# GOOD: speed is frame-rate independent
func _process(delta: float) -> void:
    position.x += 300.0 * delta  # always 300 pixels per SECOND, no matter the fps

# Think of delta as: "how many seconds passed since last frame"
# At 60fps:  delta ≈ 0.01667
# At 30fps:  delta ≈ 0.03333
# At 144fps: delta ≈ 0.00694
# Always multiply movement/speed by delta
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

**Why signals?** In C++, if `Player` wants to tell `UI` to update health, it would need a reference to UI and call `ui->update_health(hp)`. That creates tight dependencies. Signals decouple this: Player just shouts "my health changed!" and anyone listening can react.

```
Without signals:          With signals:
────────────────          ──────────────────────────
Player → needs to know    Player just emits
  about UI                  "health_changed"
Player → calls UI.update       ↓
  (tight coupling)        UI hears it → updates
                          SoundManager hears it → plays hurt sound
                          GameOver hears it → checks if 0
                          (loose coupling — Player knows nothing about them)
```

### Built-in Signals

Every Godot node has built-in signals you can connect to:

```gdscript
# Connect to a button's pressed signal
@onready var button: Button = $Button

func _ready() -> void:
    # Method 1: Connect in code
    button.pressed.connect(_on_button_pressed)
    
    # Method 2: Connect a lambda
    button.pressed.connect(func(): print("Button clicked!"))

func _on_button_pressed() -> void:
    print("Button was pressed!")
```

```gdscript
# Timer signal
@onready var timer: Timer = $Timer

func _ready() -> void:
    timer.timeout.connect(_on_timer_done)
    timer.start(3.0)   # starts a 3-second timer

func _on_timer_done() -> void:
    print("3 seconds have passed!")
```

### Defining Your Own Signals

```gdscript
extends CharacterBody2D

# Declare signals (at top of file)
signal health_changed(new_health: int)
signal died
signal collected_item(item_name: String, value: int)

var health: int = 100

func take_damage(amount: int) -> void:
    health -= amount
    health_changed.emit(health)   # emit with value
    
    if health <= 0:
        died.emit()               # emit with no args
        queue_free()

func collect(item_name: String, value: int) -> void:
    collected_item.emit(item_name, value)   # emit with multiple args
```

**Connecting to a custom signal in another node:**
```gdscript
extends Node

@onready var player: CharacterBody2D = $Player
@onready var health_bar: ProgressBar = $UI/HealthBar
@onready var score_label: Label = $UI/ScoreLabel

func _ready() -> void:
    # Connect player's signals to our functions
    player.health_changed.connect(_on_player_health_changed)
    player.died.connect(_on_player_died)
    player.collected_item.connect(_on_item_collected)

func _on_player_health_changed(new_health: int) -> void:
    health_bar.value = new_health

func _on_player_died() -> void:
    print("GAME OVER")
    get_tree().reload_current_scene()

func _on_item_collected(item_name: String, value: int) -> void:
    score_label.text = "Collected: " + item_name + " (" + str(value) + " pts)"
```

**Disconnect a signal (good practice when cleaning up):**
```gdscript
func _exit_tree() -> void:
    if player.health_changed.is_connected(_on_player_health_changed):
        player.health_changed.disconnect(_on_player_health_changed)
```

**One-shot connection (auto-disconnects after first emit):**
```gdscript
some_signal.connect(my_func, CONNECT_ONE_SHOT)
```

---

## 14. Classes & Inheritance

**Every `.gd` file is implicitly a class.** When you write `extends Node2D`, your file is a class that *inherits* all of Node2D's properties and methods.

### extends — Inheriting from engine nodes

```gdscript
extends CharacterBody2D   # Your script IS a CharacterBody2D now
# You get: velocity, move_and_slide(), collision detection — all for free

extends Sprite2D   # Your script IS a Sprite2D
# You get: texture, modulate, visible, flip_h — all for free

extends Node       # Base node — minimal, no transform
extends Node2D     # 2D node — has position, rotation, scale
extends Node3D     # 3D node — 3D transform
extends Control    # UI node — anchors, margins, size
extends Area2D     # Overlap detection node
extends RigidBody2D  # Physics-driven node
```

### class_name — Giving your class a name

```gdscript
# player.gd
class_name Player
extends CharacterBody2D

var health: int = 100
var speed: float = 200.0

func take_damage(amount: int) -> void:
    health -= amount
    if health <= 0:
        queue_free()
```

Now anywhere in your project you can write:
```gdscript
var p: Player = $Player   # type hint works!
p.take_damage(10)
print(p.health)
```

### Inner Classes

```gdscript
class_name Inventory
extends Resource

# A class inside another class
class Item:
    var name: String
    var value: int
    var quantity: int
    
    func _init(n: String, v: int, q: int = 1) -> void:
        name = n
        value = v
        quantity = q
    
    func get_total_value() -> int:
        return value * quantity

var items: Array[Item] = []

func add_item(name: String, value: int) -> void:
    items.append(Item.new(name, value))

func get_total_worth() -> int:
    var total := 0
    for item in items:
        total += item.get_total_value()
    return total
```

### Inheritance — extending your own classes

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

func _physics_process(delta: float) -> void:
    pass  # base enemy does nothing — subclasses override this
```

```gdscript
# goblin.gd
class_name Goblin
extends Enemy   # inherits from Enemy (which extends CharacterBody2D)

var attack_damage: int = 10

func _ready() -> void:
    health = 30    # goblins have less health
    speed = 150.0  # but move faster

func _physics_process(delta: float) -> void:
    # Goblin-specific movement AI
    move_toward_player(delta)

func move_toward_player(delta: float) -> void:
    pass  # implement actual AI logic
```

```gdscript
# boss.gd
class_name Boss
extends Enemy

func _ready() -> void:
    health = 500   # much more health
    speed = 50.0   # but slower

func take_damage(amount: int) -> void:
    super.take_damage(amount / 2)   # boss takes half damage
    # super.method() calls the parent class's version
```

### is — type checking

```gdscript
var node = $SomeNode

if node is Goblin:
    print("It's a goblin!")
    var goblin = node as Goblin   # cast to Goblin type
    goblin.attack_damage = 20

if node is Enemy:
    print("It's some kind of enemy")
    (node as Enemy).take_damage(10)
```

---

## 15. Annotations

Annotations start with `@` and modify the next declaration. These are how GDScript talks to the Godot editor.

### @export — expose variables to the Inspector

```gdscript
extends CharacterBody2D

@export var speed: float = 200.0         # shows up as "Speed" in Inspector
@export var health: int = 100            # editable in editor without code changes
@export var player_name: String = "Hero"
@export var jump_force: float = 400.0

# Export with range (adds a slider in the Inspector)
@export_range(0, 100) var volume: float = 75.0
@export_range(0, 500, 10) var damage: int = 50  # min, max, step

# Export a color picker
@export var tint: Color = Color.WHITE

# Export a node reference (drag-drop in Inspector)
@export var target_node: Node2D

# Export an array
@export var spawn_points: Array[Vector2] = []

# Export a resource
@export var weapon: Resource
```

### @onready — initialize after the scene tree is ready

```gdscript
extends Node2D

# These are evaluated AFTER _ready() fires — so $ChildNode is always valid
@onready var sprite: Sprite2D = $Sprite2D
@onready var anim_player: AnimationPlayer = $AnimationPlayer
@onready var hitbox: Area2D = $Hitbox
@onready var label: Label = $UI/Label

# NOTE: % instead of $ gets a node by its "Unique Name" (set in Scene panel)
@onready var health_bar: ProgressBar = %HealthBar
```

### @tool — run in the editor

```gdscript
@tool   # This script runs in the EDITOR, not just at game time
extends Node2D

@export var radius: float = 50.0:
    set(value):
        radius = value
        queue_redraw()   # refresh the editor view when you change this

func _draw() -> void:
    # This will now draw a circle in the 2D editor viewport
    draw_circle(Vector2.ZERO, radius, Color(0, 1, 0, 0.3))
```

### @static_unload

```gdscript
@static_unload   # release static variables from memory when no instances exist
class_name MyManager
extends Node

static var instance_count: int = 0
```

### @warning_ignore

```gdscript
@warning_ignore("return_value_discarded")
some_function_whose_return_you_dont_need()
```

---

## 16. Properties — Getters & Setters

**Properties** let you run code whenever a variable is read or written. Essential for keeping game state consistent.

### Inline getter and setter

```gdscript
extends Node

var _health: int = 100   # private backing variable (underscore = convention for private)

var health: int:
    get:
        return _health
    set(value):
        _health = clamp(value, 0, 100)   # never go below 0 or above 100
        health_changed.emit(_health)      # auto-emit signal on change

signal health_changed(new_health: int)
```

### Practical examples

```gdscript
extends CharacterBody2D

@export var max_speed: float = 300.0

# score — auto-update UI when it changes
var _score: int = 0
var score: int:
    get:
        return _score
    set(value):
        _score = max(0, value)   # score can't go negative
        $UI/ScoreLabel.text = "Score: " + str(_score)

# is_invincible — auto-start visual effect
var _invincible: bool = false
var is_invincible: bool:
    get:
        return _invincible
    set(value):
        _invincible = value
        if _invincible:
            $Sprite2D.modulate.a = 0.5   # make semi-transparent
        else:
            $Sprite2D.modulate.a = 1.0   # back to normal

# Read-only property (no setter)
var speed_as_text: String:
    get:
        return str(velocity.length()) + " px/s"
```

---

## 17. Input Handling

### Polling input every frame (in _process)

```gdscript
extends CharacterBody2D

@export var speed: float = 200.0
@export var jump_force: float = 400.0

const GRAVITY: float = 980.0

func _physics_process(delta: float) -> void:
    # Apply gravity
    if not is_on_floor():
        velocity.y += GRAVITY * delta
    
    # Horizontal movement
    var direction: float = 0.0
    if Input.is_action_pressed("ui_left"):   # ← arrow key or A
        direction = -1.0
    if Input.is_action_pressed("ui_right"):  # → arrow key or D
        direction = 1.0
    velocity.x = direction * speed
    
    # Jump
    if Input.is_action_just_pressed("ui_accept") and is_on_floor():
        velocity.y = -jump_force    # negative y = up
    
    move_and_slide()
```

**Input types:**

| Method | When it fires | Use for |
|--------|--------------|---------|
| `Input.is_action_pressed("x")` | Every frame while held | Movement, holding a button |
| `Input.is_action_just_pressed("x")` | Only the frame you press | Jump, shoot, open menu |
| `Input.is_action_just_released("x")` | Only the frame you release | Charge attacks, hold-to-aim |

### Event-based input (in _input or _unhandled_input)

```gdscript
func _unhandled_input(event: InputEvent) -> void:
    # Fires once when an event happens (not every frame)
    
    if event is InputEventKey:
        if event.pressed and event.keycode == KEY_ESCAPE:
            get_tree().quit()
    
    if event is InputEventMouseButton:
        if event.pressed and event.button_index == MOUSE_BUTTON_LEFT:
            shoot_at(get_global_mouse_position())
    
    if event is InputEventMouseMotion:
        # Mouse moved
        var mouse_delta: Vector2 = event.relative
```

### Setting up Input Actions in Godot

```
Project > Project Settings > Input Map
→ Add a new action (e.g., "jump")
→ Assign a key/button to it (e.g., Space)
→ Now use Input.is_action_just_pressed("jump") in code
```

```gdscript
# After setting up Input Map actions:
func _physics_process(delta: float) -> void:
    var dir := Input.get_vector("move_left", "move_right", "move_up", "move_down")
    # Returns a Vector2 from -1,-1 to 1,1 — great for 8-directional movement!
    velocity = dir * speed
    move_and_slide()
```

### Mouse position

```gdscript
func _process(delta: float) -> void:
    var mouse_pos: Vector2 = get_global_mouse_position()
    
    # Rotate player to face the mouse
    look_at(mouse_pos)
    
    # Or get mouse position relative to this node
    var local_mouse: Vector2 = get_local_mouse_position()
```

---

## 18. Resources & Scenes

### What is a Resource?

A **Resource** is data that can be saved to disk and loaded. Think of it as a shareable data object — like a weapon's stats, a character's config, or a tileset.

```gdscript
# weapon_data.gd
class_name WeaponData
extends Resource

@export var weapon_name: String = "Sword"
@export var damage: int = 25
@export var attack_speed: float = 1.5
@export var is_ranged: bool = false
@export var icon: Texture2D
```

Now in the Godot editor you can create a `WeaponData` resource file (`.tres`) and fill in the values. Then:

```gdscript
# player.gd
@export var equipped_weapon: WeaponData

func attack() -> void:
    if equipped_weapon:
        deal_damage(equipped_weapon.damage)
```

### Loading & Instancing Scenes

```gdscript
# preload — loads at compile time (use for things you know you'll always need)
var bullet_scene: PackedScene = preload("res://scenes/bullet.tscn")
var enemy_scene: PackedScene = preload("res://scenes/goblin.tscn")

# load — loads at runtime (use for optional or large assets)
func load_level(level_num: int) -> void:
    var path = "res://levels/level_%d.tscn" % level_num
    var level_scene: PackedScene = load(path)
    var level = level_scene.instantiate()
    add_child(level)

# Instance a preloaded scene and add it
func spawn_bullet(spawn_pos: Vector2, direction: Vector2) -> void:
    var bullet = bullet_scene.instantiate()
    bullet.position = spawn_pos
    bullet.velocity = direction * 500.0
    get_parent().add_child(bullet)
```

### Changing scenes

```gdscript
# Change to a completely new scene
get_tree().change_scene_to_file("res://scenes/main_menu.tscn")

# Or with a PackedScene reference
var menu_scene: PackedScene = preload("res://scenes/main_menu.tscn")
get_tree().change_scene_to_packed(menu_scene)

# Reload the current scene (like restarting a level)
get_tree().reload_current_scene()

# Quit the game
get_tree().quit()
```

---

# 🔴 ADVANCED

---

## 19. Static Typing & Performance

GDScript is "gradually typed" — you can mix typed and untyped code. But **typed code is faster and safer.**

```gdscript
# UNTYPED — flexible, but slower and no autocomplete
var speed = 200
var name = "Alice"
func move(delta):
    position.x += speed * delta

# TYPED — better performance, full autocomplete, compile-time errors
var speed: float = 200.0
var name: String = "Alice"
func move(delta: float) -> void:
    position.x += speed * delta
```

**Why typed code is faster:**
- The engine can use optimized bytecode for known types
- GDScript 2.0 (Godot 4) runs 2–3x faster than Godot 3's GDScript
- Typed arrays are significantly faster to iterate than untyped ones

**Typed vs untyped arrays:**
```gdscript
# Slower — any type can go in
var untyped_array: Array = [1, 2, 3, 4, 5]

# Faster — engine knows all elements are ints
var typed_array: Array[int] = [1, 2, 3, 4, 5]

# Much faster when iterating:
for n in typed_array:
    # n is known to be int — no type check needed at runtime
    pass
```

**Type casting:**
```gdscript
var node: Node = $SomeNode

# Safe cast — returns null if wrong type
var enemy: Enemy = node as Enemy
if enemy:
    enemy.take_damage(10)

# Unsafe cast — crashes if wrong type (use only when 100% sure)
var enemy2: Enemy = node as Enemy  # null-check yourself
```

**int vs float — avoid accidental integer division:**
```gdscript
var a: int = 7
var b: int = 2

print(a / b)               # 3  — integer division, like C++!
print(float(a) / float(b)) # 3.5 — correct decimal result
print(a / 2.0)             # 3.5 — mixing int and float gives float
```

---

## 20. Coroutines & await

**In game development, you often need to "pause" a function and wait for something** — an animation to finish, a timer to expire, a signal to fire. In GDScript 4, this is done with `await`.

### Waiting for a timer

```gdscript
func _ready() -> void:
    print("Game starting in 3...")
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
    # Play attack animation
    $AnimationPlayer.play("attack")
    
    # Wait until the animation finishes
    await $AnimationPlayer.animation_finished
    
    # Now play the recovery animation
    $AnimationPlayer.play("idle")
    print("Attack sequence complete")
```

### Waiting for the next frame

```gdscript
func spawn_and_setup() -> void:
    var node = enemy_scene.instantiate()
    add_child(node)
    
    # Wait one frame so the node is fully initialized
    await get_tree().process_frame
    
    # Now safe to access node's children etc.
    node.setup_ai()
```

### Cutscene / dialog sequence example

```gdscript
func play_intro_cutscene() -> void:
    # Show black screen
    $FadePanel.visible = true
    
    # Wait 1 second
    await get_tree().create_timer(1.0).timeout
    
    # Fade in
    var tween = create_tween()
    tween.tween_property($FadePanel, "modulate:a", 0.0, 1.5)
    await tween.finished
    
    # Show dialog
    $DialogBox.show_text("Welcome, brave hero...")
    await $DialogBox.dialog_finished
    
    # Start gameplay
    $Player.can_move = true
```

**Important: await turns a function into a coroutine.** If you `await` inside a function, that function becomes async — callers need to `await` it too if they want to wait for it to finish.

```gdscript
func long_task() -> void:
    await get_tree().create_timer(3.0).timeout
    print("Done!")

func _ready() -> void:
    await long_task()     # waits for long_task to finish
    print("After task")   # this prints 3 seconds later
    
    long_task()           # doesn't wait — fires and forgets
    print("Immediately")  # this prints right away
```

### Using Tween for animations in code

```gdscript
func bounce_object() -> void:
    var tween = create_tween()
    tween.set_ease(Tween.EASE_OUT)
    tween.set_trans(Tween.TRANS_BOUNCE)
    
    # Move up
    tween.tween_property(self, "position:y", position.y - 100.0, 0.5)
    # Move back down
    tween.tween_property(self, "position:y", position.y, 0.5)
    
    await tween.finished
    print("Bounce done!")
```

---

## 21. Autoloads (Singletons)

**An Autoload** is a script that's loaded once and accessible from **anywhere** in your project. Perfect for: game state, score, settings, audio manager, save system.

**Setting up an Autoload:**
```
Project > Project Settings > Autoload
→ Add a .gd file (e.g., game_manager.gd)
→ Give it a name (e.g., "GameManager")
→ Now accessible as GameManager from any script
```

```gdscript
# game_manager.gd — this becomes the "GameManager" autoload
extends Node

var score: int = 0
var lives: int = 3
var high_score: int = 0
var current_level: int = 1

signal score_changed(new_score: int)
signal life_lost

func add_score(points: int) -> void:
    score += points
    if score > high_score:
        high_score = score
    score_changed.emit(score)

func lose_life() -> void:
    lives -= 1
    life_lost.emit()
    if lives <= 0:
        game_over()

func game_over() -> void:
    get_tree().change_scene_to_file("res://scenes/game_over.tscn")

func next_level() -> void:
    current_level += 1
    get_tree().change_scene_to_file(
        "res://scenes/level_%d.tscn" % current_level
    )

func save_game() -> void:
    var save_data = {
        "score": score,
        "lives": lives,
        "high_score": high_score,
        "level": current_level
    }
    var file = FileAccess.open("user://save.json", FileAccess.WRITE)
    file.store_string(JSON.stringify(save_data))

func load_game() -> void:
    if not FileAccess.file_exists("user://save.json"):
        return
    var file = FileAccess.open("user://save.json", FileAccess.READ)
    var data: Dictionary = JSON.parse_string(file.get_as_text())
    score = data.get("score", 0)
    lives = data.get("lives", 3)
    high_score = data.get("high_score", 0)
    current_level = data.get("level", 1)
```

**Using the Autoload from anywhere:**
```gdscript
# In any script, anywhere in your project:
func collect_coin() -> void:
    GameManager.add_score(10)   # just use the name directly

func _ready() -> void:
    GameManager.score_changed.connect(_on_score_changed)

func _on_score_changed(new_score: int) -> void:
    $ScoreLabel.text = str(new_score)
```

---

## 22. Best Practices & Common Mistakes

### ✅ Good habits

```gdscript
# 1. Always use static typing
var speed: float = 200.0        # not: var speed = 200.0

# 2. Use @onready instead of getting nodes in _ready()
@onready var sprite: Sprite2D = $Sprite2D   # not: var sprite; func _ready(): sprite = $Sprite2D

# 3. Always multiply movement by delta for frame-rate independence
position.x += speed * delta     # not: position.x += speed

# 4. Use queue_free(), never free() for nodes
queue_free()   # safe — happens at end of frame
# NOT: free() — can crash if something still references the node

# 5. Use signals to communicate between nodes instead of direct references
# Emitter doesn't need to know who listens
health_changed.emit(new_health)   # good
$UI.update_health(new_health)     # creates tight coupling — avoid if possible

# 6. Preload what you know you'll need, load() for optional assets
var bullet_scene: PackedScene = preload("res://bullet.tscn")   # at top of file

# 7. Use const for magic numbers
const JUMP_FORCE: float = 400.0
const MAX_HEALTH: int = 100
# NOT: velocity.y = -400.0   (what is 400? unclear)

# 8. Name your Input Actions clearly
Input.is_action_just_pressed("player_jump")   # clear
Input.is_action_just_pressed("ui_accept")     # ambiguous in gameplay context

# 9. Use %UniqueNode notation for critical nodes
@onready var health_bar: ProgressBar = %HealthBar  # won't break if you restructure scene

# 10. Early return to avoid deep nesting
func take_damage(amount: int) -> void:
    if is_invincible:
        return    # early return — clean!
    if amount <= 0:
        return
    health -= amount
    # ... (not nested inside multiple ifs)
```

### ❌ Common mistakes

```gdscript
# 1. Modifying a node before it's in the tree
func _init() -> void:
    $Sprite2D.modulate = Color.RED   # CRASH — node doesn't exist yet in _init()
    # FIX: do this in _ready() instead

# 2. Not multiplying by delta
func _process(delta: float) -> void:
    position.x += 5     # WRONG — depends on framerate
    position.x += 5 * delta   # CORRECT — framerate independent

# 3. Using free() instead of queue_free()
func die() -> void:
    free()          # DANGEROUS — immediate free, may crash if something holds a ref
    queue_free()    # SAFE — deferred to end of frame

# 4. Forgetting that = is assignment, == is comparison
if health = 0:    # WRONG — this tries to assign, causes error
if health == 0:   # CORRECT

# 5. Integer division surprise
var half = 5 / 2        # 2, NOT 2.5 — integer division!
var half2 = 5.0 / 2.0   # 2.5 — correct

# 6. Direct child access failing when tree structure changes
var label = $UI/HUD/InfoPanel/ScoreLabel  # breaks if you restructure the scene
# FIX: use %UniqueNodeName or store in @onready

# 7. Infinite loop in _process
func _process(delta: float) -> void:
    while some_condition:   # FREEZES the game — never use while in _process!
        do_something()
    # FIX: use state machines, timers, or signals instead

# 8. Creating nodes every frame
func _process(delta: float) -> void:
    var bullet = bullet_scene.instantiate()   # BAD — creates garbage every frame!
    # FIX: use object pooling or only instantiate on action press

# 9. Not checking null before accessing
func _process(delta: float) -> void:
    target.position   # CRASH if target was queue_free()'d!
    if is_instance_valid(target):   # CORRECT — checks if it's still alive
        move_toward(target.position)

# 10. Connecting signals in _process
func _process(delta: float) -> void:
    button.pressed.connect(my_func)   # connects NEW listener EVERY frame — horrible!
    # FIX: connect once in _ready()
```

### Performance tips

```gdscript
# Cache node references (don't call get_node() every frame)
@onready var sprite := $Sprite2D   # cached once
func _process(delta: float) -> void:
    sprite.visible = ...    # fast — uses cached reference
    # NOT: $Sprite2D.visible = ...  (scans tree every frame)

# Use is_instance_valid() instead of null check for freed nodes
if is_instance_valid(enemy):   # also checks for queue_freed nodes
    enemy.take_damage(10)

# Disable processing when not needed
func pause_enemy() -> void:
    set_process(false)
    set_physics_process(false)

# Use object pools for bullets, particles, enemies
# (avoid instantiate/queue_free every frame)
```

---

## 23. Quick Reference Cheat Sheet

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

### Useful built-in functions

```gdscript
# Math
abs(x)              # absolute value
sign(x)             # -1, 0, or 1
clamp(x, min, max)  # keep x in range
lerp(a, b, t)       # linear interpolation (t from 0.0 to 1.0)
smoothstep(a, b, t) # smooth lerp
sqrt(x)             # square root
pow(x, y)           # x to the power y
floor(x)            # round down
ceil(x)             # round up
round(x)            # round to nearest
randi()             # random int
randf()             # random float 0.0–1.0
randf_range(a, b)   # random float in range
randi_range(a, b)   # random int in range

# Strings
str(x)              # convert anything to String
int("42")           # String to int
float("3.14")       # String to float

# Nodes
get_node("Path")    # same as $Path
is_instance_valid(x) # is node still alive?
queue_free()        # safe delete self
get_tree().quit()   # quit game

# Scene
get_tree().change_scene_to_file("res://scene.tscn")
get_tree().reload_current_scene()
get_tree().create_timer(1.5).timeout  # for await
```

### Common Vector2 shortcuts

```gdscript
Vector2.ZERO    # (0, 0)
Vector2.ONE     # (1, 1)
Vector2.UP      # (0, -1)
Vector2.DOWN    # (0, 1)
Vector2.LEFT    # (-1, 0)
Vector2.RIGHT   # (1, 0)

v.normalized()       # same direction, length = 1
v.length()           # distance from origin
v.distance_to(other) # distance between two points
v.dot(other)         # dot product
v.lerp(other, t)     # interpolate between two vectors
v.move_toward(target, delta)  # move v toward target by delta amount
```

### Input system quick reference

```gdscript
Input.is_action_pressed("action")       # held down
Input.is_action_just_pressed("action")  # first frame only
Input.is_action_just_released("action") # release frame only
Input.get_axis("left", "right")         # -1.0 to 1.0
Input.get_vector("l","r","u","d")       # Vector2 from -1,-1 to 1,1
get_global_mouse_position()             # mouse in world coords
get_local_mouse_position()              # mouse relative to this node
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

### String formatting

```gdscript
"Hello %s, you have %d HP" % [name, health]   # % format
"res://levels/level_%d.tscn" % level_num       # path format
template.format({"key": value})                # named format
```

---

*You made it. Now open Godot, break something, fix it, and ship a game. That's how you actually learn GDScript.*
