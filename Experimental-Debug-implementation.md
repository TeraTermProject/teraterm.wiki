テスト/デバグ用に実装した機能について

## デバグ設定タブの表示

設定 - その他の設定 を選ぶときにCTRLかSHIFTを押していると、
"Debug"タブが表示される。

### VTWinに表示している文字の情報の表示

VTWinに表示している文字の情報を表示する。

VTWinがアクティブの時、1st, 2nd キーを連続して押すと
文字情報が表示される(2ndキーはCTRLにしておく)。

ポップアップしている状態でSHIFTを押すと内容がクリップボードにコピーされる。

### コンソール表示

"Open console window" ボタンを押すとコンソールが表示される。
デバグ用に入れたprintf()の出力を見ることができる。

## iniファイル

TERATERM.INI の Experimental セクション

### 設定 - フォント でその他の設定のフォントタブを表示する

デフォルト
```
[Experimental]
DontUseFontDialog=OFF
```

- ONにすると 'ChooseFontDlg' フックが動作しなくなる
- Tera Term ソースツリー内では'ChooseFontDlg' フックを使用しているプラグインは存在しない

### 設定 - その他の設定 にタブのツリーを表示する

デフォルト
```
[Experimental]
TreePropertySheet=OFF
```
