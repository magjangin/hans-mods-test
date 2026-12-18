[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> 本文档为韩语原版的翻译。

# GravityMod for HANS (UE4SS)

专为 Steam 独立平台跳跃游戏 **HANS** 打造的实时重力与角色物理参数控制模组。  
基于 UE4SS (Unreal Engine 4/5 Scripting System) Lua API 运行。

---

## 🔬 技术架构与内部原理

### 1. 虚幻引擎物理流水线分析
在虚幻引擎的角色移动组件（`UCharacterMovementComponent`）中，角色每帧实际感受到的重力加速度按如下公式计算：

$$\text{Effective Gravity Z} = \text{WorldSettings:GetGravityZ()} \times \text{CharacterMovement.GravityScale}$$

通常开发模组时往往只单独修改 `WorldSettings.WorldGravityZ` 字段，但在 UE4 的 `AWorldSettings::GetGravityZ()` 内部逻辑中，只要 `bGlobalGravitySet` 标志未启用，引擎就会用项目默认重力值（`DefaultGravityZ`）重新计算（Re-derive）并覆盖，导致修改无法持久保持。

为解决该问题，本模组按以下方式操作引擎核心参数：
1. 游戏启动时，通过 `CaptureOriginalsOnce()` 在内存中一次性完整备份原版物理参数（`OriginalWorldGravityZ`、`OriginalGlobalGravityZ`、`OriginalGravityScale`）。
2. 修改重力时，将 `WorldSettings.GlobalGravityZ` 设为目标值，并启用 `WorldSettings.bGlobalGravitySet = true`。
3. 保留角色移动组件各自的 `GravityScale`，以免破坏游戏原有的手感设计（跳跃/下落阻尼等）。

### 2. 异步守护循环 (`LoopAsync` Guardian Loop)
在游戏推进过程中，每当切换关卡（Level Streaming 或 Seamless/Non-Seamless Travel）或玩家在检查点重生时，虚幻引擎都会生成新的 `WorldSettings` Actor 并将重力重置为默认值（`-980.0`）。

为防止该情况，模组会运行 `LoopAsync(250ms)` 异步后台任务：
- 以 250ms 为周期检测 `WorldSettings.bGlobalGravitySet` 与 `GlobalGravityZ` 的漂移（Drift）。
- 若发现数值被重置为引擎默认值，则调用 `ExecuteInGameThread()` 在确保主游戏线程安全的前提下立即重新应用用户设定的重力。

---

## 🎮 快捷键与模组预设详情

| 快捷键 | 小键盘 | 预设名称 | 重力倍率 | 计算后的 GravityZ | 行为与物理特性 |
| :---: | :---: | :--- | :---: | :---: | :--- |
| **`F1`** | **`Num 1`** | **原始状态 (Original)** | `1.0x` | `-980.0` | 完全恢复已备份的原版游戏基础物理与全局重力状态 |
| **`F2`** | **`Num 2`** | **低重力 (Low)** | `0.25x` | `-245.0` | 提供平缓的下落速度与更长的滞空时间 |
| **`F3`** | **`Num 3`** | **月球重力 (Moon)** | `0.08x` | `-78.4` | 月球表面级的超低重力，便于突破高难度跳跃路段 |
| **`F4`** | **`Num 4`** | **完全无重力 (Zero)** | `0.0x` | `0.0` | 通过 `LaunchCharacter(Z=0)` 立即抵消垂直下落速度，实现完全空中悬停 |
| **`F5`** | **`Num 5`** | **空中漂浮 (Floating)** | `0.05x` | `-49.0` | 施加一次 `LaunchCharacter(Z=750)` 向上冲量后缓慢下降漂浮 |
| **`↑`** | - | **向上推进 (Thrust)** | - | - | 在无重力（0.0x）或超低重力（0.1x 以下）状态下提供 `400` 的向上推力 |
| **`F6`** | - | **状态诊断 (Status)** | - | - | 在控制台窗口输出当前重力、`GravityScale`、`Effective Gravity`、`JumpZVelocity` |

---

## 📂 文件结构

```text
GravityMod/
├── enabled.txt          # UE4SS 模组启用标志文件
├── README.md            # 本模块说明文档
└── scripts/
    └── main.lua         # Lua 源代码
```

---

## ⚙️ 自定义指南

若想调整重力倍率或推力，可用文本编辑器打开 `GravityMod/scripts/main.lua` 文件并修改以下部分：

```lua
-- F2 倍率修改示例（默认 0.25 -> 改为更轻的 0.15）
RegisterKeyBind(Key.F2, function() ApplyGravity(0.15, "自定义低重力 (Custom 0.15x)") end)

-- 修改 F5 上升冲量强度（默认 Z=750 -> 1000）
player:LaunchCharacter({X = 0, Y = 0, Z = 1000}, false, true)
```
