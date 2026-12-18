[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> 本文档为韩语原版的翻译。

# UnlockAllMod for HANS (UE4SS)

专为 Steam 独立平台跳跃游戏 **HANS** 打造的一体化解锁模组，可在**无需任何按键的情况下，于游戏启动时 100% 全自动立即解锁全部 45 种皮肤与全部 23 项成就（含 Steam 成就联动）**。  
基于 UE4SS (Unreal Engine 4/5 Scripting System) Lua API 与二进制存档引擎驱动。

---

## ⚡ 全自动解锁机制 (Zero-Keypress)

本模组**无需用户按下任何按键**，只要游戏启动，就会立即通过以下 3 阶段流水线自动完成全部皮肤与成就解锁：

1. **磁盘存档抢先自动注入：** 在模组加载瞬间立即按字节修补 `%LOCALAPPDATA%\Hans\Saved\SaveGames\` 下的 `skinslot.sav` 与 `achslot.sav`，一进入主菜单的皮肤选择界面即可看到全部皮肤已解锁。
2. **后台守护循环（`LoopAsync 1000ms`）：** 游戏关卡或主菜单加载、内存生成 `BP_SkinManager_C` 与 `BP_AchievementManager_C` Actor 的瞬间即被检测到，并精准自动调用 1 次 45 种皮肤及 23 项成就的解锁函数。
3. **直连 Steam 成就同步 & 防刷屏：** 皮肤/成就解锁完成后守护循环会自动结束（`return true`），**100% 杜绝日志刷屏与无效重复调用**，并通过原生 Steamworks 桥接**立即触发真实的 Steam 成就达成弹窗（Popup）**。

---

## 🔬 技术架构与工作原理

### 1. 虚幻引擎游戏内 UFunction 自动检测与调用
* **皮肤管理器（`ABP_SkinManager_C`）**：
  * 成员：`TMap<TEnumAsByte<E_Skins::Type>, bool> Skins`、`UBP_SaveSkins_C* SaveSkins`
  * 函数：`void UnlockASkin(TEnumAsByte<E_Skins::Type> UnlockedSkin);`
  * 共 45 种皮肤枚举：`E_Skins::Type::NewEnumerator0` (0) ~ `NewEnumerator44` (44)
  * 游戏内管理器 Actor 生成后，会从 0 到 44 依次自动调用 `sm:UnlockASkin(i)`，同步刷新游戏内渲染网格与存档状态。

* **成就管理器（`ABP_AchievementManager_C`）**：
  * 成员：`TMap<TEnumAsByte<EAchievements::Type>, bool> Achievements`、`UBP_SaveAchs_C* SaveAchs`
  * 函数：`void UnlockAchievement(TEnumAsByte<EAchievements::Type> Achievement);`
  * 共 23 项成就枚举：`EAchievements::Type::NewEnumerator0` (0) ~ `NewEnumerator22` (22)
  * 调用解锁时，游戏内蓝图会生成 `BP_Achievement_C` Actor，经由虚幻引擎的 `UWriteAchievementProgressCallbackProxy` 节点传递至 Steamworks API，从而**立即触发真实的 Steam 成就弹窗（Popup）**。

### 2. 直接修补 GVAS 二进制存档文件
* **皮肤存档：** `%LOCALAPPDATA%\Hans\Saved\SaveGames\skinslot.sav`
  * 用 45 个枚举（`E_Skins::NewEnumerator0` ~ `44`）和 `true`（`0x01`）标志覆盖 `MapProperty` 格式的 `SavedSkins` 数据块。
  * 保留存储在该映射之后的 `SelectedMesh`（当前装备的皮肤）等其他属性：通过旧标签的尺寸字段计算映射值的末尾位置，并将后续字节原样接回。
* **成就存档：** `%LOCALAPPDATA%\Hans\Saved\SaveGames\achslot.sav`
  * 用 23 个枚举（`EAchievements::NewEnumerator0` ~ `22`）和 `true`（`0x01`）标志覆盖 `MapProperty` 格式的 `Achievements` 数据块。

---

## 🎮 应急手动快捷键（可选）

默认全自动解锁，无需按键；如有需要也提供手动重新触发的快捷键：

| 快捷键 | 小键盘 | 功能 | 说明 |
| :---: | :---: | :--- | :--- |
| **`F7`** | **`Num 7`** | **手动解锁全部皮肤** | 立即手动重新解锁全部 45 种西瓜皮肤 |
| **`F8`** | **`Num 8`** | **手动解锁全部成就** | 手动重新解锁全部 23 项游戏成就并重新发送 Steam 成就 |
| **`F9`** | **`Num 9`** | **全套手动一键解锁** | 同时重新解锁 45 种皮肤 + 23 项成就 |

---

## 📂 文件结构

```text
UnlockAllMod/
├── enabled.txt          # UE4SS 模组启用标志
├── README.md            # 本模块说明文档
├── unlock_steam_achievements.py  # 直接达成 Steam 成就（模组按自身目录定位并执行）
└── scripts/
    └── main.lua         # Lua 运行时解锁及二进制修补器实现
```
