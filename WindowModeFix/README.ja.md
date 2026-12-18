[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> このドキュメントは韓国語版の翻訳です。

# WindowModeFix for HANS (UE4SS)

Steam のインディープラットフォーマーゲーム **HANS** において、メインメニュー進入時にウィンドウモードが強制的にフルスクリーンへ初期化されてしまうエンジン/Blueprint のバグを修正するフィックス Mod です。  
UE4SS (Unreal Engine 4/5 Scripting System) ベースの無干渉（Zero-Interference）フック方式で動作します。

---

## 🐛 ゲーム純正バグの原因分析

### 1. 設定保存パイプライン
* HANS はビデオおよびゲーム設定を管理するために Unreal Engine プラグインである **AutoSettings** を使用しています。
* ユーザーがオプションメニューでウィンドウモードを選択すると、設定ファイルに次のように保存されます:
  * **保存先:** `%LOCALAPPDATA%\Hans\Saved\Config\Windows\Settings.ini`
  * **保存形式:** `r.setres=<幅>x<高さ><モードフラグ>`
    * `w`: 通常ウィンドウモード (Windowed) — 例: `1920x1080w`
    * `wf`: ボーダーレスウィンドウモード (Borderless Fullscreen) — 例: `1920x1080wf`
    * `f`: 排他的フルスクリーン (Exclusive Fullscreen) — 例: `1920x1080f`

### 2. バグ発生タイミング
* ゲームのタイトル画面またはメインメニュー UI（`WBP_MainMenuUI`）がロードされる際、Blueprint 内部で現在のビューポートサイズを取得し、末尾に文字列 **`"f"`** を強制的に付与します。
* その後 `AutoSettings.SettingsManager:ApplySettingStatic` 関数を呼び出し、無条件でフルスクリーン（`r.setres=1920x1080f`）で上書きしてしまいます。
* これにより、ユーザーがウィンドウモードを保存していても、タイトル画面に入ったりメインメニューへ戻ったりするたびに必ずフルスクリーンへ戻されてしまう不便がありました。

---

## 🛠️ ソリューション機構（タイミングマーカーウィンドウフック）

ユーザーがゲーム内オプションメニューで解像度や画面モードを正常に変更する際には Mod が介入してはならず、**メインメニューがバグで強制呼び出しするときだけ選択的に介入**する必要があります。

```mermaid
sequenceDiagram
    autonumber
    actor Player as プレイヤー / ゲームループ
    participant Kismet as KismetStringLibrary
    participant FixMod as WindowModeFix (Lua)
    participant SettingsMgr as AutoSettings.SettingsManager
    participant Disk as Settings.ini

    Note over Player,SettingsMgr: [メインメニュー進入時のバグ誘発タイミング]
    Player->>Kismet: Conv_Vector2dToString(ViewportSize)
    Kismet-->>FixMod: Hook トリガー: タイムスタンプ記録 (0.5s マーカー有効化)
    
    Player->>SettingsMgr: ApplySettingStatic(Key="r.setres", Value="1920x1080f")
    SettingsMgr-->>FixMod: Hook トリガー: 渡された引数を横取り
    
    alt 0.5 秒以内の呼び出し && "f" 強制フルスクリーンパターン一致
        FixMod->>Disk: 実際のユーザー設定値を読み取り (ReadSavedSetRes)
        Disk-->>FixMod: "1920x1080w" を返却
        FixMod->>SettingsMgr: setting.Value を "1920x1080w" に差し替え注入！
        Note right of SettingsMgr: 正常なウィンドウモードでエンジン描画を維持
    else オプションメニューでユーザーが直接変更した場合
        FixMod->>SettingsMgr: 元の値をそのまま通過 (Pass-through)
    end
```

1. **マーカー検知 (`Conv_Vector2dToString`)**:
   - `WBP_MainMenuUI` は強制フルスクリーン呼び出しの直前に、ビューポートベクトルを文字列へ変換する関数 `/Script/Engine.KismetStringLibrary:Conv_Vector2dToString` を必ず経由します。
   - Mod はこの関数にフックを掛け、呼び出し時点の `os.clock()` タイムスタンプをマークします。
2. **条件付きフィルタリング (`ApplySettingStatic`)**:
   - `/Script/AutoSettings.SettingsManager:ApplySettingStatic` 呼び出し時、`Key` が `r.setres` で `Value` が強制フルスクリーン形式（`%d+x%d+f`）かを検査します。
   - 同時に、直前のマーカータイムスタンプから `0.5秒 (MarkerWindowSec)` 以内に呼び出されたかを判別します。
3. **ユーザー設定値の注入**:
   - 両条件を満たした場合、`Settings.ini` を解析してプレイヤーが指定していた元の画面モード（例: `1920x1080w`）を読み取り、エンジンへ渡される引数を動的に差し替えます。
   - これにより、ユーザーが設定したウィンドウモードがそのまま維持されます。

---

## 📂 ファイル構成

```text
WindowModeFix/
├── enabled.txt          # UE4SS Mod 有効化フラグファイル
├── README.md            # 本モジュール説明書
└── scripts/
    └── main.lua         # フックおよび設定置換ロジック
```

---

## 💡 特徴

* **完全無干渉のバックグラウンド動作:** ユーザーが追加で押すショートカットキーはありません。
* **低オーバーヘッド:** イベントフック方式のみで動作するため、CPU リソースをほとんど消費しません。
* **オプションメニュー互換性:** オプションメニューでウィンドウモードを変更すれば正常に `Settings.ini` に記録され、以降即座に新しいウィンドウモードが維持されます。
