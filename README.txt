GTA III 旧PC版 日本語データ ( ASI導入可能、よってMOD可能）
対象は別のファイルとして添付済みの EasyFont 1.2 と EasyGXT 1.2がゲーム内に入っているGTAIII US版 ver1.0 です。

まず 01_Japanese を使用してください

1. GTA IIIを終了し、このZIPをゲームフォルダー以外の場所に展開します。
2. 01_Japanese を開き、中の charlesvercetti_mods を D:\GTA\GTA3\ にコピーします。
   同じフォルダーに統合し、下記の3ファイルを上書きしてください。
   charlesvercetti_mods 自体は削除しないでください。既存のフォントや画像が必要です。
3. ゲームを起動します。言語設定が English の場合、最初の画面は英語のままで正常です。
4. OPTIONS → LANGUAGE（または LANGUAGE SETUP）→ SPANISH を選びます。
   スペイン語の枠に日本語を入れています。切り替えると「日本語」と表示されます。
   オプションのディスプレイ設定で字幕をオンにしてください。
   英語へ戻すときは「言語」から「英語」を選びます。

うまくいかない場合

・英語メニューまでは出ても、日本語に切り替えたときに落ちる場合
  ゲームを終了し 02_EnglishMenus の中身を同じ方法で上書きしてください。
  英語で起動した場合は再度 SPANISH を選んでください。切り替え後の言語名は JAPANESE です。
  主なメニューは英語のまま、ミッション字幕や操作説明を日本語で表示する設定です。
  DISPLAY SETUP で SUBTITLES を ON にしてください。

・英語メニューの前から落ちる場合、または元に戻したい場合
  ゲームを終了し 03_Restore の中身を同じ方法で上書きしてください。
  EasyFont と EasyGXT 導入直後の3ファイルに戻ります。ゲームの言語選択は変更しません。
  スペイン語が選択済みなら、メニューの IDIOMA から英語に戻してください。

・デバッグは最低限しかしていません
動作保証は完全には実施できていません。

上書きするファイルはどの版も下記3点です。
charlesvercetti_mods\EasyFont\font_styles.ini
charlesvercetti_mods\EasyFont\font_ttf.ini
charlesvercetti_mods\EasyGXT\gxt.csv

フォントの両設定はこのPCで初回生成されたままです。英語など他の言語の列は変更していません。
日本語文は GTA3のIOS版ファイルを基にPC専用の操作説明などを調整しています。
固有名詞や演出用の英字などは一部英語のままです。
実行ファイル、ASI、DLL、フォントは含みません。CSVの内容と設定を照合済みです。