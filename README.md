# GTA3-Japanese-Localization
Unofficial Japanese localization for Grand Theft Auto III (Classic PC v1.0) using EasyFont and EasyGXT. Features Japanese subtitles, menus, and in-game instructions. Tested with SilentPatch and SkyGfx. GTA3日本語MOD


Grand Theft Auto III（オリジナルPC版）向けの非公式日本語化MODです。

EasyFontとEasyGXTを利用して日本語の描画を実現し、SilentPatchやSkyGfxなどの既存MODと日本語化を両立させることを目的としています。

ゲーム本体の実行ファイルを変更することなく、日本語でリバティーシティを楽しむことができます。

## ダウンロード

### v1.0.1 に更新する方

**[GTA3-JP-Update-v1.0.1.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/raw/refs/heads/main/updates/v1.0.1/GTA3-JP-Update-v1.0.1.zip)** をダウンロードしてください。v1.0.0 を導入済みなら、この更新用ZIPだけで進められます。

[修正内容と更新手順](#v101-への更新方法) ・ [リリース一覧](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases)

### 初めて導入する方

先に[必須MOD](#必須mod)と以下の基本ファイルを導入し、日本語化を確認してから v1.0.1 に更新してください。

- [GTA3.JP.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/GTA3.JP.zip) — 日本語化データ（v1.0.0）
- [EasyFont.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/EasyFont.zip) — フォント表示
- [EasyGXT.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/EasyGXT.zip) — 日本語テキストの読み込み
- [README.txt](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/README.txt) — 初回の導入手順

## 特徴

- ミッション字幕の日本語化
- メニュー・ゲーム内ヘルプの日本語化
- PC版に合わせた操作説明の修正
- Unicodeによる日本語表示
- 英語と日本語の切り替えに対応
- 英語メニュー＋日本語字幕にも対応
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

※ Definitive Editionには対応していません。

## 必須MOD

以下のMODを事前に導入してください。

- Ultimate ASI Loader
- EasyFont v1.2
- EasyGXT v1.2

EasyFontとEasyGXTの導入後、一度ゲームを起動して設定ファイルを生成してください。

## インストール方法

1. 上の「ダウンロード」から `GTA3.JP.zip` をダウンロードして解凍します。
2. `01_Japanese` フォルダを開きます。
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
- GTASA-ACCHS / CN.resource — 日本語テキストの参照元
- 傾城劍舞、慕黒 — 参照元の技術クレジット


## Disclaimer

本プロジェクトは非公式のファンメイドプロジェクトです。
Rockstar GamesおよびTake-Two Interactiveとは関係ありません。

ゲーム本体は付属していません。
プレイには正規のGrand Theft Auto IIIが必要です。

各ゲームデータおよび第三者制作MODの権利は、それぞれの権利者に帰属します。
