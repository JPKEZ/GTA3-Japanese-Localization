# GTA3-Japanese-Localization

**日本語字幕とコントローラーで、もう一度リバティーシティへ。**

Grand Theft Auto III（オリジナルPC版 v1.0）のミッション字幕、メニュー、操作説明を日本語化する非公式MODです。[GInput](https://silentsblog.com/mods/gta-iii/) を併用し、日本語字幕を表示しながらコントローラーでプレイできることを実機で確認しました。

GInput は任意の追加MODです。コントローラーで遊ぶ場合は[別途導入してください](#コントローラーで遊ぶには)。

一部の字幕にはまだ不自然な訳や読みにくい箇所が残っています。今後も音声やゲーム画面に合わせて、訳文と改行を改善していきます。[気になる字幕を報告する](https://github.com/JPKEZ/GTA3-Japanese-Localization/issues)

Unofficial Japanese localization for GTA III (Classic PC v1.0) using EasyFont and EasyGXT. Tested with SilentPatch, SkyGfx and optional GInput controller support.

## ダウンロード

### 最新版 v1.0.2

**[GTA3-JP-Update-v1.0.2.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/raw/refs/heads/main/updates/v1.0.2/GTA3-JP-Update-v1.0.2.zip)** — ミッション字幕、操作説明、統計などを更新しました。

| 現在の状態 | 必要な手順 |
|---|---|
| 日本語化 v1.0.1 を導入済み | [v1.0.2 の更新](#v102-への更新方法) だけで完了です。 |
| 日本語化 v1.0.0 を導入済み | [v1.0.1 の表示調整](#v101-への更新方法) を先に適用してから v1.0.2 に更新します。 |
| 初めて導入する | 下の基本ファイルで日本語化してから、v1.0.1、v1.0.2 の順に更新します。 |
| v1.0.2 テスト3を導入済み | 正式版のテキストは同じです。再適用は不要です。 |

[修正内容と更新手順](https://github.com/JPKEZ/GTA3-Japanese-Localization/tree/main/updates/v1.0.2) ・ [リリース一覧](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases)

### 初めて導入する方

[必須MOD](#必須mod) と以下の基本ファイルを用意し、[インストール方法](#インストール方法) に沿って導入してください。

- [GTA3.JP.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/GTA3.JP.zip) — 日本語化データ（v1.0.0）
- [EasyFont.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/EasyFont.zip) — フォント表示
- [EasyGXT.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/EasyGXT.zip) — 日本語テキストの読み込み
- [README.txt](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/README.txt) — 初回の導入手順

## 特徴

- ゲーム本体の実行ファイルを変更せずに日本語化
- ミッション字幕の日本語化
- メニュー・ゲーム内ヘルプの日本語化
- PC版に合わせた操作説明の修正
- Unicodeによる日本語表示
- 英語と日本語の切り替えに対応
- 英語メニュー＋日本語字幕にも対応
- GInput 併用でコントローラー操作に対応（実機確認済み）
- 日本語化用の追加DLL・ASI・EXEは不要
- 日本語化前の状態に戻すための復元用データを同梱

## 動作確認環境

- Windows 11
- GTA III Classic PC Version 1.0
- Rockstar Games Launcher版（ダウングレード済み）
- Ultimate ASI Loader
- SilentPatch
- SkyGfx
- EasyFont v1.2
- EasyGXT v1.2
- GInput（任意、コントローラー操作の確認に使用）

※ Definitive Editionには対応していません。

## 必須MOD

以下のMODを事前に導入してください。

- Ultimate ASI Loader
- EasyFont v1.2
- EasyGXT v1.2

EasyFontとEasyGXTの導入後、一度ゲームを起動して設定ファイルを生成してください。

## コントローラーで遊ぶには

[Silent’s Blog の GTA III ページ](https://silentsblog.com/mods/gta-iii/) から「GInput」を別途導入してください。XInput 対応のコントローラーでプレイできます。キーボードとマウスで遊ぶ方は、この手順を省略できます。

## インストール方法

1. 上の「ダウンロード」から `GTA3.JP.zip` をダウンロードして解凍します。
2. 日本語メニューなら `01_Japanese`、英語メニューなら `02_EnglishMenus` を開きます。
3. `charlesvercetti_mods` を `gta3.exe` と同じディレクトリにコピーして上書きします。
4. ゲームを起動します。
5. OPTIONS → LANGUAGE → SPANISH を選択します。
6. ディスプレイ設定から字幕を有効にしてください。

本MODはスペイン語の言語枠を利用して日本語を表示します。
英語の言語データは維持されます。

## GTA3.JP.zip の同梱ファイル

| フォルダ | 内容 |
|---|---|
| 01_Japanese | 日本語メニュー・日本語字幕 |
| 02_EnglishMenus | 英語メニュー・日本語字幕 |
| 03_Restore | 日本語化前の設定に復元 |

## v1.0.1 への更新方法

[GTA3-JP-Update-v1.0.1.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/raw/refs/heads/main/updates/v1.0.1/GTA3-JP-Update-v1.0.1.zip) を使って、ミッション名や新聞字幕の表示を調整します。v1.0.1 を適用済みの方は [v1.0.2 への更新方法](#v102-への更新方法) に進んでください。

1. ゲームを終了し、更新用ZIPをゲームフォルダーの外で展開します。`GTA3-JP-Update.html` を Edge または Chrome で開きます。
2. ゲームフォルダーから直したい項目のファイルを選び、「上書き用・復元用ZIPを保存」を押します。
3. 保存したZIPを別の場所に展開し、`01_Apply` の**中身だけ**を `gta3.exe` と同じ場所にコピーして上書きします。`02_Restore` は元に戻すために保管してください。

| 修正項目 | ゲームフォルダーから選ぶファイル | 注意点 |
|---|---|---|
| メニュー・セーブ日時 | `charlesvercetti_mods/EasyGXT/gxt.csv` | 日本語・英語メニュー両対応 |
| ミッション名 | `scripts/ui_config.ini` | 2560×1600 で確認。地名・車名の位置や大きさも変わります |
| 新聞字幕 | `data/main.scm` | 他の言語での新聞の表示にも反映されます |

対応するファイルだけを更新します。他のMODなどで変更済みの場合は、該当項目を「外す」で除外できます。処理はブラウザ内で完結し、元ファイルを直接書き換えません。生成したZIPには手元のゲームデータが含まれるので、個人用に保管してください。

元に戻す場合はゲームを終了し、`02_Restore` の中身を同じ場所へ上書きします。v1.0.0 の `03_Restore` は日本語化そのものを解除するためのフォルダーです。

### v1.0.1 の修正内容

- 日本語メニューの下部に表示されていた別言語の文字列を「メインメニュー」に修正しました。
- セーブ日時の月が「12#」などと表示される問題を修正し、Jan〜Dec の表記に統一しました。
- 冒頭の「Give Me Liberty」でミッション名と影が二重に見える問題を、16:10 向けに調整しました。
- オープニングの新聞字幕が横に引き伸ばされる問題を修正しました。
- 新聞字幕の背後にずれて表示される黒い帯を取り除きました。

## v1.0.2 への更新方法

1. ゲームを終了し、[更新用ZIP](https://github.com/JPKEZ/GTA3-Japanese-Localization/raw/refs/heads/main/updates/v1.0.2/GTA3-JP-Update-v1.0.2.zip) をゲームフォルダーの外に展開します。
2. 現在の `charlesvercetti_mods/EasyGXT/gxt.csv` を別の場所にバックアップします。
3. 日本語メニューなら `01_Japanese`、英語メニューなら `02_EnglishMenus` を開きます。字幕はどちらも日本語です。
4. 中の `charlesvercetti_mods` を `gta3.exe` と同じ場所にコピーします。既存フォルダーと統合し、`gxt.csv` を上書きしてください。

ゲーム内の言語設定はこれまでどおりスペイン語枠を使い、字幕を有効にしてください。メニューの言語を変更するときは、今回のZIPのもう一方のフォルダーから上書きします。

元に戻すには、ゲームを終了し、手順2のバックアップを上書きします。標準の v1.0.1 に戻す場合は、`03_Restore_v1.0.1` の中から以前のメニューの種類を選び、手順4と同じ方法でコピーしてください。

### v1.0.2 の修正内容

- 車内からの射撃やサイレンの鳴らし方、ダッシュ、狙撃の操作説明を修正しました。
- ヘッドショットが必要な目標や、ミッションに失敗した理由を分かりやすくしました。
- 病院や警察署の説明に、武器を失うことを追記しました。
- 一部の字幕を旧PC版の音声に合わせ、誤字や地名の表記揺れを修正しました。
- 統計やミッション記録の表記を見直し、英語メニューに混在していた日本語を修正しました。

v1.0.1 と比較して、日本語メニュー版は149項目、英語メニュー版は249項目を変更しました。両版の共通項目を含みます。フォントの変更はありません。

## 既知の問題

- 一部の固有名詞やミッション名は英語のままです。
- 一部の文章で改行や表示位置が適切でない可能性があります。
- すべてのミッションの動作確認は完了していません。
- 他のフォント変更MODとの併用は未検証です。

## 今後の予定

- 翻訳の品質向上
- 字幕の改行・表示位置の調整
- フォントの最適化
- オリジナル版の雰囲気を維持したUIの改善
- MOD間の互換性向上

## Credits

- Rockstar Games / DMA Design — Grand Theft Auto III
- CharlesVercetti — EasyFont / EasyGXT
- Silent — GInput（任意）
- GTASA-ACCHS / CN.resource — 日本語テキストの参照元
- 傾城劍舞、慕黒 — 参照元の技術クレジット


## Disclaimer

本プロジェクトは非公式のファンメイドプロジェクトです。
Rockstar GamesおよびTake-Two Interactiveとは関係ありません。

ゲーム本体は付属していません。
プレイには正規のGrand Theft Auto IIIが必要です。

各ゲームデータおよび第三者制作MODの権利は、それぞれの権利者に帰属します。
