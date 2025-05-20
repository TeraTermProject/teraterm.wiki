# AppVeyor

## AppVeyor のできること

- プロジェクトを設定する
  - ソースを持ってくる GitHub リポジトリを指定できる
  - ビルドするブランチを指定できる
- ビルドする
- ビルドの成果物を AppVeyor のビルドの artifacts に出力する

## AppVeyor プロジェクトの使い分け

### [github-snapshot](https://ci.appveyor.com/project/teraterm/github-snapshot)

ブランチのsnapshot作成用

"Default branch" と "Custom configuration .yml file name" を、チェックしたいブランチ名に変えてビルドする

ブランチを切って修正をし、ビルドした artifacts の URL (ビルド番号のあるもの。[こう](https://ci.appveyor.com/project/teraterm/github-snapshot/build/artifacts) ではなく [こう](https://ci.appveyor.com/project/teraterm/github-snapshot/builds/48432445)) を issue に書くと、修正チェックをお願いしやすい

- type: Generic Git
- Git repository: https://github.com/TeraTermProject/teraterm.git
- slug: snapshot
- image: Visual Studio 2022
- Default branch: #2-move_to_github (例)
- yml: ci_scripts/appveyor_vs2022_bat.yml

タグ名に `#` を使っている場合は、yml の URL では `%23` にしないといけないので注意すること

### [github-main](https://ci.appveyor.com/project/teraterm/github-main)

mainがビルドできる状態かの確認用

- type: Generic Git
- Git repository: https://github.com/TeraTermProject/teraterm.git
- slug: main
- image: Visual Studio 2022
- Default branch: main
- yml: ci_scripts/appveyor_vs2022_bat.yml

### [github-release](https://ci.appveyor.com/project/teraterm/github-release)

リリース用

- type: Generic Git
- Git repository: https://github.com/TeraTermProject/teraterm.git
- slug: release
- Visual Studio 2022
- Default branch: v5.0
- yml: ci_scripts/appveyor_release_bat.yml

"Default branch" と "Custom configuration .yml file name" に、そのときリリースしたいタグを指定してビルドする


## メモ
* trunk の Build worker image が Visual Studio 2019 だけど大丈夫？
  * yml の image は AppVeyor の Setting の "Build worker image" より強い？


## 過去の設定

### 2023/08/15 の設定値

* project [trunk](https://ci.appveyor.com/project/teraterm/trunk-vs2022)
  * slug: trunk-vs2022
  * subversion repository: http://svn.osdn.net/svnroot/ttssh2/trunk
  * .yml: https://osdn.net/projects/ttssh2/scm/svn/blobs/head/trunk/ci_scripts/appveyor_vs2022_bat.yml?export=raw
  * Build worker image: Visual Studio 2022
* project [trunk_vs2019](https://ci.appveyor.com/project/teraterm/trunk-vs2019)
  * slug: trunk-vs2019
  * subversion repository: http://svn.osdn.net/svnroot/ttssh2/trunk
  * .yml: https://osdn.net/projects/ttssh2/scm/svn/blobs/head/trunk/ci_scripts/appveyor_vs2019_bat.yml?export=raw
  * Build worker image: Visual Studio 2019
* project [release](https://ci.appveyor.com/project/teraterm/release)
  * slug: release
  * subversion repository: http://svn.osdn.net/svnroot/ttssh2/trunk
  * .yml: https://ttssh2.osdn.jp/tmp/appveyor_release_bat.yml
  * Build worker image: Visual Studio 2022
  * 本当にリリースするときには repository, .yml を "trunk" から "tags/teraterm-5.0" に変更する

### 2023/08/11 の設定値

* project [trunk](https://ci.appveyor.com/project/teraterm/trunk-4t915)
  * slug: trunk-4t915
  * subversion repository: http://svn.osdn.net/svnroot/ttssh2/trunk
  * .yml: https://raw.githubusercontent.com/TeraTermProject/teraterm-mirror-gitsvn/trunk/ci_scripts/appveyor_vs2022_bat.yml
  * Build worker image: Visual Studio 2019
* project [trunk_vs2019](https://ci.appveyor.com/project/teraterm/trunk-w6yw6)
  * slug: trunk-w6yw6
  * subversion repository: http://svn.osdn.net/svnroot/ttssh2/trunk
  * .yml: https://osdn.net/projects/ttssh2/scm/svn/blobs/head/trunk/ci_scripts/appveyor_vs2019_bat.yml?export=raw
  * Build worker image: Visual Studio 2019


## AppVeyor と GitHub の連携

AppVeyor で 種類：GitHub のプロジェクトを作ったときに、GitHub の Organization に "AppVeyor" GitHub App がインストールされた。<br/>
SignPath に [appveyor.yml](https://github.com/TeraTermProject/teraterm/wiki/SignPath#appveyoryml) を読ませるためには、種類：GitHub でなければならない。

"AppVeyor" GitHub App がインストールされていると、push したとき必ず AppVeyor のビルドが走るようになった。

このような状況になっている

- AppVeyor と GitHub を連携したい
  - SignPath の Trusted Build System のため、appveyor.yml を使わせたい
  - Generic Git だと AppVeyor で文字化けするが、GitHub だと文字化けしない
- ブランチを選んだ手動ビルドをしたい
  - 連携していると、AppVeyor プロジェクトが存在するだけでビルドが始まってしまう
  - 自動ビルドを切るために GitHub Apps を Suspend すると、手動ビルドのためのソースのフェッチができない
- push 時の自動ビルドはいらないので、設定を変更したい
  - リソースを消費するので走らせたくない
  - 「github-snapshot」「github-main」「github-release」を使い分けているが、push したブランチがビルドされるので全部同じ artifact ができる

自動ビルドを無効化するために試したこと

### GitHub 側で Webhook を無効化
Organization の Settings > Webhooks > https://ci.appveyor.com/api/github-org/webhook > Edit<br/>
一番下のほうにある Active を off にして保存

- push での自動ビルドが走った（意図しない動作）
### GitHub 側で Webhook を削除
Organization の Settings > Webhooks > https://ci.appveyor.com/api/github-org/webhook > Delete

- push での自動ビルドが走った（意図しない動作）
### AppVeyor 側でビルドするブランチを制限
Settings > General > Branches to build を Only branches specified below<br/>
値に "nonexist" を入力

- push での自動ビルドが走った（意図しない動作）
  - push したブランチでビルドが始まった

### AppVeyor 側でデフォルトブランチに無効なブランチ名を指定
Settings > General > Default branch に "nonexist" を入力

- push での自動ビルドが走った（意図しない動作）
  - push したブランチでビルドが始まった
- 手動ビルドでは "nonexist" ブランチを使おうとして、存在しないのでエラーになった

### GitHub 側で AppVeyor App を Suspend
Organization の Settings > GitHub Apps > AppVeyor > Configure > Suspend

- push での自動ビルドが走らなかった（意図した動作）
- AppVeyor の手動ビルドもできなくなった（意図しない動作）

### タグがあるかないかで制御する（その1）
APPVEYOR_REPO_TAG を検知したときだけ進むように[仕込む](https://github.com/TeraTermProject/teraterm/commit/ec7551599edc8c73fb5d06734155e2d227eed94d)（ないときは終了する）

- 自動ビルドは終了する（意図した動作）
  - 終了の仕方が異常終了になる。正常終了させるのはむずかしい。（意図しない動作）
  - exit 0 では異常終了になる。return では異常終了にならないが、「同じステップの次のコマンド」また「次のステップ」が実行される（らしい）
  - push されたら必ず呼ばれて必ず異常終了する、というのは不自然
- 手動ビルドを開始すると、自動ビルドと同じところで終了する（起動してもビルドせず終了する）
- テストは、テスト用のタグを push して行う（タグは後で削除する）
- 何らかの理由で同じタグで再度ビルドしたい場合は、一度タグを削除してもう一度つける

### タグがあるかないかで制御する（その2）
appveyor.yml に `skip_non_tags: true` と記述する

- push での自動ビルドが走らなかった（意図した動作）
- 手動ビルドではビルドが走った（appveyor.yml の記述の影響を受けなかった）（意図した動作）
  - GitHub 側で（おそらく同じコミットハッシュのコミットに）ビルドが成功した失敗したかが表示される（意図はしていないが、許せなくはない）
- タグを push したときに、すべてのプロジェクトでビルドが走ると思われる（意図しない動作）