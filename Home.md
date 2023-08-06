## v7sh_mod_yossiepon版
[wiki:v7sh_mod_yossiepon版](v7sh_mod_yossiepon%E7%89%88) のページを参照

## v7sh_fix_yossiepon版
[wiki:v7sh_fix_yossiepon版](v7sh_fix_yossiepon%E7%89%88) のページを参照

### 移行方法
1. mAgicAnime.exe を終了する
1. mAgicAnime.exe のあるフォルダをバックアップする
1. エクスプローラで%LOCALAPPDATA%\mAgicAnime を開き、配下のフォルダをすべてバックアップする
1. mod.版 または fix.版 のファイルを exe のあるフォルダに上書きする
1. 上書きした mAgicAnime.exe を起動し、すぐに終了する（新しい設定ファイルが作成される）
1. エクスプローラで%LOCALAPPDATA%\mAgicAnime を開く
1. 以下の設定フォルダの中身を日付が古いフォルダ（元の設定ファイル）から新しいフォルダ（新規設定ファイル）にコピーする
	* mAgicAnime.exe_Url_～
	* mAgicAnime_data_～
	* 他あれば（RecTestSched_～等）
	* 注：日付が新しいフォルダ（新規設定ファイル）で古いフォルダ（元の設定ファイル）を上書きしないこと
1. mAgicAnime.exe を起動し、各種設定・番組情報・録画予約（RecTest Scheduler利用時）が引き継がれていることを確認する
	* うまく行かない場合は導入を中止し、exeのバックアップフォルダから元のバージョンを復帰させて下さい
1. （mod.版のみ）保存ファイル名の書式設定を特番対応に変更する
	* メニュー＞ファイル＞オプション＞保存ファイルから保存ファイル名の書式を「{0} 第{6}話 「{2}」」に変更しOKボタンを押下する