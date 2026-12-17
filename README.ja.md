[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> この文書は韓国語 README の翻訳です。リンク先のドキュメントは韓国語で書かれています。

<div align="center">

# 🎮 HANS UE4SS Mod Collection

**Steam のインディー精密プラットフォーマーゲーム [HANS](https://store.steampowered.com/app/2616420/HANS/) 向けの高性能 UE4SS Lua MOD パッケージ**

[![Game](https://img.shields.io/badge/Game-HANS%20(Steam)-1b2838?style=for-the-badge&logo=steam&logoColor=white)](https://store.steampowered.com/app/2616420/HANS/)
[![AppID](https://img.shields.io/badge/AppID-2616420-blue?style=for-the-badge&logo=steam)](https://steamdb.info/app/2616420/)
[![Engine](https://img.shields.io/badge/Engine-Unreal%20Engine-313131?style=for-the-badge&logo=unrealengine&logoColor=white)](https://www.unrealengine.com/)
[![Modloader](https://img.shields.io/badge/Modloader-UE4SS%20v3.0+-orange?style=for-the-badge)](https://github.com/UE4SS-RE/RE-UE4SS)
[![Language](https://img.shields.io/badge/Script-Lua%205.4-000080?style=for-the-badge&logo=lua&logoColor=white)](https://www.lua.org/)

<br/>

[MOD 構成](#-mod-の詳細構成) • [クイックスタート](#-クイックスタートワンクリックのバッチスクリプト) • [技術アーキテクチャ](#-技術アーキテクチャ--動作原理) • [ディレクトリ構成](#-ディレクトリ構成) • [トラブルシューティング](#-トラブルシューティング--faq)

---

</div>

## 📖 概要（Overview）

このリポジトリは、極限の難易度で知られる物理ジャンプアクションゲーム **HANS** で、プレイヤーの利便性を最大限に高め、ゲーム自体のエンジンの不具合を修正し、すべてのコンテンツをすぐに楽しめるように開発された、**UE4SS（Unreal Engine 4/5 Scripting System）** ベースの Lua MOD 集です。

* 🕹️ **GravityMod:** マップ移動やリスポーン時にも解除されないリアルタイム重力コントローラー（無重力、月の重力、空中浮遊など）
* 🖥️ **WindowModeFix:** タイトルやメインメニューに入るとウィンドウモードが強制的にフルスクリーンへ初期化されるバグを、干渉せずに自動で修正するツール
* 🏆 **UnlockAllMod:** 全 45 種のスイカスキンと全 23 種の実績（実際の Steam 実績との連動を含む）を、リアルタイム／オフラインで解除するオールインワン解除ツール
* ⚡ **Hot-Sync デプロイ自動化:** NTFS Directory Junction を活用し、ファイルをコピーせずにコードの修正がゲームへ即座に反映される、ワンクリック管理スクリプトを提供

---

## 📦 MOD の詳細構成

### 1. 🌌 GravityMod（リアルタイム重力＆物理制御 MOD）
> **モジュールのパス:** [`GravityMod/`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/GravityMod) | **詳細ドキュメント:** [`GravityMod/README.md`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/GravityMod/README.md)

プレイヤーキャラクターの重力と運動エネルギーをリアルタイムで制御します。  
Unreal Engine の特性上、レベルが変わったりチェックポイントで復活したりすると `WorldSettings` アクターが再生成されて重力が元に戻ってしまう現象を、**250ms の非同期ガーディアンループ（`LoopAsync`）** によって完全に防ぎます。

#### 🎮 操作ショートカットキー対応表
| ショートカットキー | テンキー | プリセット名 | 重力倍率 | GravityZ の値 | 動作と物理メカニズム |
| :---: | :---: | :--- | :---: | :---: | :--- |
| **`F1`** | **`Num 1`** | **元の状態（Original）** | `1.0x` | `-980.0` | バックアップしておいたバニラのゲームのグローバル重力と物理状態に 100% 復元 |
| **`F2`** | **`Num 2`** | **低重力（Low）** | `0.25x` | `-245.0` | 緩やかな落下速度と長い滞空時間を提供（ジャンプの難易度を緩和） |
| **`F3`** | **`Num 3`** | **月の重力（Moon）** | `0.08x` | `-78.4` | 月面レベルの超低重力で長距離ジャンプ区間を攻略 |
| **`F4`** | **`Num 4`** | **完全無重力（Zero）** | `0.0x` | `0.0` | 垂直落下速度を即座に `0` にリセットし、空中で完全に静止 |
| **`F5`** | **`Num 5`** | **空中浮遊（Floating）** | `0.05x` | `-49.0` | 上向きに `750` の上昇インパルスを与えた後、滑らかに滑空 |
| **`↑`** | - | **上昇推進（Thrust）** | - | - | 無重力（0.0x）または超低重力（0.1x 以下）の状態で上向きに `400` の推進力を付与 |
| **`F6`** | - | **状態診断（Status）** | - | - | コンソールウィンドウに現在の重力、`GravityScale`、`Effective Gravity`、`JumpZVelocity` を出力 |

---

### 2. 🪟 WindowModeFix（ウィンドウモードが強制的にフルスクリーンになるバグの修正）
> **モジュールのパス:** [`WindowModeFix/`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/WindowModeFix) | **詳細ドキュメント:** [`WindowModeFix/README.md`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/WindowModeFix/README.md)

HANS の内蔵ブループリント（`WBP_MainMenuUI`）には、メインメニューに入るたびに現在の解像度の後ろへ強制的に `f` を付け加えてフルスクリーンを適用してしまう不具合があります。  
この MOD は、Kismet String 変換関数と設定適用関数の呼び出し間隔を検知する **タイミングマーカーウィンドウ（0.5 秒）** によるフック手法で、バグの呼び出しだけを精密に横取りし、プレイヤーが保存した実際のウィンドウモード（`Settings.ini`）に即座に置き換えます。

* **動作方式:** キー操作は不要で、バックグラウンドで 100% 全自動・無干渉で動作します。
* **設定を完全に保持:** オプションメニューで設定したウィンドウモード（`w`）、ボーダーレスウィンドウモード（`wf`）が恒久的に維持されます。

---

### 3. 🏆 UnlockAllMod（全スキン＆実績の全自動解除ツール）
> **モジュールのパス:** [`UnlockAllMod/`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/UnlockAllMod) | **詳細ドキュメント:** [`UnlockAllMod/README.md`](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/UnlockAllMod/README.md)

**キー入力なしで、ゲームが起動するとすぐに**、ゲーム内の隠された **全 45 種のスイカスキン** と **全 23 種の実績（実際の Steam 実績ポップアップのトリガーと連動）** が 100% 自動で解除されます。

* ⚡ **完全自動化＆スパム防止（Zero-Keypress & Anti-Spam）:** MOD の読み込みと同時にセーブファイルを先にパッチし、バックグラウンドのガーディアンループ（`LoopAsync`）がマネージャーアクターのスポーンを検知して 1 回だけ精密に自動解除した後、すぐにループを終了（`return true`）するため、**ログのスパムを 100% 防止** します。
* 🏆 **Steam 実績を 100% 保証:** ゲーム内での呼び出しに加え、ネイティブの Steamworks API（`steam_api64.dll`）ブリッジを通じて **実際の Steam 実績 22 種が即座に達成** されます。
* 🎮 **二重の安全装置（Dual Guarantee）:** ゲーム内ランタイムのアクター UFunction 呼び出しと、ディスク上の GVAS バイナリセーブファイル（`skinslot.sav`、`achslot.sav`）の直接パッチが同時に動作するため、メインメニューとゲーム内の両方で完全に適用されます。
* 🚀 **ワンクリック自動実行:** `2_게임실행.bat`（ゲーム起動）を実行すると、ゲームの起動直前に自動でセーブパッチが先に実行されます。
* 🕹️ **非常用の手動ショートカットキー（任意）:**
  * **`F7` / `Num 7`**: 全 45 種のスキンを手動で再解除
  * **`F8` / `Num 8`**: 全 23 種の実績を手動で再解除＆Steam 実績を再送信
  * **`F9` / `Num 9`**: スキン＋実績をオールインワンで手動ですべて再解除

---

## 🔬 技術アーキテクチャ & 動作原理

### 1. Unreal Engine の重力計算パイプライン
Unreal Engine の `CharacterMovementComponent` は、次のような階層構造でキャラクターの最終的な重力を算出します。

$$\text{Player Gravity} = \text{WorldSettings:GetGravityZ()} \times \text{CharacterMovement.GravityScale}$$

単に `WorldSettings.WorldGravityZ` プロパティだけを変更した場合、`bGlobalGravitySet` がオフになっているとエンジンが内部でプロジェクトのデフォルト値から再計算するため、値が元に戻ってしまう現象が発生します。

```mermaid
flowchart TD
    A[ユーザーのショートカットキー入力] --> B{初回実行かどうか}
    B -- No --> C[CaptureOriginalsOnce: バニラのパラメータをメモリにバックアップ]
    B -- Yes --> D[GlobalGravityZ を設定 & bGlobalGravitySet = true を有効化]
    C --> D
    D --> E[メインのゲームスレッドで ExecuteInGameThread により適用]
    
    subgraph "バックグラウンドガーディアン (LoopAsync 250ms)"
        F[250ms 周期でチェック] --> G{レベル遷移/復活による重力リセットを検知?}
        G -- Yes --> H[目標の重力値を再注入して復元]
        G -- No --> I[待機]
    end
```

### 2. ウィンドウモードのバグ修正のフックメカニズム
```mermaid
sequenceDiagram
    autonumber
    actor Player as ゲームエンジン (Main Menu)
    participant Kismet as KismetStringLibrary
    participant FixMod as WindowModeFix (Lua Hook)
    participant Settings as AutoSettings Manager
    participant File as Settings.ini

    Player->>Kismet: Conv_Vector2dToString(ViewportSize)
    Kismet-->>FixMod: [マーカー記録] タイムスタンプを更新 (0.5s の許容ウィンドウ開始)
    
    Player->>Settings: ApplySettingStatic(Key="r.setres", Value="1920x1080f")
    Settings-->>FixMod: [横取り] 引数パラメータを受信
    
    alt 0.5s 以内の呼び出し && "f" による強制フルスクリーンのパターン
        FixMod->>File: 保存されたユーザーの実際の解像度を読み込み (r.setres)
        File-->>FixMod: "1920x1080w" (ウィンドウモードの値)
        FixMod->>Settings: setting.Value を "1920x1080w" に置き換えて注入
        Note over Settings: ユーザーが指定したウィンドウモードで安全にレンダリングを維持
    else ユーザーが設定メニューで手動変更した場合
        FixMod->>Settings: 元のリクエストをそのままパススルー (Pass-through)
    end
```

### 3. 全スキンと実績の解除メカニズム
```mermaid
flowchart LR
    subgraph "UnlockAllMod の実行"
        Trigger[F7 / F8 / F9 またはゲーム開始時に自動]
    end

    subgraph "ゲーム内ランタイム (UE4SS)"
        Trigger --> SM[BP_SkinManager_C:UnlockASkin 0..44]
        Trigger --> AM[BP_AchievementManager_C:UnlockAchievement 0..22]
        AM --> Proxy[BP_Achievement_C をスポーン]
        Proxy --> Steam[Steamworks API: WriteAchievementProgress]
    end

    subgraph "セーブファイルパッチャー (GVAS バイナリエンジン)"
        Trigger --> PatchSkin[skinslot.sav: SavedSkins Map を注入]
        Trigger --> PatchAch[achslot.sav: Achievements Map を注入]
    end
```

---

## 🚀 クイックスタート（ワンクリックのバッチスクリプト）

面倒な手動コピーの手順なしに、番号順にダブルクリックするだけですぐに適用できます。

| 番号 | 実行ファイル | 説明 | 内部の実行メカニズム |
| :---: | :--- | :--- | :--- |
| **`1`** | **`1_모드연결_및_활성화.bat`** | **MOD の接続と有効化** | ゲームの UE4SS `Mods` フォルダに NTFS Junction を接続し、`mods.txt` に 3 つの MOD を自動登録 |
| **`2`** | **`2_게임실행.bat`** | **ゲームをすぐに起動** | セーブをパッチした後、ローカルのインストールファイル（`Hans.exe`）または Steam の URL プロトコル（`steam://rungameid/2616420`）で起動 |
| **`3`** | **`3_모드연결해제.bat`** | **MOD の安全な削除** | 元のプロジェクトファイルはそのまま保持し、ゲームフォルダ内のリンクと `mods.txt` の項目だけを安全に削除 |
| **`4`** | **`4_스킨_업적_즉시해금.bat`** | **スキン＆実績を即時解除** | 既存のセーブをバックアップした後、45 個のスキンと 23 個の実績を即座に注入（オフライン／ゲーム未起動の状態にも対応） |

> [!TIP]
> **Hot-Sync（コピー不要のリアルタイム開発）環境とは？**  
> このプロジェクトは、Windows ファイルシステムの **NTFS Directory Junction** リンクを作成します。  
> そのため、リポジトリの `.lua` ファイルを修正すると、ゲームフォルダへ再びコピーする必要はなく、ゲームの再起動（または UE4SS の MOD リロード）だけですぐに適用されます。

---

## 🛠️ 手動インストール方法（Manual Installation）

バッチファイルを使わずに手動でインストールしたい場合:

1. [UE4SS 公式リリース](https://github.com/UE4SS-RE/RE-UE4SS/releases) から UE4SS をダウンロードし、HANS の実行バイナリのディレクトリにインストールします。
   * インストール先: `<HANS のインストールパス>\Hans\Binaries\Win64\`
2. このリポジトリの `GravityMod`、`WindowModeFix`、`UnlockAllMod` フォルダを以下のパスにコピーします。
   * `<HANS のインストールパス>\Hans\Binaries\Win64\ue4ss\Mods\`
3. `<HANS のインストールパス>\Hans\Binaries\Win64\ue4ss\Mods\mods.txt` ファイルを開き、次の行を追加します。
   ```ini
   GravityMod : 1
   WindowModeFix : 1
   UnlockAllMod : 1
   ```
4. ゲームを起動します。

---

## 📁 ディレクトリ構成

```text
hans-mods-test/
├── .gitignore                     # Git の除外項目の定義（ログ、キャッシュなど）
├── 1_모드연결_및_활성화.bat       # Junction リンクの作成と mods.txt への自動登録
├── 2_게임실행.bat                # HANS をワンクリックで起動するスクリプト
├── 3_모드연결해제.bat             # Junction リンクの解除と mods.txt の復元
├── 4_스킨_업적_즉시해금.bat       # セーブファイルで即時解除するワンクリックバッチファイル
├── config.ps1                    # ゲームのパス、MOD 一覧などスクリプト共通の設定（パスはここだけを修正）
├── setup_mod.ps1                 # MOD 接続を自動化する PowerShell のコアロジック
├── unlink_mod.ps1                # MOD 接続を解除する PowerShell のコアロジック
├── launch_game.ps1               # セーブをパッチした後にゲームを起動
├── unlock_all.ps1                # スキン＆実績のセーブバイナリをパッチする PowerShell スクリプト
├── README.md                     # プロジェクトのメインドキュメント（この文書）
│
├── docs/                         # 技術分析と研究のドキュメント
│   └── AUDIO_RESEARCH.md         # オーディオパイプラインの分析と MASTER バス直結リークの研究記録
│
├── GravityMod/                   # [モジュール 1] リアルタイム重力コントローラー
│   ├── enabled.txt               # MOD の有効化フラグ
│   ├── README.md                 # GravityMod の技術詳細ドキュメント
│   └── scripts/
│       └── main.lua              # 重力操作とガーディアンループの実装
│
├── WindowModeFix/                # [モジュール 2] ウィンドウモードのバグ修正
│   ├── enabled.txt               # MOD の有効化フラグ
│   ├── README.md                 # WindowModeFix の技術詳細ドキュメント
│   └── scripts/
│       └── main.lua              # Kismet/AutoSettings フックの実装
│
└── UnlockAllMod/                 # [モジュール 3] 全スキン＆実績の解除ツール
    ├── enabled.txt               # MOD の有効化フラグ
    ├── README.md                 # UnlockAllMod の技術詳細ドキュメント
    ├── unlock_steam_achievements.py  # steam_api64.dll で Steam 実績を直接達成（独自の GAME_DIR 定数を使用）
    └── scripts/
        └── main.lua              # ランタイムの UFunction 呼び出しとリアルタイムパッチのロジック
```

---

## 📋 システム要件と基本環境

* **OS:** Windows 10 / 11（64-bit）
* **対象ゲーム:** [HANS (Steam)](https://store.steampowered.com/app/2616420/HANS/)（AppID: `2616420`）
* **必須ツール:** UE4SS（Unreal Engine 4/5 Scripting System、v3.0 以上を推奨）
* **既定のインストールパス:** `H:\steam\steamapps\common\HANS\Hans\Binaries\Win64\ue4ss\Mods`
* **設定ファイルの場所:** `%LOCALAPPDATA%\Hans\Saved\Config\Windows\Settings.ini`
* **セーブファイルの場所:** `%LOCALAPPDATA%\Hans\Saved\SaveGames\`（`skinslot.sav`、`achslot.sav`）

---

## ❓ トラブルシューティング & FAQ

**Q1. ショートカットキーを押しても重力が変わらない、または反応がありません。**
- UE4SS のコンソールウィンドウが正常に表示されているか確認してください。
- `ue4ss/mods.txt` ファイルに `GravityMod : 1` が記載されているか確認してください。
- ゲームのメインメニューではなく、ゲーム内のマップにキャラクターが完全にスポーンした状態でキーを入力しないと、物理コンポーネントがバインドされません。

**Q2. ウィンドウモードが相変わらずフルスクリーンに変わってしまいます。**
- `%LOCALAPPDATA%\Hans\Saved\Config\Windows\Settings.ini` ファイルが読み取り専用に設定されていないか確認してください。
- `Settings.ini` 内の `r.setres` 項目に正常な解像度（例: `1920x1080w`）が入力されているか確認してください。

**Q3. スキンがメインメニューですぐに表示されません。**
- `4_스킨_업적_즉시해금.bat` を実行した後にゲームを再起動するか、ゲーム内で `F7` を押してください。
- `%LOCALAPPDATA%\Hans\Saved\SaveGames\skinslot.sav` が正常にパッチされたか確認してください。

**Q4. Steam 実績がすぐに達成されません。**
- Steam クライアントにログインした状態でゲームを実行している必要があります。
- ゲーム内で `F8` キーを押すと、`BP_AchievementManager_C` を通じて Steamworks に即座に実績達成の信号が送信されます。

**Q5. MOD を完全に削除してバニラの状態に戻したいです。**
- `3_모드연결해제.bat` を実行すると、ゲームフォルダのリンクと `mods.txt` の設定がきれいに元の状態へ復元されます。

---

## 📚 追加の研究と技術ドキュメント（Documentation）

* 🎵 [**HANS オーディオパイプライン分析 & BGM モディング研究記録**](file:///h:/ue4ss%20mod%20test/hans%20mods%20test/docs/AUDIO_RESEARCH.md)（`docs/AUDIO_RESEARCH.md`）: ゲーム内のサウンドクラス階層構造と、MASTER バス直結リーク（Bypass）現象の分析レポート
