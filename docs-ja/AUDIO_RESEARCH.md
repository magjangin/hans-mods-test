[한국어](../docs/AUDIO_RESEARCH.md) · [English](../docs-en/AUDIO_RESEARCH.md) · [日本語](../docs-ja/AUDIO_RESEARCH.md) · [简体中文](../docs-zh-CN/AUDIO_RESEARCH.md)

> このドキュメントは韓国語版の翻訳です。

# 🎵 HANS オーディオパイプライン分析 & BGM モディング研究記録 (Audio Research Notes)

> **研究者:** Lead Modder Hwapyeong  
> **対象ゲーム:** HANS (Steam AppID: 2616420 / Unreal Engine 5.1+ IoStore)

---

## 📌 主な発見の要約

ゲーム内オーディオ設定メニューの下位サブチャンネル（`音楽`、`効果音`）を実行時に 100% ミュートしても、特定のゲーム内サウンドや環境音がサブチャンネルを経由せず、最上位の **`MASTER` バスへ直接ルーティング（Direct Bypass Route）** されて出力される純正サウンドのリーク現象が確認されました。

```mermaid
flowchart TD
    subgraph "HANS オーディオルーティング構成"
        A[ゲーム内サウンドアセット / MetaSound] --> B{SoundClass ルーティング}
        B -->|正常サブチャンネル| C[音楽 SoundClass]
        B -->|正常サブチャンネル| D[効果音 SoundClass]
        B -->|リーク経路 / Bypass| E[MASTER 最上位バス直結]
        
        C -->|Mod でミュート済み| F[遮断済み / Muted]
        D -->|Mod でミュート済み| G[遮断済み / Muted]
        E -->|フィルタリング回避| H[スピーカーから音が出力 / Sound Leak]
    end
```

---

## 🔍 現象分析と原因究明

### 1. ゲーム内設定メニュースライダーの階層構造
HANS のオーディオ設定 UI（`AudioSettingsPage_C` / `AutoSettings`）は、次の 3 つの独立したスライダーで制御されています:
1. **MASTER**（最上位マスターサウンドクラス）
2. **音楽 (Music)**（BGM 専用サウンドクラス）
3. **効果音 (SFX)**（効果音専用サウンドクラス）

### 2. 下位 2 サブチャンネルの遮断検証
- Mod を通じて `GI_Hans_C:MusicVolumeChanged(0.0)` および `GI_Hans_C:SFXVolumeChanged(0.0)` を呼び出し、ゲーム内の `AudioComponent` を直接ミュートしたところ、**下位 2 チャンネル（`音楽`、`効果音`）は正常に無音化**されることを確認しました。

### 3. MASTER チャンネル直結リーク (Root Cause)
- 特定の BGM、環境アンビエンス、またはシステムサウンドアセットが `Music` や `SFX` サブサウンドクラスに割り当てられておらず、最上位の `MASTER` サウンドクラスへ直接ルーティングされています。
- その結果、どれだけ下位チャンネルを完全にオフにしても、最上位 `MASTER` チャンネルを通って純正の音がスピーカーから流れ出し、外部カスタム音源と混ざって聞こえてしまいます。

---

## 🛠️ 今後の BGM 差し替えモディングに向けた技術ロードマップ

### 案 A: ランタイム Master Bus ルーティングの横取り
- 下位サブチャンネルではなく、最上位 `MASTER` サウンドクラス（`USoundClass`）または基本サウンドミックス（`DefaultBaseSoundMix`）のレベルでルーティング自体を横取り、あるいは音量を制御する。
- デメリット: ゲーム内のすべての音が消える可能性があるため、カスタムサウンドとの繊細な分離が必要。

### 案 B: IoStore アセットレベルの差し替え（強く推奨）
- ランタイムのメモリフックではなく、Unreal Engine 5 の IoStore パッケージ（`Hans\Content\Paks\Hans-Windows.pak` / `.ucas`）内部にある実際の BGM アセット（`MetaSoundSource /Game/HANS/SFX/Music/Music.Music`）を Unreal モディングツール（FModel, UnrealPak, Repak 等）で解析する。
- 該当アセットパスに無音サウンドまたは差し替え用音楽ファイルを同一のアセット構造でパッケージングし、`Hans/Content/Paks/~mods` フォルダへ Mod PAK として注入する。
- メリット: エンジンコードやボリュームバスに触れる必要がなく、純正サウンドエンジンがカスタム音源を自身の純正 BGM として認識し、100% 欠陥なく再生できる。
