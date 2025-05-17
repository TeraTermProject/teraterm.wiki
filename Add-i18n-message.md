# 言語ファイル
- ソースツリーでは installer\release\lang_utf8 フォルダにある
- インストール先
  - {app}\lang_utf16le フォルダに、utf16le に変換したものがコピーされる
    - 通常はこちらが使われる
  - {app}\lang フォルダに、言語ごとのエンコードに変換したものがコピーされる
    - 古い Windows 用？

# 国際化するメッセージを追加する

- 言語ファイルを読み込むよう[ソースを変更する](https://github.com/TeraTermProject/teraterm/commit/a36bca1d210737e35584e188f971ba4bb2ed812a#diff-81e44b61df8625e9e26adb545c9925ffa345772aebd9689bcf99e8d547f54b16R506)
- ダイアログのメッセージの場合、[リソースにデフォルトのメッセージ（英語）を記述する](https://github.com/TeraTermProject/teraterm/commit/a36bca1d210737e35584e188f971ba4bb2ed812a#diff-432f936c0fd0b30bf1fe8eb610d819c00f863a4c3bc7a81116daf70c53bc33fdR71)
- 言語ファイルに追記する
  - installer/release/lang_utf8 配下の言語ファイルを修正する
  - 英語のメッセージファイル
    - [英語のメッセージを追加する](https://github.com/TeraTermProject/teraterm/commit/a36bca1d210737e35584e188f971ba4bb2ed812a#diff-59187c53d9db667b49e1a5ae1947048c19b9a99219f362c22062342ea7b4c70fR467)
    - [メッセージの更新日として今日を記述する](https://github.com/TeraTermProject/teraterm/commit/a36bca1d210737e35584e188f971ba4bb2ed812a#diff-59187c53d9db667b49e1a5ae1947048c19b9a99219f362c22062342ea7b4c70fR1)
    - 機能追加時に更新されるので最終翻訳日はない
    - 英語のメッセージファイルはプログラムから読み込まれないが、他の言語ファイルへ翻訳するときの参考となる
  - 日本語のメッセージファイル
    - [日本語に翻訳したメッセージを追加する](https://github.com/TeraTermProject/teraterm/commit/a36bca1d210737e35584e188f971ba4bb2ed812a#diff-cb4b9909a214029abb96a99b4b9ee665c904810deec9e48473044bd67feb9d0bR467)
    - [メッセージの更新日として今日を記述する](https://github.com/TeraTermProject/teraterm/commit/a36bca1d210737e35584e188f971ba4bb2ed812a#diff-cb4b9909a214029abb96a99b4b9ee665c904810deec9e48473044bd67feb9d0bR1)
    - 機能追加時に更新されるので最終翻訳日はない
  - 他の言語のメッセージファイル（翻訳できない場合）
    - [英語のメッセージを追加する](https://github.com/TeraTermProject/teraterm/commit/a36bca1d210737e35584e188f971ba4bb2ed812a#diff-4f923d892ffb94e005f2c353a13cf6995bdeea3d29cc141a7fc06ebcfdc3fbc5R468)
    - [メッセージの更新日として今日を記述する](https://github.com/TeraTermProject/teraterm/commit/a36bca1d210737e35584e188f971ba4bb2ed812a#diff-4f923d892ffb94e005f2c353a13cf6995bdeea3d29cc141a7fc06ebcfdc3fbc5R1)
    - 翻訳はアップデートされていないので[最終翻訳日は更新しない](https://github.com/TeraTermProject/teraterm/commit/a36bca1d210737e35584e188f971ba4bb2ed812a#diff-4f923d892ffb94e005f2c353a13cf6995bdeea3d29cc141a7fc06ebcfdc3fbc5R2)
  - 他の言語のメッセージファイル（すでにあるメッセージの翻訳のみを行う場合）
    - 英語のメッセージ（すでに存在するはず）を target language のメッセージに変更する
    - メッセージの更新日は更新しない
    - 最終翻訳日を更新する

# Add new language

- copy `{source tree}\installer\release\lang_utf8\English.lng` to `{app}\lang_utf16le\Newlang.lng` as UTF16LE encoding
  - English.lng has latest messages. It is updated as needed by the TeraTerm Project.
- edit Newlang.lng information
  - like `language=Newlang`
- edit UILanguageFile in TERATERM.INI to specify `lang_utf16le\Newlang.lng`
- run `Tera Term` and select UI language
- translate each messages
- send Newlang.lng to TeraTerm Project

After sending the Newlang.lng, please monitor updates to the English.lng file, which we manage.

- the TeraTerm Project updates English.lng file as needed
- when you detect an update, please translate only the differences and send them to me
- we can then update our source tree, the changes will be included in the next release