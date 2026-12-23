# Mastermind

*Digital version of Mastermind, built in C# with the "Aiv.Fast2D" library.*

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=c-sharp&logoColor=white)
![.NET Framework](https://img.shields.io/badge/.NET_Framework-4.8-512BD4?style=flat&logo=dotnet&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-via_Aiv.Fast2D-5586A4?style=flat&logo=opengl&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat)

![Gameplay screenshot](https://github.com/user-attachments/assets/e3525724-13c1-4923-b714-6b675bca65db)
![Gameplay screenshot — feedback pegs](https://github.com/user-attachments/assets/ec460ef9-0205-4cdf-8213-c02555586366)

**[Playable demo on itch.io](https://manu2402.itch.io/mastermind)**

## 🔎 overview/

Mastermind is a fully playable digital port of the classic code-breaking board game. The player has to guess a hidden 4-color sequence in up to 9 attempts, and after every guess the "coder" grades it with black and white peg feedback — exact matches and right-color-wrong-position matches.

- **Why:** This was a post first-year solo project at AIV (Accademia Italiana Videogiochi), built to put freshly-learned C# and OpenGL fundamentals into a real, shippable game rather than isolated exercises.
- **My role:** Everything — game logic, a small custom rendering/input engine, and every piece of art — was done solo, with no external framework beyond the low-level Aiv.Fast2D wrapper provided by the course.
- **What I learned:**
  - Real practice designing a scoring algorithm that has to handle duplicate colors correctly — the "count colors, don't just compare index by index" lesson that trips up most first attempts at Mastermind.
  - What it takes to ship a complete, self-contained game (art included) with zero creative constraints from a brief.
  - The value of a small reusable manager/interface layer (`IUpdatable`, `IDrawable`, `IInputable`, `IHoverable`) instead of hardcoding update/draw/input logic per object.
- **Status:** complete, playable, published on itch.io.

## 🕹️ functional/

### Quick start

**Requirements**

- Windows (targets `.NET Framework 4.8`)
- Visual Studio (or MSBuild) to restore NuGet packages (`Aiv.Fast2D`, `Aiv.Audio`, `NVorbis`, `OpenTK`, `System.ValueTuple`) and build

**Setup**

1. Clone the repo
2. Open `Mastermind/Mastermind_Game/Mastermind/Mastermind.csproj` in Visual Studio
3. Restore NuGet packages
4. Build and run

Alternatively, grab the prebuilt version from itch.io: **[manu2402.itch.io/mastermind](https://manu2402.itch.io/mastermind)**

### Usage

- Fixed 800×800 window, mouse-only input
- Click an empty slot in the active row to select it, then click one of the 6 color pins to fill it
- Fill all 4 slots in the row and press **Confirm** to lock in the guess
- The row is graded instantly: black pegs (right color, right spot) and white pegs (right color, wrong spot) appear next to it
- You get 9 rows to crack the code before the hidden colors are revealed
- A **Rules** button toggles an in-game controls/rules overlay at any time

### Configuration

Grid size (9 rows × 4 columns), color count (6 + empty), and window resolution are set as constants in `SlotMgr`, `PinMgr`, and `Game` — there's no in-game settings menu, so changing difficulty means editing those values and rebuilding.

### Tech stack

- **Language:** C# (.NET Framework 4.8)
- **Rendering:** [Aiv.Fast2D](https://www.nuget.org/packages/Aiv.Fast2D) — a lightweight OpenGL-based 2D sprite/window wrapper used in AIV's curriculum, built on top of **OpenTK**
- **Audio dependencies:** Aiv.Audio / NVorbis are referenced from the project template but unused by the current game logic
- **Persistence:** a hand-rolled win counter saved to a local XML file

## ⚙️ technical/

### Architecture

Mastermind runs on a small hand-built engine layer sitting on top of Aiv.Fast2D, rather than calling the rendering/window API directly from game code:

- **`GameObject`** is the base class for every visible entity (slots, pins, buttons, background, text). It owns a `Sprite`/`Texture` pair and self-registers into the relevant managers on construction.
- **Interfaces** (`IUpdatable`, `IDrawable`, `IInputable`, `IHoverable`) define per-behavior contracts; a `GameObject` always updates and draws, and opts into input/hover handling only where needed (e.g. `PlaySlot`, `ConfirmButton`).
- **Static manager classes** (`UpdateMgr`, `DrawMgr`, `InputMgr`, `HoverMgr`, `GfxMgr`) act as lightweight, global service locators: each object registers itself on creation and unregisters on `Destroy()`, and `Game.Play()` just drives one loop — Input → Update → Hover → Draw — over whatever's currently registered, instead of the game loop knowing about specific game objects.
- **Game-specific managers** (`SlotMgr`, `PinMgr`, `CoderMgr`, `BlockMgr`) sit a level above the engine layer and own the actual Mastermind rules: grid layout, secret code generation, and guess scoring.
- **`Engine/Physics`** (`BoxCollider`, `CircleCollider`, `RigidBody`, `ColliderFactory`) isn't a physics simulation — it's reused purely as hit-testing for mouse input (`Collider.Contains(mousePosition)`), which is a pragmatic reuse of a physics-shaped API for a UI problem rather than writing a separate hit-test utility.

### Key algorithms & data structures

The core of the project is `SlotMgr.CalculateRow()`, which scores a guessed row against the hidden code. The naive approach — comparing colors index-by-index — breaks as soon as the secret code or the guess contains repeated colors, so the actual implementation:

1. Builds per-color occurrence counters for both the guessed row and the secret code (`counterColorPlaySlot`, `counterColorHiddenSlot`) instead of just checking equality.
2. Walks the guess once, marking black pegs on exact position matches and tentative white pegs based on whether a color's count in the guess is still within its count in the secret code.
3. Tracks a `counterOverwriteWhite` correction for the edge case where a color that was tentatively scored white later turns out to be over-counted once black matches are accounted for, and demotes the extra white peg(s) back to empty via `RemoveWhite`.
4. Sorts the resulting pegs (black → white → empty) with a manual selection sort — over `Array.Sort`, kept intentionally simple/explicit for a first-year data-structures exercise.

Other notable pieces:
- **Secret code generation:** `RandomGenerator` wraps `System.Random` to produce the 4 hidden colors independently, so repeats in the secret code are allowed by design (this is what makes the counting logic above necessary in the first place).
- **Win persistence:** `WinsConfig` reads/writes a win counter to `Configs/Wins.xml`, toggling the file's `ReadOnly` attribute off only for the duration of a write — a deliberate (if unusual) guard against accidental external edits to the save file.

### Design decisions

**Scoring duplicate colors**

- **Problem:** The duplicate-color scoring algorithm above was the part that took the most iteration.
- **Options:** An index-by-index comparison is trivial to write and looks correct until you test a guess with two of the same color against a secret code with only one — at that point you either over-reward the guess with duplicate pegs or under-reward it by ignoring a legitimate partial match.
- **Choice:** Getting `CalculateRow()` to only count each secret-code color as many times as it actually appears, while still separating "right spot" from "right color, wrong spot," is what pushed the method toward count-based bookkeeping (`counterColorPlaySlot` / `counterColorHiddenSlot`) instead of a simpler direct comparison, at the cost of a noticeably denser method than the rest of the codebase.

## License & credits

Released under the [MIT License](LICENSE).
