## 日本語化アップデート v1.0.1

**[GTA3-JP-Update-v1.0.1.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/raw/refs/heads/main/updates/v1.0.1/GTA3-JP-Update-v1.0.1.zip)** をダウンロードしてください。v1.0.0 を導入済みなら、この更新用ZIPだけで進められます。

### 修正内容

- 日本語メニューの下部に表示されていた別言語の文字列を「メインメニュー」に修正しました。
- セーブ日時の月が「12#」などと表示される問題を修正し、Jan〜Dec の表記に統一しました。
- 冒頭の「Give Me Liberty」でミッション名と影が二重に見える問題を、16:10 向けに調整しました。
- オープニングの新聞字幕が横に引き伸ばされる問題を修正しました。
- 新聞字幕の背後にずれて表示される黒い帯を取り除きました。

### 更新方法

1. ゲームを終了し、更新用ZIPをゲームフォルダーの外で展開します。`GTA3-JP-Update.html` を Edge または Chrome で開きます。
2. ゲームフォルダーから直したい項目のファイルを選び、「上書き用・復元用ZIPを保存」を押します。
3. 保存したZIPを別の場所に展開し、`01_Apply` の**中身だけ**を `gta3.exe` と同じ場所にコピーして上書きします。`02_Restore` は元に戻すために保管してください。

| 修正項目 | ゲームフォルダーから選ぶファイル | 注意点 |
|---|---|---|
| メニュー・セーブ日時 | `charlesvercetti_mods/EasyGXT/gxt.csv` | 日本語・英語メニュー両対応 |
| ミッション名 | `scripts/ui_config.ini` | 2560×1600 で確認。地名・車名の位置や大きさも変わります |
| 新聞字幕 | `data/main.scm` | 他の言語での新聞の表示にも反映されます |

対応するファイルだけを更新します。他のMODなどで変更済みの場合は、該当項目を「外す」で除外できます。処理はブラウザ内で完結し、元ファイルを直接書き換えません。生成したZIPには手元のゲームデータが含まれるので、個人用に保管してください。

### 初めて導入する方へ

対象は GTA III オリジナルPC版 v1.0 です。先に Ultimate ASI Loader と以下の基本ファイルを導入し、[インストール手順](https://github.com/JPKEZ/GTA3-Japanese-Localization#インストール方法)に沿って日本語化を済ませてから更新してください。

- [GTA3.JP.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/GTA3.JP.zip) — 日本語化データ（v1.0.0）
- [EasyFont.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/EasyFont.zip) — フォント表示
- [EasyGXT.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/EasyGXT.zip) — 日本語テキストの読み込み
- [README.txt](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/README.txt) — 初回の導入手順

<details>
<summary>更新用ZIPの SHA-256</summary>

`e5d8a8a68e408adf29d228a7f1967906e53a0864333c81890ec55b4fa45f2702`

</details>
