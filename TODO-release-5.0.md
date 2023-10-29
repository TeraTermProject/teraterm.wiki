いま誰がボールを持っているのか・状況のまとめ

OSDN が激重なので[元ページ](https://osdn.net/projects/ttssh2/wiki/release_task)から移動・現在はこちら（GitHub）がマスタ・OSDN 側は編集しないでください

# 優先度低

|ID|チケット名|ボール|状況|判断|
| - | ------- | ---- | -- | -- |
|[#45271](https://osdn.net/projects/ttssh2/ticket/45271)|シリアル接続 ハードウェア制御が動作していない|john_smythさん|発生する条件がはっきりしない|優先度低|
|[#46471](https://osdn.net/projects/ttssh2/ticket/46471)|SSH 認証ダイアログが閉じるまで、認証バナーが VTWindow に表示されない|[相談中](https://osdn.net/projects/ttssh2/ticket/46471#comment:1412:46471:1675781857)|SSH 認証ダイアログが出ている間は VTWindow が描画されないため、SSH_MSG_USERAUTH_BANNER が表示されない<br>workaroundはある（CheckAuthListFirstをoff・AuthBannerを1以外に）|影響低→優先度低|
|[#37357](https://osdn.net/projects/ttssh2/ticket/37357)|ホスト鍵の更新で落ちる||落ちるのはまずい<br>readonlyファイルを使っている人は少なそう<br>修正できそうならマイルストーンを変更する|ユーザ少→優先度低|

# milestone: Tera Term 4.107 & 5.0
trunk, branches/4-stable の両方で対応する案件

|ID|チケット名|ボール|備考|判断|
| - | ------- | ---- | -- | -- |
|[#45625](https://osdn.net/projects/ttssh2/ticket/45625)|ANSIColor[] 1-7, 9-15 の入れ替え処理の変更|いわもとさん|trunkを修正済み<br>trunk は互換性を失っているのか、4は対応しないのか、確認待ち|互換性の話なので要確認|
|[#8](https://github.com/TeraTermProject/osdn-download/issues/8) |Rekeyが正しく行われない||[r10943](https://osdn.net/projects/ttssh2/scm/svn/commits/10943)で修正した。<br>[#36111](https://osdn.net/projects/ttssh2/ticket/36111)の修正[r10949](https://osdn.net/projects/ttssh2/scm/svn/commits/10949)も必要だった。<br>さらに「Rekey中のデータ送信を捨てている」問題がある。|リリースに含める？|
|[#47320](https://osdn.net/projects/ttssh2/ticket/47320) [#15](https://github.com/TeraTermProject/osdn-download/issues/15)|SCP受信が全ファイル内容をバッファしている？||なぜだか書き込みを行っているssh_scp_receive_thread()に来ない|リリースに含める？|
|[#17](https://github.com/TeraTermProject/osdn-download/issues/17)|SCP時に標準エラー出力への出力が有るとSCPが行えない|||リリースに含める？|
|[#40995](https://osdn.net/projects/ttssh2/ticket/40995)|Can't login if motd from server after username|[相談中](https://osdn.net/projects/ttssh2/ticket/46471#comment:1412:46471:1675781857)|SSH パケットが 1024 より長いと続きが読まれないために起こっている・認証だけの問題ではないはずだが、遭遇したことはない<br>SSHログインできないのはまずい・できれば直ってほしい<br>認証の時のworkaroundはある（サーバ側の/etc/motdを編集してbannerを短くする・sshd_configでbannerをなくす etc）||
|[#36109](https://osdn.net/projects/ttssh2/ticket/36109)|rsa-sha2-256, rsa-sha2-512公開鍵アルゴリズムのサポート|いわもとさん|修正済み・未対応残件あり|
|[#40669](https://osdn.net/projects/ttssh2/ticket/40669)|treeコマンドで文字化けする|いわもとさん|変換する文字がこれだけでよいか要確認|
|[#39752](https://osdn.net/projects/ttssh2/ticket/39752)|SSH接続フロー解説の修正|いわもとさん|対応済み・確認待ち|
|[#44170](https://osdn.net/projects/ttssh2/ticket/44170)|X転送での不正認証データ時のダイアログ|いわもとさん|修正案提案済み・確認待ち|
|[#44169](https://osdn.net/projects/ttssh2/ticket/44169)|SCPの上書き確認ダイアログ|いわもとさん|修正済み・確認待ち|
|[#44168](https://osdn.net/projects/ttssh2/ticket/44168)|TTSSHのメッセージ国際化|いわもとさん|修正済み・まだ足りない箇所がある？|

# milestone: Tera Term 5.0

|ID|チケット名|ボール|備考|判断|
| - | ------- | ---- | -- | -- |
|[#43829](https://osdn.net/projects/ttssh2/ticket/43829)|キーボード設定ファイルの整理/デフォルトの変更|いわもとさん|対応済み・確認待ち|ここでやるべき|
|[#43508](https://osdn.net/projects/ttssh2/ticket/43508)|develop.txtの整理|いわもとさん|ほぼ修正済み・trunk は SDK/CIツールについての記述が必要？<br>全員で「リリースはCIツールでよい」の確認はできていない|
|[#45438](https://osdn.net/projects/ttssh2/ticket/45438)|新しいホスト鍵をknown_hostsに記録しなかった場合にもホスト鍵の更新を確認される|いわもとさん|再現手順わからず|
|[#45436](https://osdn.net/projects/ttssh2/ticket/45436)|ホスト鍵の通知を自動で受け入れる/無視する設定|いわもとさん|すでに存在する設定項目 [UpdateHostkeys](https://ttssh2.osdn.jp/manual/4/ja/menu/setup-ssh.html#UpdateHostkeys)とは別の設定ですか？|
|[#45591](https://osdn.net/projects/ttssh2/ticket/45591)|KEXのClient Secretの記録|いわもとさん|記録する機能は作成済み・「気付いている問題」があるらしい|
|[#45439](https://osdn.net/projects/ttssh2/ticket/45439)|知っているホスト鍵のアルゴリズムを優先する|いわもとさん|ticketで「やめたほうがいい」と言われている|
|[#46504](https://osdn.net/projects/ttssh2/ticket/46504)|Visual Studio 2019 プロジェクトファイル削除||メンバー環境確認待ち|
|[#44226](https://osdn.net/projects/ttssh2/ticket/44226)|設定ダイアログ||プラグインとの連携など設計要素が多い・5.0間に合わない|
|[#43494](https://osdn.net/projects/ttssh2/ticket/43494)|ウィンドウサイズが定まらない|松尾さん|Windows10で再現しない|
|[#40993](https://osdn.net/projects/ttssh2/ticket/40993)|マクロの文字列変数の最大長の撤廃||5.0間に合わない cf. [macro_task](https://github.com/TeraTermProject/osdn-download/wiki/macro_task) |
|[#39724](https://osdn.net/projects/ttssh2/ticket/39724)|SSH認証バナーのエンコーディング変換||文字コード変換・間に合う？|

# その他
- ドキュメントを英訳できる人が不在
