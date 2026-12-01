# 🟢 2D Platformer

A tiny 2D platformer made in **Godot 4.7** with GDScript. Run, jump, grab coins, and try not to get squished by the slimes or poked by the spikes!

### 🎮 [Play it in your browser here!](YOUR_ITCH_IO_LINK_HERE)

No download needed. It runs right in the browser. Click the game once so it can see your keyboard, then you're 

---

## ✨ What is it?

This is a small side-scrolling platformer built to learn how Godot works: scenes, physics, collisions and exporting a game to the web.

**What's in the game right now:**

- A main menu with **Start** and **Quit** buttons
- A playable level (`level_1`) built with a tileset
- A player character with gravity, running and jumping
- 🪙 **Coins** you can collect, with a live **Coins: X** counter on screen
- 🟩 **Slimes** that patrol back and forth, and hurt you if you touch them
- ⚠️ **Spikes** that hurt you if you touch them
- 💀 **Dying** (touching a hazard or falling off the map) instantly restarts the level

---

## 🕹️ Controls

| Action | Key |
|--------|-----|
| Move left / right | ← / → arrow keys |
| Jump | Space or Enter |

> Heads up: on the web version, **click inside the game window first**. Browsers only send keyboard input to the game after you click it.

---

## 🛠️ Tech stack

| Thing | What I used |
|-------|-------------|
| Engine | [Godot 4.7](https://godotengine.org/) |
| Language | GDScript |
| Renderer | Compatibility (OpenGL / WebGL 2), required for web exports |
| Physics | Godot 2D physics (`CharacterBody2D` for the player, `Area2D` for coins, slimes and spikes) |
| Export target | Web (HTML5 + WebAssembly), single-threaded |
| Hosting | [itch.io](https://itch.io/) |
| Time tracking | WakaTime plugin for Godot (`godot_super-wakatime`) |

---

## 🧠 How it was made (and the problems I ran into)

**Player movement.** The player is a `CharacterBody2D`. Gravity is applied every physics frame, and jumping only works when `is_on_floor()` is true, so you can't double-jump in mid-air. If you fall below the map, the level reloads.

**Coins, slimes and spikes.** All three are `Area2D` nodes that listen for `body_entered`. Instead of hard-coding "if this is the player", they check whether the body has a `collect_coin()` or `die()` method. That means any future character can use them without changes.

**Patrolling slimes.** Each slime remembers its starting X position and walks left and right within an exported `patrol_distance` value. It flips its sprite when it turns around. Because the distance is exported, I can tweak it per slime in the editor without touching code.

**Getting it onto the web.** This took the most figuring out:

- Godot 4 web exports only work with the **Compatibility** renderer, so the project uses `gl_compatibility`.
- I turned **Thread Support off**. Single-threaded exports work on itch.io without special server headers.
- The exported files must be named **`index.html`** (plus matching `.js`, `.wasm`, `.pck`), and the zip needs `index.html` at the **root**, not inside a folder. Zipping the folder instead of its contents is a very easy mistake.
- Browsers block `file://` pages, so I test with Godot's built-in "run in browser" button.



---

## 📜 License

YOUR_LICENSE_HERE (for example, MIT). Note that any art you didn't make has its own license.

Made with 💚 by YOUR_NAME_HERE

