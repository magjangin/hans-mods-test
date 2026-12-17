[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> 本文是韩文 README 的翻译。链接的文档均为韩文。

<div align="center">

# 🎮 HANS UE4SS Mod Collection

**面向 Steam 独立精确平台跳跃游戏 [HANS](https://store.steampowered.com/app/2616420/HANS/) 的高性能 UE4SS Lua 模组包**

[![Game](https://img.shields.io/badge/Game-HANS%20(Steam)-1b2838?style=for-the-badge&logo=steam&logoColor=white)](https://store.steampowered.com/app/2616420/HANS/)
[![AppID](https://img.shields.io/badge/AppID-2616420-blue?style=for-the-badge&logo=steam)](https://steamdb.info/app/2616420/)
[![Engine](https://img.shields.io/badge/Engine-Unreal%20Engine-313131?style=for-the-badge&logo=unrealengine&logoColor=white)](https://www.unrealengine.com/)
[![Modloader](https://img.shields.io/badge/Modloader-UE4SS%20v3.0+-orange?style=for-the-badge)](https://github.com/UE4SS-RE/RE-UE4SS)
[![Language](https://img.shields.io/badge/Script-Lua%205.4-000080?style=for-the-badge&logo=lua&logoColor=white)](https://www.lua.org/)

<br/>

[模组构成](#-模组详细构成) • [快速开始](#-快速开始一键批处理脚本) • [技术架构](#-技术架构--工作原理) • [目录结构](#-目录结构) • [故障排除](#-故障排除--faq)

---

</div>

## 📖 概述（Overview）

本仓库是基于 **UE4SS（Unreal Engine 4/5 Scripting System）** 的 Lua 模组合集，面向以极高难度著称的物理跳跃动作游戏 **HANS**，旨在最大限度提升玩家的便利性、修正游戏自身的引擎缺陷，并让玩家能够立即体验全部内容。

* 🕹️ **GravityMod：** 在切换地图和重生时也不会失效的实时重力控制器（无重力、月球重力、空中悬浮等）
* 🖥️ **WindowModeFix：** 无干扰地自动修正进入标题画面和主菜单时窗口模式被强制重置为全屏的 bug
* 🏆 **UnlockAllMod：** 支持实时／离线的一体化解锁工具，可解锁全部 45 种西瓜皮肤和全部 23 项成就（包括与真实 Steam 成就联动）
* ⚡ **Hot-Sync 部署自动化：** 提供一键管理脚本，利用 NTFS Directory Junction，无需复制文件即可让代码修改立即反映到游戏中

---

## 📦 模组详细构成

### 1. 🌌 GravityMod（实时重力与物理控制模组）
> **模块路径：** [`GravityMod/`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/GravityMod) | **详细文档：** [`GravityMod/README.md`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/GravityMod/README.md)

实时控制玩家角色的重力和动能。  
由于 Unreal Engine 的特性，切换关卡或在检查点复活时 `WorldSettings` Actor 会被重新生成，导致重力恢复原值；本模组通过 **250ms 异步守护循环（`LoopAsync`）** 完全防止这一现象。

#### 🎮 操作快捷键映射表
| 快捷键 | 小键盘 | 预设名称 | 重力倍率 | GravityZ 数值 | 动作与物理机制 |
| :---: | :---: | :--- | :---: | :---: | :--- |
| **`F1`** | **`Num 1`** | **原始状态（Original）** | `1.0x` | `-980.0` | 100% 恢复到事先备份的原版游戏全局重力和物理状态 |
| **`F2`** | **`Num 2`** | **低重力（Low）** | `0.25x` | `-245.0` | 下落速度更平缓、滞空时间更长（降低跳跃难度） |
| **`F3`** | **`Num 3`** | **月球重力（Moon）** | `0.08x` | `-78.4` | 达到月球表面水平的超低重力，用于攻克远距离跳跃区段 |
| **`F4`** | **`Num 4`** | **完全无重力（Zero）** | `0.0x` | `0.0` | 立即将垂直下落速度重置为 `0`，在空中完全静止 |
| **`F5`** | **`Num 5`** | **空中悬浮（Floating）** | `0.05x` | `-49.0` | 施加 `750` 的向上冲量后平滑滑翔 |
| **`↑`** | - | **上升推进（Thrust）** | - | - | 在无重力（0.0x）或超低重力（0.1x 及以下）状态下施加 `400` 的向上推力 |
| **`F6`** | - | **状态诊断（Status）** | - | - | 在控制台窗口输出当前重力、`GravityScale`、`Effective Gravity`、`JumpZVelocity` |

---

### 2. 🪟 WindowModeFix（修复窗口模式被强制切换为全屏的 bug）
> **模块路径：** [`WindowModeFix/`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/WindowModeFix) | **详细文档：** [`WindowModeFix/README.md`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/WindowModeFix/README.md)

HANS 内置的蓝图（`WBP_MainMenuUI`）存在一个缺陷：每次进入主菜单时，都会在当前分辨率后强制追加 `f`，从而强制应用全屏。  
本模组采用 **时间标记窗口（0.5 秒）** Hook 技术，检测 Kismet String 转换函数与设置应用函数之间的调用间隔，只精确拦截有 bug 的调用，并立即替换为玩家保存的实际窗口模式（`Settings.ini`）。

* **工作方式：** 无需任何按键操作，在后台 100% 全自动、无干扰地运行。
* **设置完整保留：** 在选项菜单中设置的窗口模式（`w`）、无边框窗口模式（`wf`）会被永久保持。

---

### 3. 🏆 UnlockAllMod（全部皮肤与成就全自动解锁工具）
> **模块路径：** [`UnlockAllMod/`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/UnlockAllMod) | **详细文档：** [`UnlockAllMod/README.md`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/UnlockAllMod/README.md)

**无需任何按键，游戏一启动**，游戏内隐藏的 **全部 45 种西瓜皮肤** 和 **全部 23 项成就（联动触发真实的 Steam 成就弹窗）** 就会 100% 自动解锁。

* ⚡ **完全自动化与防刷屏（Zero-Keypress & Anti-Spam）：** 模组加载后立即预先修补存档文件，后台守护循环（`LoopAsync`）检测到管理器 Actor 生成后，精确执行 1 次自动解锁，随后立即结束循环（`return true`），因此 **100% 防止日志刷屏**。
* 🏆 **100% 保证 Steam 成就：** 除游戏内调用外，还通过原生 Steamworks API（`steam_api64.dll`）桥接，**立即达成 22 项真实的 Steam 成就**。
* 🎮 **双重保险（Dual Guarantee）：** 游戏内运行时 Actor 的 UFunction 调用与磁盘上 GVAS 二进制存档文件（`skinslot.sav`、`achslot.sav`）的直接修补同时进行，在主菜单和游戏内都能完整生效。
* 🚀 **一键自动运行：** 运行 `2_게임실행.bat`（启动游戏）后，会在游戏启动前自动先执行存档修补。
* 🕹️ **应急手动快捷键（可选）：**
  * **`F7` / `Num 7`**：手动重新解锁全部 45 种皮肤
  * **`F8` / `Num 8`**：手动重新解锁全部 23 项成就并重新发送 Steam 成就
  * **`F9` / `Num 9`**：一体化手动重新解锁全部皮肤 + 成就

---

## 🔬 技术架构 & 工作原理

### 1. Unreal Engine 重力计算流水线
Unreal Engine 的 `CharacterMovementComponent` 按以下层级结构计算角色的最终重力：

$$\text{Player Gravity} = \text{WorldSettings:GetGravityZ()} \times \text{CharacterMovement.GravityScale}$$

如果只修改 `WorldSettings.WorldGravityZ` 属性，在 `bGlobalGravitySet` 关闭的情况下，引擎会在内部按项目默认值重新计算，导致数值失效。

```mermaid
flowchart TD
    A[用户快捷键输入] --> B{是否首次执行}
    B -- No --> C[CaptureOriginalsOnce: 将原版参数备份到内存]
    B -- Yes --> D[设置 GlobalGravityZ & 启用 bGlobalGravitySet = true]
    C --> D
    D --> E[通过 ExecuteInGameThread 在游戏主线程中应用]
    
    subgraph "后台守护 (LoopAsync 250ms)"
        F[每 250ms 检查一次] --> G{检测到因关卡切换/复活导致的重力重置?}
        G -- Yes --> H[重新注入并恢复目标重力值]
        G -- No --> I[等待]
    end
```

### 2. 窗口模式 bug 修复的 Hook 机制
```mermaid
sequenceDiagram
    autonumber
    actor Player as 游戏引擎 (Main Menu)
    participant Kismet as KismetStringLibrary
    participant FixMod as WindowModeFix (Lua Hook)
    participant Settings as AutoSettings Manager
    participant File as Settings.ini

    Player->>Kismet: Conv_Vector2dToString(ViewportSize)
    Kismet-->>FixMod: [记录标记] 更新时间戳 (开始 0.5s 容许窗口)
    
    Player->>Settings: ApplySettingStatic(Key="r.setres", Value="1920x1080f")
    Settings-->>FixMod: [拦截] 接收参数
    
    alt 0.5s 内的调用 && "f" 强制全屏模式
        FixMod->>File: 读取已保存的用户实际分辨率 (r.setres)
        File-->>FixMod: "1920x1080w" (窗口模式值)
        FixMod->>Settings: 将 setting.Value 替换注入为 "1920x1080w"
        Note over Settings: 安全地保持用户指定的窗口模式进行渲染
    else 用户在设置菜单中手动更改的情况
        FixMod->>Settings: 原样透传原始请求 (Pass-through)
    end
```

### 3. 全部皮肤与成就的解锁机制
```mermaid
flowchart LR
    subgraph "UnlockAllMod 执行"
        Trigger[F7 / F8 / F9 或游戏启动时自动]
    end

    subgraph "游戏内运行时 (UE4SS)"
        Trigger --> SM[BP_SkinManager_C:UnlockASkin 0..44]
        Trigger --> AM[BP_AchievementManager_C:UnlockAchievement 0..22]
        AM --> Proxy[生成 BP_Achievement_C]
        Proxy --> Steam[Steamworks API: WriteAchievementProgress]
    end

    subgraph "存档文件修补器 (GVAS 二进制引擎)"
        Trigger --> PatchSkin[skinslot.sav: 注入 SavedSkins Map]
        Trigger --> PatchAch[achslot.sav: 注入 Achievements Map]
    end
```

---

## 🚀 快速开始（一键批处理脚本）

无需繁琐的手动复制，按编号顺序双击即可立即应用：

| 编号 | 执行文件 | 说明 | 内部执行机制 |
| :---: | :--- | :--- | :--- |
| **`1`** | **`1_모드연결_및_활성화.bat`** | **连接并启用模组** | 在游戏的 UE4SS `Mods` 文件夹中创建 NTFS Junction，并在 `mods.txt` 中自动注册 3 个模组 |
| **`2`** | **`2_게임실행.bat`** | **直接启动游戏** | 修补存档后，通过本地安装文件（`Hans.exe`）或 Steam URL 协议（`steam://rungameid/2616420`）启动 |
| **`3`** | **`3_모드연결해제.bat`** | **安全移除模组** | 原项目文件保持不变，只安全移除游戏文件夹中的链接和 `mods.txt` 中的条目 |
| **`4`** | **`4_스킨_업적_즉시해금.bat`** | **立即解锁皮肤与成就** | 备份现有存档后，立即注入 45 个皮肤和 23 项成就（支持离线／游戏未运行状态） |

> [!TIP]
> **什么是 Hot-Sync（免复制实时开发）环境？**  
> 本项目会创建 Windows 文件系统的 **NTFS Directory Junction** 链接。  
> 因此修改仓库中的 `.lua` 文件后，无需再复制到游戏文件夹，只需重启游戏（或重新加载 UE4SS 模组）即可立即生效。

---

## 🛠️ 手动安装方法（Manual Installation）

如果想不使用批处理文件手动安装：

1. 从 [UE4SS 官方发布页](https://github.com/UE4SS-RE/RE-UE4SS/releases) 下载 UE4SS，并安装到 HANS 可执行文件所在的目录。
   * 安装路径：`<HANS 安装路径>\Hans\Binaries\Win64\`
2. 将本仓库的 `GravityMod`、`WindowModeFix`、`UnlockAllMod` 文件夹复制到以下路径：
   * `<HANS 安装路径>\Hans\Binaries\Win64\ue4ss\Mods\`
3. 打开 `<HANS 安装路径>\Hans\Binaries\Win64\ue4ss\Mods\mods.txt` 文件，添加以下几行：
   ```ini
   GravityMod : 1
   WindowModeFix : 1
   UnlockAllMod : 1
   ```
4. 启动游戏。

---

## 📁 目录结构

```text
hans-mods-test/
├── .gitignore                     # 定义 Git 排除项（日志、缓存等）
├── 1_모드연결_및_활성화.bat       # 创建 Junction 链接并自动注册到 mods.txt
├── 2_게임실행.bat                # 一键启动 HANS 游戏的脚本
├── 3_모드연결해제.bat             # 解除 Junction 链接并恢复 mods.txt
├── 4_스킨_업적_즉시해금.bat       # 通过存档文件立即解锁的一键批处理文件
├── config.ps1                    # 游戏路径、模组列表等脚本公共设置（路径只需在此修改）
├── setup_mod.ps1                 # 自动连接模组的 PowerShell 核心逻辑
├── unlink_mod.ps1                # 解除模组连接的 PowerShell 核心逻辑
├── launch_game.ps1               # 修补存档后启动游戏
├── unlock_all.ps1                # 修补皮肤与成就存档二进制的 PowerShell 脚本
├── README.md                     # 项目主文档（本文档）
│
├── docs/                         # 技术分析与研究文档
│   └── AUDIO_RESEARCH.md         # 音频流水线分析及 MASTER 总线直连泄漏研究记录
│
├── GravityMod/                   # [模块 1] 实时重力控制器
│   ├── enabled.txt               # 模组启用标志
│   ├── README.md                 # GravityMod 技术详细文档
│   └── scripts/
│       └── main.lua              # 重力操作与守护循环的实现
│
├── WindowModeFix/                # [模块 2] 窗口模式 bug 修复
│   ├── enabled.txt               # 模组启用标志
│   ├── README.md                 # WindowModeFix 技术详细文档
│   └── scripts/
│       └── main.lua              # Kismet/AutoSettings Hook 的实现
│
└── UnlockAllMod/                 # [模块 3] 全部皮肤与成就解锁工具
    ├── enabled.txt               # 模组启用标志
    ├── README.md                 # UnlockAllMod 技术详细文档
    ├── unlock_steam_achievements.py  # 通过 steam_api64.dll 直接达成 Steam 成就（使用自身的 GAME_DIR 常量）
    └── scripts/
        └── main.lua              # 运行时 UFunction 调用与实时修补逻辑
```

---

## 📋 系统要求与基本环境

* **操作系统：** Windows 10 / 11（64-bit）
* **目标游戏：** [HANS (Steam)](https://store.steampowered.com/app/2616420/HANS/)（AppID：`2616420`）
* **必需工具：** UE4SS（Unreal Engine 4/5 Scripting System，推荐 v3.0 及以上）
* **默认安装路径：** `H:\steam\steamapps\common\HANS\Hans\Binaries\Win64\ue4ss\Mods`
* **设置文件位置：** `%LOCALAPPDATA%\Hans\Saved\Config\Windows\Settings.ini`
* **存档文件位置：** `%LOCALAPPDATA%\Hans\Saved\SaveGames\`（`skinslot.sav`、`achslot.sav`）

---

## ❓ 故障排除 & FAQ

**Q1. 按下快捷键后重力没有变化，或者没有任何反应。**
- 请确认 UE4SS 控制台窗口能正常弹出。
- 请确认 `ue4ss/mods.txt` 文件中写有 `GravityMod : 1`。
- 必须在角色已在游戏内地图中完全生成（而不是在游戏主菜单）的状态下按键，物理组件才会被绑定。

**Q2. 窗口模式仍然会变成全屏。**
- 请确认 `%LOCALAPPDATA%\Hans\Saved\Config\Windows\Settings.ini` 文件没有被设为只读。
- 请确认 `Settings.ini` 中的 `r.setres` 项填写了正常的分辨率（例如 `1920x1080w`）。

**Q3. 主菜单中没有立即显示皮肤。**
- 运行 `4_스킨_업적_즉시해금.bat` 后重新启动游戏，或在游戏内按 `F7`。
- 请确认 `%LOCALAPPDATA%\Hans\Saved\SaveGames\skinslot.sav` 已被正确修补。

**Q4. Steam 成就没有立即达成。**
- 必须在 Steam 客户端已登录的状态下运行游戏。
- 在游戏内按 `F8` 键，会通过 `BP_AchievementManager_C` 立即向 Steamworks 发送成就达成信号。

**Q5. 想完全移除模组，恢复到原版状态。**
- 运行 `3_모드연결해제.bat` 后，游戏文件夹中的链接和 `mods.txt` 设置会被干净地恢复原状。

---

## 📚 更多研究与技术文档（Documentation）

* 🎵 [**HANS 音频流水线分析 & BGM 模组制作研究记录**](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/docs/AUDIO_RESEARCH.md)（`docs/AUDIO_RESEARCH.md`）：关于游戏内声音类层级结构以及 MASTER 总线直连泄漏（Bypass）现象的分析报告
