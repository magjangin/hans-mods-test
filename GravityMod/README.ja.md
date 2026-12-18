[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> このドキュメントは韓国語版の翻訳です。

# GravityMod for HANS (UE4SS)

Steam のインディープラットフォーマーゲーム **HANS** 向けのリアルタイム重力・キャラクター物理パラメータ操作 Mod です。  
UE4SS (Unreal Engine 4/5 Scripting System) の Lua API をベースに動作します。

---

## 🔬 技術アーキテクチャと内部原理

### 1. Unreal Engine 物理パイプライン分析
Unreal Engine のキャラクタームーブメントコンポーネント（`UCharacterMovementComponent`）において、キャラクターが毎フレーム受ける実際の重力加速度は次のように計算されます:

$$\text{Effective Gravity Z} = \text{WorldSettings:GetGravityZ()} \times \text{CharacterMovement.GravityScale}$$

一般的な Mod 開発では `WorldSettings.WorldGravityZ` フィールドのみを単独で書き換えることが多いですが、UE4 の `AWorldSettings::GetGravityZ()` 内部ロジック上、`bGlobalGravitySet` フラグが無効になっているとプロジェクトのデフォルト重力値（`DefaultGravityZ`）で値が再評価（Re-derive）されて上書きされるため、変更が永続的に維持されない問題が発生します。

本 Mod はこれを克服するため、以下のようにエンジンコアパラメータを操作します:
1. ゲーム開始時に `CaptureOriginalsOnce()` を通じて純正状態の物理パラメータ（`OriginalWorldGravityZ`, `OriginalGlobalGravityZ`, `OriginalGravityScale`）をメモリへ 1 回バックアップします。
2. 重力変更時に `WorldSettings.GlobalGravityZ` を目標値へ設定し、`WorldSettings.bGlobalGravitySet = true` を有効化します。
3. キャラクタームーブメント個別の `GravityScale` は、ゲーム固有の設計（ジャンプ/落下減衰率など）を損なわないよう維持します。

### 2. 非同期ガーディアンループ (`LoopAsync` Guardian Loop)
ゲーム進行中にレベルが切り替わったり（Level Streaming または Seamless/Non-Seamless Travel）、プレイヤーがチェックポイントでリスポーンしたりすると、Unreal Engine は新しい `WorldSettings` アクターを生成して重力をデフォルト値（`-980.0`）に初期化します。

これを防ぐため、`LoopAsync(250ms)` 非同期バックグラウンドタスクを実行します:
- 250ms 周期で `WorldSettings.bGlobalGravitySet` および `GlobalGravityZ` のドリフト（Drift）を検知します。
- 値がエンジンデフォルト値に初期化されていた場合、`ExecuteInGameThread()` を呼び出してメインゲームスレッドの安全性を確保しつつ、ユーザーが設定した重力を即座に再適用します。

---

## 🎮 ショートカットキー & Mod プリセット詳細

| ショートカット | テンキー | プリセット名 | 重力倍率 | 計算済み GravityZ | 動作および物理特性 |
| :---: | :---: | :--- | :---: | :---: | :--- |
| **`F1`** | **`Num 1`** | **元の状態 (Original)** | `1.0x` | `-980.0` | バックアップ済みの純正ゲーム基本物理・グローバル重力状態へ完全復元 |
| **`F2`** | **`Num 2`** | **低重力 (Low)** | `0.25x` | `-245.0` | 緩やかな落下速度と長い滞空時間を提供 |
| **`F3`** | **`Num 3`** | **月重力 (Moon)** | `0.08x` | `-78.4` | 月面レベルの超低重力で高難度ジャンプ区間の突破に有利 |
| **`F4`** | **`Num 4`** | **完全無重力 (Zero)** | `0.0x` | `0.0` | 垂直落下速度を `LaunchCharacter(Z=0)` で即座に相殺し、完全空中静止 |
| **`F5`** | **`Num 5`** | **空中浮遊 (Floating)** | `0.05x` | `-49.0` | `LaunchCharacter(Z=750)` の上昇インパルスを 1 回与えた後、ゆっくり下降浮遊 |
| **`↑`** | - | **上方推進 (Thrust)** | - | - | 無重力（0.0x）または超低重力（0.1x 以下）状態で上方へ `400` の推進力を付与 |
| **`F6`** | - | **状態診断 (Status)** | - | - | コンソール画面に現在の重力、`GravityScale`、`Effective Gravity`、`JumpZVelocity` を出力 |

---

## 📂 ファイル構成

```text
GravityMod/
├── enabled.txt          # UE4SS Mod 有効化フラグファイル
├── README.md            # 本モジュール説明書
└── scripts/
    └── main.lua         # Lua ソースコード
```

---

## ⚙️ カスタマイズガイド

重力倍率や推進力を変更したい場合は、`GravityMod/scripts/main.lua` ファイルをテキストエディタで開き、以下の箇所を修正できます:

```lua
-- F2 倍率変更例（デフォルト 0.25 -> 0.15 でさらに軽く）
RegisterKeyBind(Key.F2, function() ApplyGravity(0.15, "カスタム低重力 (Custom 0.15x)") end)

-- F5 上昇インパルスの強さ変更（デフォルト Z=750 -> 1000）
player:LaunchCharacter({X = 0, Y = 0, Z = 1000}, false, true)
```
