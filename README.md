# Mastermind

*A digital version of Mastermind, built in C# with the "Aiv.Fast2D" library.*

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=c-sharp&logoColor=white)
![.NET Framework](https://img.shields.io/badge/.NET_Framework-4.8-512BD4?style=flat&logo=dotnet&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-via_Aiv.Fast2D-5586A4?style=flat&logo=opengl&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat)

![Gameplay screenshot](https://github.com/user-attachments/assets/e3525724-13c1-4923-b714-6b675bca65db)
![Gameplay screenshot: feedback pegs](https://github.com/user-attachments/assets/ec460ef9-0205-4cdf-8213-c02555586366)

**[Playable demo on itch.io](https://manu2402.itch.io/mastermind)**

## 🔎 overview/

Mastermind is a fully playable digital port of the classic code-breaking board game. The player has up to 9 attempts to guess a hidden 4-color sequence. After every guess, the "coder" grades it with black pegs for exact matches and white pegs for the right color in the wrong position.

- **Why:** I made it after my first year at AIV (Accademia Italiana Videogiochi), to put freshly learned C# and OpenGL fundamentals into a real, shippable game instead of isolated exercises.
- **My role:** Solo project. I did the game logic, a small custom rendering and input engine, and every piece of art, with no external framework beyond Aiv.Fast2D, the low-level wrapper provided by the course.
- **What I learned:**
  - How to design a scoring algorithm that handles duplicate colors correctly. You have to count colors as well as compare them index by index, a lesson that trips up most first attempts at Mastermind.
  - What it takes to ship a complete, self-contained game, art included, with no creative constraints from a brief.
  - The value of a small, reusable manager/interface layer (`IUpdatable`, `IDrawable`, `IInputable`, `IHoverable`) over hardcoding update, draw and input logic in each object.
- **Status:** Complete, playable and published on itch.io.

## 🕹️ functional/

### Quick start

**Requirements**

- Windows (targets `.NET Framework 4.8`)
- Visual Studio (or MSBuild) to build and to restore the NuGet packages (`Aiv.Fast2D`, `Aiv.Audio`, `NVorbis`, `OpenTK`, `System.ValueTuple`)

**Setup**

1. Clone the repo.
2. Open `Mastermind/Mastermind_Game/Mastermind/Mastermind.csproj` in Visual Studio.
3. Restore the NuGet packages.
4. Build and run.

You can also download the prebuilt version from itch.io: **[manu2402.itch.io/mastermind](https://manu2402.itch.io/mastermind)**

### Usage

The game runs in a fixed 800×800 window and uses only the mouse.

- Click an empty slot in the active row to select it, then click one of the 6 color pins to fill it.
- Fill all 4 slots in the row and press **Confirm** to lock in the guess.
- The row is graded instantly: black pegs (right color, right spot) and white pegs (right color, wrong spot) appear next to it.
- You have 9 rows to crack the code before the hidden colors are revealed.
- A **Rules** button toggles an in-game overlay with controls and rules at any time.

### Configuration

Grid size (9 rows × 4 columns), color count (6 + empty) and window resolution are constants in `SlotMgr`, `PinMgr` and `Game`. There is no in-game settings menu, so changing the difficulty means editing those values and rebuilding.

### Tech stack

- **Language:** C# (.NET Framework 4.8)
- **Rendering:** [Aiv.Fast2D](https://www.nuget.org/packages/Aiv.Fast2D), a lightweight OpenGL-based 2D sprite and window wrapper used in AIV's curriculum, built on top of **OpenTK**
- **Audio dependencies:** Aiv.Audio and NVorbis are referenced by the project template, but the current game logic doesn't use them
- **Persistence:** a hand-written win counter saved to a local XML file

## ⚙️ technical/

### Architecture

Mastermind runs on a small engine layer that I built on top of Aiv.Fast2D, so the game code never calls the rendering and window API directly:

- **`GameObject`** is the base class for every visible entity (slots, pins, buttons, background, text). It owns a `Sprite`/`Texture` pair and registers itself with the relevant managers on construction.
- **Interfaces** (`IUpdatable`, `IDrawable`, `IInputable`, `IHoverable`) define a contract per behavior. A `GameObject` always updates and draws, and opts into input or hover handling only where needed (e.g. `PlaySlot`, `ConfirmButton`).
- **Static manager classes** (`UpdateMgr`, `DrawMgr`, `InputMgr`, `HoverMgr`, `GfxMgr`) act as lightweight, global service locators. Each object registers on creation and unregisters on `Destroy()`. `Game.Play()` drives a single loop (Input → Update → Hover → Draw) over whatever is currently registered, so it doesn't need to know about specific game objects.
- **Game-specific managers** (`SlotMgr`, `PinMgr`, `CoderMgr`, `BlockMgr`) sit a level above the engine layer and own the Mastermind rules: grid layout, secret code generation and guess scoring.
- **`Engine/Physics`** (`BoxCollider`, `CircleCollider`, `RigidBody`, `ColliderFactory`) doesn't simulate physics. I reused it purely for mouse hit-testing (`Collider.Contains(mousePosition)`), a pragmatic way to solve a UI problem without writing a separate hit-test utility.

### Key algorithms & data structures

The core of the project is `SlotMgr.CalculateRow()`, which scores a guessed row against the hidden code. Comparing colors index by index breaks as soon as the code or the guess contains repeated colors, so the method works like this:

1. It builds per-color occurrence counters for the guessed row and the secret code (`counterColorPlaySlot`, `counterColorHiddenSlot`).
2. It walks the guess once, marking black pegs on exact position matches. It also marks tentative white pegs, based on whether a color's count in the guess is still within its count in the secret code.
3. It tracks a `counterOverwriteWhite` correction for one edge case: a color tentatively scored white can turn out to be over-counted once black matches are included. The extra white pegs are demoted back to empty via `RemoveWhite`.
4. It sorts the resulting pegs (black → white → empty) with a manual selection sort. I preferred it to `Array.Sort` to keep things simple and explicit, as a first-year data-structures exercise.

Other notable pieces:

- **Secret code generation:** `RandomGenerator` wraps `System.Random` and picks the 4 hidden colors independently. Repeats in the secret code are allowed by design, which is why the counting logic above is needed.
- **Win persistence:** `WinsConfig` reads and writes a win counter in `Configs/Wins.xml`, turning the file's `ReadOnly` attribute off only for the duration of a write. It's an unusual but intentional guard against accidental external edits to the save file.

### Design decisions

**Scoring duplicate colors**

- **Problem:** The duplicate-color scoring took the most iteration of anything in the project.
- **Options:** An index-by-index comparison is trivial to write and looks correct, until you test a guess with two pegs of the same color against a code that has only one. At that point you either over-reward the guess with duplicate pegs or ignore a legitimate partial match.
- **Choice:** `CalculateRow()` uses count-based bookkeeping (`counterColorPlaySlot` / `counterColorHiddenSlot`). Each secret-code color counts only as many times as it appears, while "right spot" and "right color, wrong spot" stay separate.
- **Cost:** The method is noticeably denser than the rest of the codebase.

## License & credits

Released under the [MIT License](LICENSE).
