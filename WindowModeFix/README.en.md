[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> This is a translation of the Korean document.

# WindowModeFix for HANS (UE4SS)

A bugfix mod for the Steam indie platformer **HANS** that fixes an engine/Blueprint bug where Windowed mode is forcibly reset to Exclusive Fullscreen whenever entering the main menu.  
Operates via zero-interference hooking powered by UE4SS (Unreal Engine 4/5 Scripting System).

---

## 🐛 Root Cause Analysis of the Original Game Bug

### 1. Settings Persistence Pipeline
* HANS uses the Unreal Engine plugin **AutoSettings** to manage video and game settings.
* When the user selects Windowed mode in the options menu, it is saved to the config file as follows:
  * **File Path:** `%LOCALAPPDATA%\Hans\Saved\Config\Windows\Settings.ini`
  * **Format:** `r.setres=<Width>x<Height><ModeFlag>`
    * `w`: Windowed — e.g. `1920x1080w`
    * `wf`: Borderless Fullscreen — e.g. `1920x1080wf`
    * `f`: Exclusive Fullscreen — e.g. `1920x1080f`

### 2. When the Bug Occurs
* Whenever the title screen or main menu UI (`WBP_MainMenuUI`) loads, its Blueprint reads the current viewport size and forcibly appends the string **`"f"`** as a suffix.
* It then calls `AutoSettings.SettingsManager:ApplySettingStatic`, unconditionally overwriting the setting to fullscreen (`r.setres=1920x1080f`).
* As a result, even if the user saved Windowed mode, entering the title screen or returning to the main menu always kicked the game back to fullscreen.

---

## 🛠️ Solution Mechanism (Timing Marker Window Hooking)

When the user intentionally changes resolution or display mode in the in-game options menu, the mod must not interfere; it should **intervene selectively only when the main menu makes its forced buggy call**.

```mermaid
sequenceDiagram
    autonumber
    actor Player as Player / Game Loop
    participant Kismet as KismetStringLibrary
    participant FixMod as WindowModeFix (Lua)
    participant SettingsMgr as AutoSettings.SettingsManager
    participant Disk as Settings.ini

    Note over Player,SettingsMgr: [Bug trigger upon entering main menu]
    Player->>Kismet: Conv_Vector2dToString(ViewportSize)
    Kismet-->>FixMod: Hook trigger: record timestamp (activate 0.5s marker)
    
    Player->>SettingsMgr: ApplySettingStatic(Key="r.setres", Value="1920x1080f")
    SettingsMgr-->>FixMod: Hook trigger: intercept passed arguments
    
    alt Called within 0.5s && matches forced "f" fullscreen pattern
        FixMod->>Disk: Read actual user setting (ReadSavedSetRes)
        Disk-->>FixMod: Return "1920x1080w"
        FixMod->>SettingsMgr: Replace setting.Value with "1920x1080w"!
        Note right of SettingsMgr: Engine rendering stays in proper Windowed mode
    else User changed setting directly in options menu
        FixMod->>SettingsMgr: Pass original value through untouched (Pass-through)
    end
```

1. **Marker Detection (`Conv_Vector2dToString`)**:
   - Right before forcing fullscreen, `WBP_MainMenuUI` always calls `/Script/Engine.KismetStringLibrary:Conv_Vector2dToString` to convert the viewport vector to a string.
   - The mod hooks this function and marks the `os.clock()` timestamp of the call.
2. **Conditional Filtering (`ApplySettingStatic`)**:
   - When `/Script/AutoSettings.SettingsManager:ApplySettingStatic` is called, it checks whether `Key` is `r.setres` and `Value` matches the forced fullscreen pattern (`%d+x%d+f`).
   - At the same time, it checks whether the call happened within `0.5s (MarkerWindowSec)` of the previous marker timestamp.
3. **User Setting Injection**:
   - When both conditions are met, it parses `Settings.ini` to read the player's saved display mode (e.g. `1920x1080w`) and dynamically swaps the argument passed to the engine.
   - This keeps the user's chosen windowed mode completely intact.

---

## 📂 File Structure

```text
WindowModeFix/
├── enabled.txt          # UE4SS mod activation flag file
├── README.md            # Module documentation
└── scripts/
    └── main.lua         # Hooking and setting replacement logic
```

---

## 💡 Highlights

* **Zero-interference background operation:** Requires no extra hotkeys from the user.
* **Low overhead:** Event-hook driven, consuming virtually zero CPU.
* **Options menu compatible:** Changing windowed mode from the options menu writes normally to `Settings.ini` and persists immediately from then on.
