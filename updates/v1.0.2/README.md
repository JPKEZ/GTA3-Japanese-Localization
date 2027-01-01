# GTA III Japanese Localization v1.0.2

**[GTA3-JP-Update-v1.0.2.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/raw/refs/heads/main/updates/v1.0.2/GTA3-JP-Update-v1.0.2.zip)**

旧PC版 v1.0 向けの日本語化テキスト更新です。日本語化MOD v1.0.1 を導入済みの方は、このZIPだけで更新できます。v1.0.2 テスト3をお使いの方は、再適用不要です。

- **v1.0.0 から更新する方**　ミッション名と新聞字幕の表示調整は [v1.0.1 の手順](https://github.com/JPKEZ/GTA3-Japanese-Localization/tree/main/updates/v1.0.1) で先に適用してください。v1.0.2 の更新対象は `gxt.csv` のみです。
- **初めての方**　[必須MODと基本ファイル](https://github.com/JPKEZ/GTA3-Japanese-Localization#必須mod) を導入し、v1.0.1、v1.0.2 の順で更新してください。Definitive Edition には対応していません。

## コントローラーでのプレイについて

**日本語字幕とコントローラーで、もう一度リバティーシティへ。**

[GInput](https://silentsblog.com/mods/gta-iii/) を併用したコントローラー操作を実機で確認しました。GInput は任意の追加MODです。日本語化の配布ZIPには含まれていません。

一部の字幕にはまだ不自然な訳や読みにくい箇所が残っています。今後も音声やゲーム画面に合わせて、訳文と改行を改善していきます。

## 更新方法

1. ゲームを終了し、[更新用ZIP](https://github.com/JPKEZ/GTA3-Japanese-Localization/raw/refs/heads/main/updates/v1.0.2/GTA3-JP-Update-v1.0.2.zip) をゲームフォルダーの外に展開します。
2. 現在の `charlesvercetti_mods/EasyGXT/gxt.csv` を別の場所にバックアップします。
3. 日本語メニューなら `01_Japanese`、英語メニューなら `02_EnglishMenus` を開きます。字幕はどちらも日本語です。
4. 中の `charlesvercetti_mods` を `gta3.exe` と同じ場所にコピーします。既存フォルダーと統合し、`gxt.csv` を上書きしてください。

ゲーム内の言語設定はこれまでどおりスペイン語枠を使い、字幕を有効にしてください。メニューの言語を変更するときは、今回のZIPのもう一方のフォルダーから上書きします。

元に戻すには、ゲームを終了し、手順2のバックアップを上書きします。標準の v1.0.1 に戻す場合は、`03_Restore_v1.0.1` の中から以前のメニューの種類を選び、手順4と同じ方法でコピーしてください。

## 修正内容

- 車内からの射撃やサイレンの鳴らし方、ダッシュ、狙撃の操作説明を修正しました。
- ヘッドショットが必要な目標や、ミッションに失敗した理由を分かりやすくしました。
- 病院や警察署の説明に、武器を失うことを追記しました。
- 一部の字幕を旧PC版の音声に合わせ、誤字や地名の表記揺れを修正しました。
- 統計やミッション記録の表記を見直し、英語メニューに混在していた日本語を修正しました。

v1.0.1 と比較して、日本語メニュー版は149項目、英語メニュー版は249項目を変更しました。両版の共通項目を含みます。フォントの変更はありません。

## 初回導入用ファイル

- [GTA3.JP.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/GTA3.JP.zip) — 日本語化データ（v1.0.0）
- [EasyFont.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/EasyFont.zip) — フォント表示
- [EasyGXT.zip](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/EasyGXT.zip) — 日本語テキストの読み込み
- [README.txt](https://github.com/JPKEZ/GTA3-Japanese-Localization/releases/download/Ver1.00/README.txt) — 初回の導入手順

[初回導入の手順](https://github.com/JPKEZ/GTA3-Japanese-Localization#インストール方法) ・ [v1.0.1 の更新用ZIP](https://github.com/JPKEZ/GTA3-Japanese-Localization/raw/refs/heads/main/updates/v1.0.1/GTA3-JP-Update-v1.0.1.zip)

## 動作確認と不具合の報告

旧PC版で動作を確認しています。すべてのミッションの検証は完了していません。気になる点があれば [Issues](https://github.com/JPKEZ/GTA3-Japanese-Localization/issues) でミッション名、メニューの種類、画面解像度と症状をお知らせください。

<details>
<summary>更新用ZIPの SHA-256</summary>

`4d915841610d07e281a1be37e054e5b75a6f7bedf4896f6650dca6e48bf9c082`

</details>
