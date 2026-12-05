# SF2 to SFZ Converter — ARIA Extension Studio

SoundFont 2（`.sf2`）を **Sforzando / ARIA Engine 準拠の SFZ フォーマット**へ変換する、クライアントサイド完結型のWebアプリケーションです。  
サーバーへのファイルアップロードは一切行わず、すべてのバイナリ解析・WAV抽出・SFZ生成・ZIPパッケージングをブラウザ内で高速に処理します。

![App Icon](icon.png) <!-- リポジトリにアイコンやスクリーンショット画像を配置した場合に指定してください -->

---

## 主な特徴

- **100% クライアントサイド処理（プライバシー安全・高速）**
  - 外部サーバーとの通信は行わず、ローカル環境（ブラウザ上）のみで動作します。
  - 単一のHTMLファイルで構成されており、ビルド環境やサーバー構築は不要です。
- **ARIA 拡張・SFZ v2 仕様に完全準拠**
  - `<control>` セクションでの `default_path=samples/` 出力および標準MIDI CC（CC7/10/11/74/71/1）マクロ定義に対応。
  - `<global>` / `<group>` / `<region>` の階層構造出力により、レイヤーごとの管理・編集が容易です。
- **高精度な SoundFont 2.01 / 2.04 パラメータ変換**
  - **ミュートグループ（Exclusive Class）対応**：ドラムキットのクローズ／オープンハイハット等の排他制御（`exclusiveClass`）を自動的に `group=X off_by=X` へマッピングします。
  - **エンベロープ＆フィルタ変換**：AHDSR（アンプ／モジュレーション）、ローパスフィルタ（カットオフ・レゾナンス）、ピッチモジュレーションをSFZオペコードへ変換します。
  - **24-bit PCM（`sm24` チャンク）対応**：16-bit サンプルに加え、24-bit 拡張チャンクを持つ SoundFont からの高音質抽出にも対応しています。
  - **ループポイント保持**：SFZ側の `loop_mode` / `loop_start` / `loop_end` 指定に加え、WAVファイル内部への RIFF `smpl` チャンク埋め込みにも対応しています。
- **クリーンなディレクトリ構成とファイル名自動サニタイズ**
  - プログラムごとにフォルダを自動生成し、`<プログラム名>.sfz` と `samples/*.wav` を整理してZIP出力します。
  - ファイル名やフォルダ名に含まれるスペースは自動的に `_`（アンダースコア）へ置換され、OSやDAW環境でのパス問題を防止します。
- **Web Audio API による即時試聴機能**
  - 変換・書き出しを行う前に、ブラウザ上でプリセットの鳴り方や各WAVサンプル（ループ区間含む）を再生して確認できます。

---

## 出力されるフォルダ構成

変換後、以下の構造で整理されたZIPアーカイブがダウンロードされます。

```text
[SoundFont名]_SFZ.zip
├── Grand_Piano/
│   ├── Grand_Piano.sfz
│   └── samples/
│       ├── Piano_C4_L.wav
│       ├── Piano_C4_R.wav
│       └── ...
└── Standard_Drum_Kit/
    ├── Standard_Drum_Kit.sfz
    └── samples/
        ├── Kick_01.wav
        ├── Closed_HiHat.wav
        └── Open_HiHat.wav
