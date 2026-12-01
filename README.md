# 🟢 2D Platformer

A tiny 2D platformer made in **Godot 4.7** with GDScript. Run, jump, grab coins, and try not to get squished by the slimes or poked by the spikes!


its a very short game like 2 sec to beat it 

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


YOUR_LICENSE_HERE (for example, MIT). Note that any art you didn't make has its own license.

Made with 💚 by YOUR_NAME_HERE

