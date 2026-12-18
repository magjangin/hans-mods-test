[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> 本文档为韩语原版的翻译。

# WindowModeFix for HANS (UE4SS)

专为 Steam 独立平台跳跃游戏 **HANS** 修复引擎/蓝图 Bug 的修复模组——解决进入主菜单时窗口模式被强制重置为全屏的问题。  
基于 UE4SS (Unreal Engine 4/5 Scripting System) 的零干扰（Zero-Interference）挂钩方式运行。

---

## 🐛 游戏原版 Bug 原因分析

### 1. 设置保存流水线
* HANS 使用虚幻引擎插件 **AutoSettings** 来管理视频与游戏设置。
* 用户在选项菜单中选择窗口模式时，配置文件会按如下格式保存：
  * **保存位置：** `%LOCALAPPDATA%\Hans\Saved\Config\Windows\Settings.ini`
  * **保存格式：** `r.setres=<宽>x<高><模式标志>`
    * `w`：普通窗口模式 (Windowed) — 例：`1920x1080w`
    * `wf`：无边框全屏窗口模式 (Borderless Fullscreen) — 例：`1920x1080wf`
    * `f`：独占全屏 (Exclusive Fullscreen) — 例：`1920x1080f`

### 2. Bug 触发时机
* 当游戏标题界面或主菜单 UI（`WBP_MainMenuUI`）加载时，蓝图内部会读取当前视口尺寸并强行在末尾拼接字符串 **`"f"`** 作为后缀。
* 随后调用 `AutoSettings.SettingsManager:ApplySettingStatic` 函数，无条件覆盖为全屏（`r.setres=1920x1080f`）。
* 因此，即便用户保存了窗口模式，每次进入标题界面或返回主菜单时都会被迫切回全屏。

---

## 🛠️ 解决方案机制（时间标记窗口挂钩）

当用户在游戏内选项菜单正常更改分辨率或画面模式时，模组不能介入；仅当**主菜单因 Bug 强制调用时才选择性介入**。

```mermaid
sequenceDiagram
    autonumber
    actor Player as 玩家 / 游戏循环
    participant Kismet as KismetStringLibrary
    participant FixMod as WindowModeFix (Lua)
    participant SettingsMgr as AutoSettings.SettingsManager
    participant Disk as Settings.ini

    Note over Player,SettingsMgr: [进入主菜单时触发 Bug 的时机]
    Player->>Kismet: Conv_Vector2dToString(ViewportSize)
    Kismet-->>FixMod: Hook 触发：记录时间戳（激活 0.5s 标记）
    
    Player->>SettingsMgr: ApplySettingStatic(Key="r.setres", Value="1920x1080f")
    SettingsMgr-->>FixMod: Hook 触发：拦截传入参数
    
    alt 0.5 秒内调用 && 匹配 "f" 强制全屏模式
        FixMod->>Disk: 读取实际用户设置值 (ReadSavedSetRes)
        Disk-->>FixMod: 返回 "1920x1080w"
        FixMod->>SettingsMgr: 将 setting.Value 替换注入为 "1920x1080w"！
        Note right of SettingsMgr: 保持以正常窗口模式进行引擎渲染
    else 用户在选项菜单中亲自更改
        FixMod->>SettingsMgr: 原值直接放行 (Pass-through)
    end
```

1. **标记检测（`Conv_Vector2dToString`）**：
   - `WBP_MainMenuUI` 在强制全屏调用之前，必然先经过将视口向量转为字符串的函数 `/Script/Engine.KismetStringLibrary:Conv_Vector2dToString`。
   - 模组挂钩该函数，标记调用时刻的 `os.clock()` 时间戳。
2. **条件过滤（`ApplySettingStatic`）**：
   - 调用 `/Script/AutoSettings.SettingsManager:ApplySettingStatic` 时，检查 `Key` 是否为 `r.setres` 且 `Value` 是否符合强制全屏格式（`%d+x%d+f`）。
   - 同时判断是否是在上一标记时间戳的 `0.5秒 (MarkerWindowSec)` 内发起的调用。
3. **注入用户设置值**：
   - 若两个条件同时满足，则解析 `Settings.ini` 读取玩家原设的画面模式（如 `1920x1080w`），动态替换传给引擎的参数值。
   - 从而完整保留用户设定的窗口模式。

---

## 📂 文件结构

```text
WindowModeFix/
├── enabled.txt          # UE4SS 模组启用标志文件
├── README.md            # 本模块说明文档
└── scripts/
    └── main.lua         # 挂钩与设置替换逻辑
```

---

## 💡 特点

* **完全零干扰后台运行：** 无需用户额外按下任何快捷键。
* **极低开销：** 仅以事件挂钩方式工作，几乎不消耗 CPU 资源。
* **选项菜单兼容：** 在选项菜单更改窗口模式时会正常写入 `Settings.ini`，并从此时起立即保持新的窗口模式。
