[한국어](../docs/AUDIO_RESEARCH.md) · [English](../docs-en/AUDIO_RESEARCH.md) · [日本語](../docs-ja/AUDIO_RESEARCH.md) · [简体中文](../docs-zh-CN/AUDIO_RESEARCH.md)

> 本文档为韩语原版的翻译。

# 🎵 HANS 音频流水线分析 & BGM 模组研究记录 (Audio Research Notes)

> **研究者：** Lead Modder Hwapyeong  
> **目标游戏：** HANS (Steam AppID: 2616420 / Unreal Engine 5.1+ IoStore)

---

## 📌 核心发现摘要

即便在运行时将游戏内音频设置菜单的下级子通道（`音乐`、`音效`）100% 静音，仍确认存在部分游戏内声音与环境音不经过子通道、而是直接直连到最顶层 **`MASTER` 总线（Direct Bypass Route）** 输出的原版声音泄漏现象。

```mermaid
flowchart TD
    subgraph "HANS 音频路由架构"
        A[游戏内声音资产 / MetaSound] --> B{SoundClass 路由}
        B -->|正常子通道| C[音乐 SoundClass]
        B -->|正常子通道| D[音效 SoundClass]
        B -->|泄漏路径 / Bypass| E[直连 MASTER 最顶层总线]
        
        C -->|已通过模组静音| F[已拦截 / Muted]
        D -->|已通过模组静音| G[已拦截 / Muted]
        E -->|绕过过滤| H[声音从扬声器泄漏 / Sound Leak]
    end
```

---

## 🔍 现象分析与原因排查

### 1. 游戏内设置菜单滑块层级结构
HANS 的音频设置 UI（`AudioSettingsPage_C` / `AutoSettings`）由以下 3 个独立滑块控制：
1. **MASTER**（最顶层主声音类）
2. **音乐 (Music)**（背景音乐专用声音类）
3. **音效 (SFX)**（效果音专用声音类）

### 2. 下级 2 个子通道拦截验证
- 通过模组调用 `GI_Hans_C:MusicVolumeChanged(0.0)` 与 `GI_Hans_C:SFXVolumeChanged(0.0)`，并直接静音游戏内的 `AudioComponent` 时，已确认**下级 2 个通道（`音乐`、`音效`）可正常静音**。

### 3. MASTER 通道直连泄漏 (Root Cause)
- 部分背景音乐、环境氛围音或系统音效资产并未分配到 `Music` 或 `SFX` 子声音类，而是直接路由到了最顶层的 `MASTER` 声音类。
- 因此，无论把子通道关闭得多么彻底，原版声音依然会顺着最顶层 `MASTER` 通道从扬声器传出，与外部自定义音源混杂在一起。

---

## 🛠️ 后续 BGM 替换模组的技术路线图

### 方案 A：拦截运行时 Master Bus 路由
- 不在子通道，而是在最顶层 `MASTER` 声音类（`USoundClass`）或默认混音（`DefaultBaseSoundMix`）层级直接拦截路由本身或控制音量。
- 缺点：可能导致游戏全部声音关闭，需要与自定义声音做精细分离。

### 方案 B：IoStore 资产级替换（强烈推荐）
- 不采用运行时内存挂钩，而是使用虚幻模组工具（FModel、UnrealPak、Repak 等）解析虚幻引擎 5 的 IoStore 包（`Hans\Content\Paks\Hans-Windows.pak` / `.ucas`）内部的实际 BGM 资产（`MetaSoundSource /Game/HANS/SFX/Music/Music.Music`）。
- 在该资产路径下以相同的资产结构打包空白静音音频或待替换音乐文件，并作为模组 PAK 注入到 `Hans/Content/Paks/~mods` 目录。
- 优点：无需触碰引擎代码或音量总线，原版声音引擎会将自定义音源识别为自身原生 BGM，100% 无瑕疵播放。
