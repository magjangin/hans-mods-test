[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> This is a translation of the Korean document.

# GravityMod for HANS (UE4SS)

A real-time gravity and character physics parameter manipulation mod for the Steam indie platformer **HANS**.  
Powered by the UE4SS (Unreal Engine 4/5 Scripting System) Lua API.

---

## 🔬 Technical Architecture & Internals

### 1. Unreal Engine Physics Pipeline Analysis
In Unreal Engine's character movement component (`UCharacterMovementComponent`), the actual gravitational acceleration experienced by the character each frame is calculated as:

$$\text{Effective Gravity Z} = \text{WorldSettings:GetGravityZ()} \times \text{CharacterMovement.GravityScale}$$

Normally, mods often attempt to modify only `WorldSettings.WorldGravityZ`. However, inside UE4's `AWorldSettings::GetGravityZ()`, if the `bGlobalGravitySet` flag is disabled, the engine re-derives and overwrites the value with the project default gravity (`DefaultGravityZ`), causing changes not to persist.

To overcome this, the mod manipulates engine core parameters as follows:
1. At game start, `CaptureOriginalsOnce()` cleanly backs up the vanilla physics parameters (`OriginalWorldGravityZ`, `OriginalGlobalGravityZ`, `OriginalGravityScale`) once in memory.
2. When changing gravity, it sets `WorldSettings.GlobalGravityZ` to the target value and enables `WorldSettings.bGlobalGravitySet = true`.
3. Each character movement's individual `GravityScale` is left untouched so the game's original tuning (jump/fall damping, etc.) is preserved.

### 2. Asynchronous Guardian Loop (`LoopAsync`)
During play, whenever a level transition occurs (Level Streaming or Seamless/Non-Seamless Travel) or the player respawns at a checkpoint, Unreal Engine creates a new `WorldSettings` actor and resets gravity back to the default (`-980.0`).

To prevent this, a background task `LoopAsync(250ms)` runs continuously:
- Checks for drift in `WorldSettings.bGlobalGravitySet` and `GlobalGravityZ` every 250ms.
- If the value has been reset to the engine default, it calls `ExecuteInGameThread()` to safely reapply the user's configured gravity on the main game thread.

---

## 🎮 Hotkeys & Mod Presets

| Hotkey | Numpad | Preset Name | Gravity Scale | Computed GravityZ | Behavior & Physics Characteristics |
| :---: | :---: | :--- | :---: | :---: | :--- |
| **`F1`** | **`Num 1`** | **Original** | `1.0x` | `-980.0` | Fully restores the backed-up vanilla game physics and global gravity |
| **`F2`** | **`Num 2`** | **Low** | `0.25x` | `-245.0` | Gentle falling speed and extended airtime |
| **`F3`** | **`Num 3`** | **Moon** | `0.08x` | `-78.4` | Ultra-low lunar gravity for clearing difficult jump sections easily |
| **`F4`** | **`Num 4`** | **Zero** | `0.0x` | `0.0` | Immediately cancels vertical fall speed with `LaunchCharacter(Z=0)` for full mid-air hover |
| **`F5`** | **`Num 5`** | **Floating** | `0.05x` | `-49.0` | Grants a single upward impulse `LaunchCharacter(Z=750)` followed by a slow float downward |
| **`↑`** | - | **Upward Thrust** | - | - | Applies `400` upward thrust while in Zero (`0.0x`) or Ultra-Low (`<= 0.1x`) gravity |
| **`F6`** | - | **Status Diagnostics** | - | - | Prints current gravity, `GravityScale`, `Effective Gravity`, and `JumpZVelocity` to the console |

---

## 📂 File Structure

```text
GravityMod/
├── enabled.txt          # UE4SS mod activation flag file
├── README.md            # Module documentation
└── scripts/
    └── main.lua         # Lua source code
```

---

## ⚙️ Customization Guide

To change gravity multipliers or thrust force, open `GravityMod/scripts/main.lua` in a text editor and edit the relevant lines:

```lua
-- Example: change F2 multiplier (default 0.25 -> lighter 0.15)
RegisterKeyBind(Key.F2, function() ApplyGravity(0.15, "Custom Low Gravity (Custom 0.15x)") end)

-- Change F5 upward impulse strength (default Z=750 -> 1000)
player:LaunchCharacter({X = 0, Y = 0, Z = 1000}, false, true)
```
