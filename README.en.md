[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> This is a translation of the Korean README. Linked documents are written in Korean.

<div align="center">

# 🎮 HANS UE4SS Mod Collection

**A high-performance UE4SS Lua mod package for [HANS](https://store.steampowered.com/app/2616420/HANS/), an indie precision platformer on Steam**

[![Game](https://img.shields.io/badge/Game-HANS%20(Steam)-1b2838?style=for-the-badge&logo=steam&logoColor=white)](https://store.steampowered.com/app/2616420/HANS/)
[![AppID](https://img.shields.io/badge/AppID-2616420-blue?style=for-the-badge&logo=steam)](https://steamdb.info/app/2616420/)
[![Engine](https://img.shields.io/badge/Engine-Unreal%20Engine-313131?style=for-the-badge&logo=unrealengine&logoColor=white)](https://www.unrealengine.com/)
[![Modloader](https://img.shields.io/badge/Modloader-UE4SS%20v3.0+-orange?style=for-the-badge)](https://github.com/UE4SS-RE/RE-UE4SS)
[![Language](https://img.shields.io/badge/Script-Lua%205.4-000080?style=for-the-badge&logo=lua&logoColor=white)](https://www.lua.org/)

<br/>

[Mods](#-mod-details) • [Quick Start](#-quick-start-one-click-batch-scripts) • [Technical Architecture](#-technical-architecture--how-it-works) • [Directory Structure](#-directory-structure) • [Troubleshooting](#-troubleshooting--faq)

---

</div>

## 📖 Overview

This repository is a collection of Lua mods built on **UE4SS (Unreal Engine 4/5 Scripting System)** for **HANS**, a physics-based jump action game known for its extreme difficulty. The mods maximize player convenience, correct engine defects in the game itself, and let you enjoy all content right away.

* 🕹️ **GravityMod:** A real-time gravity controller that does not reset on map changes or respawns (zero gravity, moon gravity, floating, and more)
* 🖥️ **WindowModeFix:** A hands-off automatic fix for the bug where windowed mode is forcibly reset to fullscreen when entering the title screen and main menu
* 🏆 **UnlockAllMod:** An all-in-one unlocker, working both live and offline, for all 45 watermelon skins and all 23 achievements (including real Steam achievement integration)
* ⚡ **Hot-Sync deployment automation:** One-click management scripts that use NTFS Directory Junctions so code changes take effect in the game immediately, without copying files

---

## 📦 Mod Details

### 1. 🌌 GravityMod (real-time gravity & physics control mod)
> **Module path:** [`GravityMod/`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/GravityMod) | **Detailed documentation:** [`GravityMod/README.md`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/GravityMod/README.md)

Controls the player character's gravity and kinetic energy in real time.  
Because of how Unreal Engine works, the `WorldSettings` actor is recreated when the level changes or when you respawn at a checkpoint, which reverts gravity. A **250 ms asynchronous guardian loop (`LoopAsync`)** fully guards against this.

#### 🎮 Hotkey mapping table
| Hotkey | Numpad | Preset name | Gravity multiplier | GravityZ value | Behavior and physics mechanism |
| :---: | :---: | :--- | :---: | :---: | :--- |
| **`F1`** | **`Num 1`** | **Original state (Original)** | `1.0x` | `-980.0` | Fully (100%) restores the backed-up global gravity and physics state of the unmodded game |
| **`F2`** | **`Num 2`** | **Low gravity (Low)** | `0.25x` | `-245.0` | Gentler fall speed and longer airtime (makes jumps easier) |
| **`F3`** | **`Num 3`** | **Moon gravity (Moon)** | `0.08x` | `-78.4` | Ultra-low gravity on par with the lunar surface, for clearing long-jump sections |
| **`F4`** | **`Num 4`** | **Zero gravity (Zero)** | `0.0x` | `0.0` | Immediately resets vertical fall speed to `0` and holds you completely still in midair |
| **`F5`** | **`Num 5`** | **Floating** | `0.05x` | `-49.0` | Applies an upward impulse of `750`, then glides smoothly |
| **`↑`** | - | **Upward thrust (Thrust)** | - | - | Applies `400` of upward thrust in zero gravity (0.0x) or ultra-low gravity (0.1x or below) |
| **`F6`** | - | **Status diagnosis (Status)** | - | - | Prints the current gravity, `GravityScale`, `Effective Gravity` and `JumpZVelocity` to the console window |

---

### 2. 🪟 WindowModeFix (fix for windowed mode being forced to fullscreen)
> **Module path:** [`WindowModeFix/`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/WindowModeFix) | **Detailed documentation:** [`WindowModeFix/README.md`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/WindowModeFix/README.md)

HANS's built-in Blueprint (`WBP_MainMenuUI`) has a defect: every time you enter the main menu, it forcibly appends `f` to the current resolution and applies fullscreen.  
This mod uses a **timing-marker window (0.5 s)** hooking technique that detects the interval between calls to the Kismet String conversion function and the settings-apply function. It precisely intercepts only the buggy call and immediately replaces it with the actual window mode the player saved (`Settings.ini`).

* **How it works:** Runs fully automatically (100%) in the background with no interference and no key presses needed.
* **Settings fully preserved:** The windowed (`w`) and borderless windowed (`wf`) modes you set in the options menu stay in effect permanently.

---

### 3. 🏆 UnlockAllMod (fully automatic unlocker for all skins & achievements)
> **Module path:** [`UnlockAllMod/`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/UnlockAllMod) | **Detailed documentation:** [`UnlockAllMod/README.md`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/UnlockAllMod/README.md)

**As soon as the game starts, with no key input**, all **45 hidden watermelon skins** and **all 23 achievements (with triggering of real Steam achievement pop-ups)** in the game are unlocked automatically (100%).

* ⚡ **Fully automatic & anti-spam (Zero-Keypress & Anti-Spam):** The save files are patched pre-emptively as soon as the mod loads, and the background guardian loop (`LoopAsync`) detects when the manager actors spawn, performs a precise one-time automatic unlock, then ends the loop immediately (`return true`), so **log spam is 100% prevented**.
* 🏆 **Steam achievements 100% guaranteed:** In addition to the in-game calls, **22 real Steam achievements are earned immediately** through a bridge to the native Steamworks API (`steam_api64.dll`).
* 🎮 **Dual safeguard (Dual Guarantee):** In-game runtime actor UFunction calls and direct patching of the GVAS binary save files on disk (`skinslot.sav`, `achslot.sav`) work at the same time, so everything is fully applied both in the main menu and in-game.
* 🚀 **One-click auto-run:** When you run `2_게임실행.bat` (launch game), the save patch runs automatically right before the game starts.
* 🕹️ **Emergency manual hotkeys (optional):**
  * **`F7` / `Num 7`**: Manually re-unlock all 45 skins
  * **`F8` / `Num 8`**: Manually re-unlock all 23 achievements & resend Steam achievements
  * **`F9` / `Num 9`**: All-in-one manual full re-unlock of skins + achievements

---

## 🔬 Technical Architecture & How It Works

### 1. Unreal Engine gravity calculation pipeline
Unreal Engine's `CharacterMovementComponent` computes a character's final gravity through the following hierarchy:

$$\text{Player Gravity} = \text{WorldSettings:GetGravityZ()} \times \text{CharacterMovement.GravityScale}$$

If you change only the `WorldSettings.WorldGravityZ` property, the engine internally recalculates from the project default value when `bGlobalGravitySet` is off, so the value gets reset.

```mermaid
flowchart TD
    A[User hotkey input] --> B{Already run once?}
    B -- No --> C[CaptureOriginalsOnce: back up original parameters in memory]
    B -- Yes --> D[Set GlobalGravityZ & enable bGlobalGravitySet = true]
    C --> D
    D --> E[Apply on main game thread via ExecuteInGameThread]
    
    subgraph "Background guardian (LoopAsync 250ms)"
        F[Check every 250ms] --> G{Gravity reset detected from level change/respawn?}
        G -- Yes --> H[Re-inject and restore target gravity value]
        G -- No --> I[Wait]
    end
```

### 2. Hooking mechanism of the window mode bug fix
```mermaid
sequenceDiagram
    autonumber
    actor Player as Game Engine (Main Menu)
    participant Kismet as KismetStringLibrary
    participant FixMod as WindowModeFix (Lua Hook)
    participant Settings as AutoSettings Manager
    participant File as Settings.ini

    Player->>Kismet: Conv_Vector2dToString(ViewportSize)
    Kismet-->>FixMod: [Record marker] Update timestamp (start 0.5s tolerance window)
    
    Player->>Settings: ApplySettingStatic(Key="r.setres", Value="1920x1080f")
    Settings-->>FixMod: [Intercept] Receive argument parameters
    
    alt Called within 0.5s && "f" forced-fullscreen pattern
        FixMod->>File: Read the user's actual saved resolution (r.setres)
        File-->>FixMod: "1920x1080w" (windowed mode value)
        FixMod->>Settings: Replace setting.Value with "1920x1080w"
        Note over Settings: Rendering safely stays in the window mode the user chose
    else User changed it manually in the settings menu
        FixMod->>Settings: Pass the original request through unchanged (Pass-through)
    end
```

### 3. Mechanism for unlocking all skins and achievements
```mermaid
flowchart LR
    subgraph "UnlockAllMod run"
        Trigger[F7 / F8 / F9 or automatic on game start]
    end

    subgraph "In-game runtime (UE4SS)"
        Trigger --> SM[BP_SkinManager_C:UnlockASkin 0..44]
        Trigger --> AM[BP_AchievementManager_C:UnlockAchievement 0..22]
        AM --> Proxy[Spawn BP_Achievement_C]
        Proxy --> Steam[Steamworks API: WriteAchievementProgress]
    end

    subgraph "Save file patcher (GVAS binary engine)"
        Trigger --> PatchSkin[skinslot.sav: inject SavedSkins Map]
        Trigger --> PatchAch[achslot.sav: inject Achievements Map]
    end
```

---

## 🚀 Quick Start (One-Click Batch Scripts)

Instead of copying files by hand, just double-click the files in numbered order to apply everything right away:

| No. | Executable | Description | Internal mechanism |
| :---: | :--- | :--- | :--- |
| **`1`** | **`1_모드연결_및_활성화.bat`** | **Link and enable mods** | Creates NTFS Junctions in the game's UE4SS `Mods` folder and automatically registers the 3 mods in `mods.txt` |
| **`2`** | **`2_게임실행.bat`** | **Launch the game directly** | Patches the save, then launches via the local installation (`Hans.exe`) or the Steam URL protocol (`steam://rungameid/2616420`) |
| **`3`** | **`3_모드연결해제.bat`** | **Safely remove mods** | Leaves the original project files untouched and safely removes only the links in the game folder and the `mods.txt` entries |
| **`4`** | **`4_스킨_업적_즉시해금.bat`** | **Unlock skins & achievements instantly** | Backs up the existing save, then injects 45 skins and 23 achievements immediately (works offline / without the game running) |

> [!TIP]
> **What is the Hot-Sync (copy-free live development) environment?**  
> This project creates **NTFS Directory Junction** links in the Windows file system.  
> So when you edit a `.lua` file in the repository, there is no need to copy it to the game folder again; restarting the game (or reloading UE4SS mods) is enough to apply it immediately.

---

## 🛠️ Manual Installation

If you want to install manually without the batch files:

1. Download UE4SS from the [official UE4SS releases](https://github.com/UE4SS-RE/RE-UE4SS/releases) and install it in the directory containing the HANS executable binary.
   * Installation path: `<HANS installation path>\Hans\Binaries\Win64\`
2. Copy the `GravityMod`, `WindowModeFix` and `UnlockAllMod` folders from this repository to the following path:
   * `<HANS installation path>\Hans\Binaries\Win64\ue4ss\Mods\`
3. Open the `<HANS installation path>\Hans\Binaries\Win64\ue4ss\Mods\mods.txt` file and add the following lines:
   ```ini
   GravityMod : 1
   WindowModeFix : 1
   UnlockAllMod : 1
   ```
4. Launch the game.

---

## 📁 Directory Structure

```text
hans-mods-test/
├── .gitignore                     # Defines items excluded from Git (logs, cache, etc.)
├── 1_모드연결_및_활성화.bat       # Creates Junction links and auto-registers in mods.txt
├── 2_게임실행.bat                # One-click launch script for the HANS game
├── 3_모드연결해제.bat             # Removes Junction links and restores mods.txt
├── 4_스킨_업적_즉시해금.bat       # One-click batch file that instantly unlocks via the save files
├── config.ps1                    # Shared script settings such as the game path and mod list (edit paths only here)
├── setup_mod.ps1                 # Core PowerShell logic for automating mod linking
├── unlink_mod.ps1                # Core PowerShell logic for unlinking mods
├── launch_game.ps1               # Patches the save, then launches the game
├── unlock_all.ps1                # PowerShell script that patches the skin & achievement save binaries
├── README.md                     # Main project documentation (this document)
│
├── docs/                         # Technical analysis and research documents
│   └── AUDIO_RESEARCH.md         # Research notes on the audio pipeline analysis and MASTER bus direct-routing leak
│
├── GravityMod/                   # [Module 1] Real-time gravity controller
│   ├── enabled.txt               # Mod enable flag
│   ├── README.md                 # GravityMod technical details
│   └── scripts/
│       └── main.lua              # Implementation of gravity control and the guardian loop
│
├── WindowModeFix/                # [Module 2] Window mode bug fix
│   ├── enabled.txt               # Mod enable flag
│   ├── README.md                 # WindowModeFix technical details
│   └── scripts/
│       └── main.lua              # Implementation of the Kismet/AutoSettings hooks
│
└── UnlockAllMod/                 # [Module 3] Unlocker for all skins & achievements
    ├── enabled.txt               # Mod enable flag
    ├── README.md                 # UnlockAllMod technical details
    ├── unlock_steam_achievements.py  # Earns Steam achievements directly via steam_api64.dll (uses its own GAME_DIR constant)
    └── scripts/
        └── main.lua              # Runtime UFunction calls and live patch logic
```

---

## 📋 System Requirements and Default Environment

* **Operating system:** Windows 10 / 11 (64-bit)
* **Target game:** [HANS (Steam)](https://store.steampowered.com/app/2616420/HANS/) (AppID: `2616420`)
* **Required tool:** UE4SS (Unreal Engine 4/5 Scripting System, v3.0 or later recommended)
* **Default installation path:** `H:\steam\steamapps\common\HANS\Hans\Binaries\Win64\ue4ss\Mods`
* **Settings file location:** `%LOCALAPPDATA%\Hans\Saved\Config\Windows\Settings.ini`
* **Save file location:** `%LOCALAPPDATA%\Hans\Saved\SaveGames\` (`skinslot.sav`, `achslot.sav`)

---

## ❓ Troubleshooting & FAQ

**Q1. Pressing the hotkeys does not change gravity, or nothing happens.**
- Check that the UE4SS console window appears normally.
- Check that `GravityMod : 1` is listed in the `ue4ss/mods.txt` file.
- The physics component is bound only when you press the key while your character has fully spawned in an in-game map, not in the game's main menu.

**Q2. Windowed mode still switches to fullscreen.**
- Check that the `%LOCALAPPDATA%\Hans\Saved\Config\Windows\Settings.ini` file is not set to read-only.
- Check that the `r.setres` entry in `Settings.ini` contains a valid resolution (e.g. `1920x1080w`).

**Q3. Skins do not show up right away in the main menu.**
- Run `4_스킨_업적_즉시해금.bat` and then restart the game, or press `F7` in-game.
- Check that `%LOCALAPPDATA%\Hans\Saved\SaveGames\skinslot.sav` was patched correctly.

**Q4. Steam achievements are not earned immediately.**
- The game must be running while the Steam client is logged in.
- Pressing `F8` in-game immediately sends achievement signals to Steamworks through `BP_AchievementManager_C`.

**Q5. I want to remove the mods completely and return to the unmodded state.**
- Running `3_모드연결해제.bat` cleanly restores the links in the game folder and the `mods.txt` settings to their original state.

---

## 📚 Further Research and Technical Documents (Documentation)

* 🎵 [**HANS audio pipeline analysis & BGM modding research notes**](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/docs/AUDIO_RESEARCH.md) (`docs/AUDIO_RESEARCH.md`): A report analyzing the in-game sound class hierarchy and the MASTER bus direct-routing leak (Bypass) phenomenon
