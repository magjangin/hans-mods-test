[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> このドキュメントは韓国語版の翻訳です。

# UnlockAllMod for HANS (UE4SS)

Steam のインディープラットフォーマーゲーム **HANS** に存在する**全 45 種のスキン**と**全 23 種の実績（Steam 実績連動含む）**を、**キー入力なしでゲーム起動時に 100% 全自動で即座にアンロック**するオールインワン解放 Mod です。  
UE4SS (Unreal Engine 4/5 Scripting System) の Lua API とバイナリセーブエンジンをベースに動作します。

---

## ⚡ 全自動アンロック機構 (Zero-Keypress)

本 Mod は**ユーザーが一切のキーを押す必要なく**、ゲーム起動直後に次の 3 段階パイプラインを通じてすべてのスキンと実績を自動的に完了します:

1. **ディスクセーブへの先制自動注入:** Mod ロード時点で即座に `%LOCALAPPDATA%\Hans\Saved\SaveGames\` 配下の `skinslot.sav` と `achslot.sav` をバイト単位でパッチし、メインメニューのスキン選択画面に入った時点ですでに全スキンが解放された状態にします。
2. **バックグラウンドガーディアンループ (`LoopAsync 1000ms`):** ゲームレベルまたはメインメニューがロードされ、`BP_SkinManager_C` と `BP_AchievementManager_C` アクターがメモリ上にスポーンした瞬間に検知し、45 種スキンおよび 23 種実績のアンロック関数を 1 回精密に自動呼び出しします。
3. **Steam 実績の直接連動 & スパム防止:** スキン/実績のアンロックが完了するとガーディアンループが自動終了（`return true`）して**ログスパムや不要な反復呼び出しを 100% 防止**し、ネイティブ Steamworks ブリッジ経由で**実際の Steam 実績解除通知（Popup）が即座に発動**します。

---

## 🔬 技術アーキテクチャと動作原理

### 1. Unreal Engine ゲーム内 UFunction 自動検知 & 呼び出し
* **スキンマネージャー (`ABP_SkinManager_C`)**:
  * メンバー: `TMap<TEnumAsByte<E_Skins::Type>, bool> Skins`, `UBP_SaveSkins_C* SaveSkins`
  * 関数: `void UnlockASkin(TEnumAsByte<E_Skins::Type> UnlockedSkin);`
  * 全 45 種スキン列挙型: `E_Skins::Type::NewEnumerator0` (0) ~ `NewEnumerator44` (44)
  * ゲーム内マネージャーアクターがスポーンすると `sm:UnlockASkin(i)` を 0 から 44 まで順次自動呼び出しし、ゲーム内描画メッシュとセーブ状態を更新します。

* **実績マネージャー (`ABP_AchievementManager_C`)**:
  * メンバー: `TMap<TEnumAsByte<EAchievements::Type>, bool> Achievements`, `UBP_SaveAchs_C* SaveAchs`
  * 関数: `void UnlockAchievement(TEnumAsByte<EAchievements::Type> Achievement);`
  * 全 23 種実績列挙型: `EAchievements::Type::NewEnumerator0` (0) ~ `NewEnumerator22` (22)
  * アンロック呼び出し時にゲーム内の Blueprint が `BP_Achievement_C` アクターをスポーンし、Unreal Engine の `UWriteAchievementProgressCallbackProxy` ノードを通じて Steamworks API へ渡されるため、**実際の Steam 実績解除通知（Popup）が即座に発動**します。

### 2. GVAS バイナリセーブファイルの直接パッチ
* **スキンセーブ:** `%LOCALAPPDATA%\Hans\Saved\SaveGames\skinslot.sav`
  * `MapProperty` 形式の `SavedSkins` ブロックを 45 個の列挙型（`E_Skins::NewEnumerator0` ~ `44`）と `true`（`0x01`）フラグで上書きします。
  * マップの後ろに保存されている `SelectedMesh`（現在装備中のスキン）などの他プロパティはそのまま保持します。既存タグのサイズフィールドからマップ値の末尾を計算し、後続バイトを連結します。
* **実績セーブ:** `%LOCALAPPDATA%\Hans\Saved\SaveGames\achslot.sav`
  * `MapProperty` 形式の `Achievements` ブロックを 23 個の列挙型（`EAchievements::NewEnumerator0` ~ `22`）と `true`（`0x01`）フラグで上書きします。

---

## 🎮 非常用手動ショートカットキー（オプション）

基本的には全自動でアンロックされるためキーを押す必要はありませんが、必要に応じて手動で再実行できるショートカットも用意しています:

| ショートカット | テンキー | 機能 | 説明 |
| :---: | :---: | :--- | :--- |
| **`F7`** | **`Num 7`** | **全スキン手動アンロック** | 45 種すべてのスイカスキンを即座に手動再解放 |
| **`F8`** | **`Num 8`** | **全実績手動アンロック** | 23 種すべてのゲーム実績を手動再解放および Steam 実績を再送信 |
| **`F9`** | **`Num 9`** | **オールインワン全手動アンロック** | スキン 45 種 + 実績 23 種を同時にすべて再解放 |

---

## 📂 ファイル構成

```text
UnlockAllMod/
├── enabled.txt          # UE4SS Mod 有効化フラグ
├── README.md            # 本モジュール説明書
├── unlock_steam_achievements.py  # Steam 実績の直接達成（Mod が自身のフォルダ基準で検索して実行）
└── scripts/
    └── main.lua         # Lua ランタイムアンロックおよびバイナリパッチャー実装
```
