[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> This is a translation of the Korean document.

# UnlockAllMod for HANS (UE4SS)

An all-in-one unlock mod for the Steam indie platformer **HANS** that **automatically unlocks all 45 skins and all 23 achievements (including Steam achievement syncing) at 100% zero-keypress on game launch**.  
Powered by the UE4SS (Unreal Engine 4/5 Scripting System) Lua API and a binary save patcher.

---

## ⚡ Zero-Keypress Automatic Unlock Mechanism

Without **requiring the user to press any key**, this mod automatically completes all skins and achievements on game launch through a 3-stage pipeline:

1. **Preemptive Disk Save Injection:** Immediately upon mod load, patches `skinslot.sav` and `achslot.sav` in `%LOCALAPPDATA%\Hans\Saved\SaveGames\` byte-by-byte so every skin is already unlocked as soon as you enter the main menu's skin selection screen.
2. **Background Guardian Loop (`LoopAsync 1000ms`):** As soon as a game level or the main menu loads and spawns the `BP_SkinManager_C` and `BP_AchievementManager_C` actors in memory, detects them and precisely invokes the unlock functions once for all 45 skins and 23 achievements.
3. **Direct Steam Achievement Sync & Anti-Spam:** Once skins/achievements are unlocked, the guardian loop automatically terminates (`return true`) to **100% prevent log spam and redundant repeated calls**, while **triggering real Steam achievement popups immediately** via the native Steamworks bridge.

---

## 🔬 Technical Architecture & How It Works

### 1. In-Game Unreal Engine UFunction Auto-Detection & Invocation
* **Skin Manager (`ABP_SkinManager_C`)**:
  * Members: `TMap<TEnumAsByte<E_Skins::Type>, bool> Skins`, `UBP_SaveSkins_C* SaveSkins`
  * Function: `void UnlockASkin(TEnumAsByte<E_Skins::Type> UnlockedSkin);`
  * 45 skin enum entries total: `E_Skins::Type::NewEnumerator0` (0) ~ `NewEnumerator44` (44)
  * Once the in-game manager actor spawns, automatically calls `sm:UnlockASkin(i)` sequentially from `0` to `44` to update in-game rendered meshes and save state.

* **Achievement Manager (`ABP_AchievementManager_C`)**:
  * Members: `TMap<TEnumAsByte<EAchievements::Type>, bool> Achievements`, `UBP_SaveAchs_C* SaveAchs`
  * Function: `void UnlockAchievement(TEnumAsByte<EAchievements::Type> Achievement);`
  * 23 achievement enum entries total: `EAchievements::Type::NewEnumerator0` (0) ~ `NewEnumerator22` (22)
  * Calling unlock causes the in-game Blueprint to spawn a `BP_Achievement_C` actor, forwarding through Unreal Engine's `UWriteAchievementProgressCallbackProxy` node to the Steamworks API so **actual Steam achievement popups fire immediately**.

### 2. Direct GVAS Binary Save File Patching
* **Skin Save:** `%LOCALAPPDATA%\Hans\Saved\SaveGames\skinslot.sav`
  * Overwrites the `MapProperty` block `SavedSkins` with all 45 enum keys (`E_Skins::NewEnumerator0` ~ `44`) and `true` (`0x01`) flags.
  * Preserves trailing properties stored after the map, such as `SelectedMesh` (the currently equipped skin), by calculating the end of the map payload from the existing tag's size field and appending the trailing bytes.
* **Achievement Save:** `%LOCALAPPDATA%\Hans\Saved\SaveGames\achslot.sav`
  * Overwrites the `MapProperty` block `Achievements` with all 23 enum keys (`EAchievements::NewEnumerator0` ~ `22`) and `true` (`0x01`) flags.

---

## 🎮 Emergency Manual Hotkeys (Optional)

Everything unlocks automatically by default so no keys are needed, but manual re-trigger hotkeys are also provided if needed:

| Hotkey | Numpad | Function | Description |
| :---: | :---: | :--- | :--- |
| **`F7`** | **`Num 7`** | **Manually Unlock All Skins** | Immediately re-unlocks all 45 watermelon skins |
| **`F8`** | **`Num 8`** | **Manually Unlock All Achievements** | Manually re-unlocks all 23 in-game achievements and re-sends Steam achievements |
| **`F9`** | **`Num 9`** | **All-in-One Manual Unlock** | Simultaneously re-unlocks all 45 skins + 23 achievements |

---

## 📂 File Structure

```text
UnlockAllMod/
├── enabled.txt          # UE4SS mod activation flag
├── README.md            # Module documentation
├── unlock_steam_achievements.py  # Direct Steam achievement unlocker (located & run relative to mod folder)
└── scripts/
    └── main.lua         # Lua runtime unlocker & binary patcher implementation
```
