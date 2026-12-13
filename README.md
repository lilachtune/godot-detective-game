# 🕵️ Detective Game — Solve the Murder in Godot Engine

**Genre:** Point & Click / Detective Visual Novel  
**Engine:** Godot 4.2+  
**Resolution:** 1920 × 1080 (Full HD)  
**In-Game Language:** Russian  

---

## 📖 About the Game

You play as a **detective** investigating a mysterious murder inside a grand mansion. Your objectives:

1. **Explore 15 locations** — from the main foyer to the dark attic.
2. **Collect clues** — cigarette butts, business cards, lock scratches, dinner remains, and more.
3. **Interrogate 10 suspects** — each with their own motive, alibi, and secrets.
4. **Maintain your diary** — automatically logs all unlocked locations, collected evidence, and recorded dialogues.
5. **Pass the final deduction test** — answer three key questions: *Who is the killer? How did they do it? Why?*

The game **auto-saves** on every location transition and on exit.

---

## 🎮 How to Download & Run

### Option 1: Open in Godot Editor (for development & modding)

> ⚠️ Requires **Godot 4.2+** ([godotengine.org](https://godotengine.org/download/))

1. Clone or download the repository:

   ```bash
   git clone https://github.com/lilachtune/godot-detective-game.git
   ```

2. Open Godot → click **Import** → select the folder containing `project.godot`.

3. **Ready to run out of the box!** Preconfigured with:
   - ✅ 4 Autoload singletons (`GameManager`, `SaveManager`, `AudioManager`, `DiaryManager`)
   - ✅ Audio buses (`Master` → `Music` → `SFX`)
   - ✅ Main scene (`MainMenu.tscn`)
   - ✅ Custom UI theme

4. Press **F5** (or click Play ▶) to start the game.

### Option 2: Export a Standalone Build

1. In Godot: **Project → Export**.
2. Install export templates for your target platform.
3. Configure settings → **Export PCK/ZIP** or executable.

---

## 🏗️ Architecture Overview

The project uses **Autoload singletons** and scene inheritance so global game state is accessible everywhere while locations and characters stay modular.

```
autoload/           ← Global managers
├── GameManager     ← Game state: menu / playing / dialogue / pause / ending
├── SaveManager     ← Auto-save, load, and save deletion
├── AudioManager    ← Background music and sound effects
└── DiaryManager    ← Diary state: characters, clues, locations, dialogues

scripts/            ← Scene & UI logic
├── LocationBase    ← Base class for all 15 locations
├── CharacterBase   ← Base class for characters
├── DialogueBox     ← Typewriter dialogue box with character portraits
├── Diary           ← 3-tab investigation journal + detail views
├── Settings        ← Volume controls
├── PauseMenu       ← Pause overlay (Escape)
└── EndingTest      ← Final accusation test (killer, method, motive)

scenes/locations/   ← 15 .tscn location scenes
resources/          ← Helper resources (DialogueData builder)

assets/             ← Media assets
├── characters/     ← PNG character sprites and portraits
├── locations/      ← PNG location backgrounds
└── ui/             ← UI icons and graphics
```

### Location Transitions

Each location is a dedicated `.tscn` scene. When switching locations, the game:
1. Triggers auto-save.
2. Loads the target scene.
3. Marks the location as unlocked in the diary.
4. Updates background music if configured on the location.

### Dialogues & Diary

Dialogues are built via `DialogueData.make_dialogue(...)` and passed to `start_dialogue(...)`, displaying a portrait and typewriter text. Completed conversations are automatically saved under that suspect's profile in the diary.

The **Diary** features three tabs:

| Tab | Contents |
|-----|----------|
| 🗺️ Locations | Unlocked, locked, and current locations |
| 🕵️ Characters | Suspects spoken to, with portraits, bio, motive, alibi, and interrogation logs |
| 🔍 Clues | Collected evidence with detailed descriptions and context |

Once the story reaches its climax, the **"Тест" (Test)** button unlocks in the Characters tab.

### Final Deduction Test

After `GameManager.complete_story()` unlocks the test, the player selects from dropdowns:
- **Who committed the murder** (from discovered suspects)
- **Murder method**
- **Motive**

---

## 🎯 Controls

| Input | Action |
|-------|--------|
| **Left Click** | Interact: inspect, talk, move between locations, advance dialogue |
| **Escape** | Close diary / open pause menu |
| **Click on dialogue** | Reveal full line instantly / proceed to next line |

---

## 💾 Save File Location

Path: `user://savegame.save`

- **Windows:** `%APPDATA%\Godot\app_userdata\Detective Game\savegame.save`
- **Linux:** `~/.local/share/godot/app_userdata/Detective Game/savegame.save`
- **macOS:** `~/Library/Application Support/Godot/app_userdata/Detective Game/savegame.save`

The save file is stored as plain JSON.

---

## 🧩 Requirements

- **Godot Engine** 4.2.x – 4.6.x
- No external libraries, plugins, or addons required
- Cross-platform: Windows / Linux / macOS
