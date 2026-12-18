[한국어](../docs/AUDIO_RESEARCH.md) · [English](../docs-en/AUDIO_RESEARCH.md) · [日本語](../docs-ja/AUDIO_RESEARCH.md) · [简体中文](../docs-zh-CN/AUDIO_RESEARCH.md)

> This is a translation of the Korean document.

# 🎵 HANS Audio Pipeline Analysis & BGM Modding Research Notes

> **Researcher:** Lead Modder Hwapyeong  
> **Target Game:** HANS (Steam AppID: 2616420 / Unreal Engine 5.1+ IoStore)

---

## 📌 Summary of Key Findings

Even when the sub-channels (`Music`, `SFX`) in the in-game audio options menu are muted 100% at runtime, certain in-game sounds and ambience bypass those sub-channels and route directly to the top-level **`MASTER` bus (Direct Bypass Route)**, causing vanilla sound leakage.

```mermaid
flowchart TD
    subgraph "HANS Audio Routing Architecture"
        A[In-game Sound Assets / MetaSound] --> B{SoundClass Routing}
        B -->|Normal Sub-channel| C[Music SoundClass]
        B -->|Normal Sub-channel| D[SFX SoundClass]
        B -->|Leak Path / Bypass| E[Direct to MASTER Top-level Bus]
        
        C -->|Muted via Mod| F[Blocked / Muted]
        D -->|Muted via Mod| G[Blocked / Muted]
        E -->|Bypasses Filtering| H[Audio Plays Through Speakers / Sound Leak]
    end
```

---

## 🔍 Phenomenon Analysis & Root Cause

### 1. In-Game Settings Menu Slider Hierarchy
HANS's audio settings UI (`AudioSettingsPage_C` / `AutoSettings`) is controlled by the following 3 independent sliders:
1. **MASTER** (top-level master sound class)
2. **Music** (dedicated background music sound class)
3. **SFX** (dedicated sound effects sound class)

### 2. Verification of Blocking the 2 Sub-Channels
- Calling `GI_Hans_C:MusicVolumeChanged(0.0)` and `GI_Hans_C:SFXVolumeChanged(0.0)` via the mod and directly muting in-game `AudioComponent` instances confirmed that **the two sub-channels (`Music`, `SFX`) are properly silenced**.

### 3. Direct MASTER Channel Leak (Root Cause)
- Certain background music, environmental ambience, or system sound assets are not assigned to the `Music` or `SFX` sub-sound classes and instead route directly into the top-level `MASTER` sound class.
- Consequently, no matter how thoroughly the sub-channels are turned off, vanilla audio leaks out of the speakers through the top-level `MASTER` channel and mixes with external custom audio tracks.

---

## 🛠️ Technical Roadmap for Future BGM Replacement Modding

### Approach A: Intercept Runtime Master Bus Routing
- Intercept routing or control volume at the top-level `MASTER` sound class (`USoundClass`) or default sound mix (`DefaultBaseSoundMix`) level rather than the sub-channels.
- Cons: Risks silencing all game audio, requiring delicate separation from custom audio.

### Approach B: IoStore Asset-Level Replacement (Strongly Recommended)
- Instead of runtime memory hooking, inspect the actual BGM asset (`MetaSoundSource /Game/HANS/SFX/Music/Music.Music`) inside Unreal Engine 5's IoStore package (`Hans\Content\Paks\Hans-Windows.pak` / `.ucas`) using Unreal modding tools (FModel, UnrealPak, Repak, etc.).
- Package a blank silent sound or replacement music file with the identical asset structure at that asset path, and inject it as a mod PAK into `Hans/Content/Paks/~mods`.
- Pros: No need to touch engine code or volume buses—the vanilla sound engine recognizes the custom audio as its own native BGM and plays it back cleanly with zero defects.
