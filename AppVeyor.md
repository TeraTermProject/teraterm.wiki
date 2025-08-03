# AppVeyor

## AppVeyor のできること

- プロジェクトを設定する
  - ソースを持ってくる GitHub リポジトリを指定できる
  - ビルドするブランチを指定できる
- ビルドする
- ビルドの成果物を AppVeyor のビルドの artifacts に出力する

## AppVeyor プロジェクトの使い分け

"Default branch" と "Custom configuration .yml file name" に、そのときリリースしたいタグを指定してビルドする<br>
タグ名に # を使っている場合は、yml を指定する URL では %23 にしないといけないので注意すること

* project [snapshot](https://ci.appveyor.com/project/teraterm/snapshot)
  * ブランチのsnapshot作成用
    * "Default branch" と "Custom configuration .yml file name" を、チェックしたいブランチ名に変えてビルドする
    * ブランチを切って修正をし、ビルドした artifacts の URL (ビルド番号のあるもの。[こう](https://ci.appveyor.com/project/teraterm/github-snapshot/build/artifacts) ではなく [こう](https://ci.appveyor.com/project/teraterm/github-snapshot/builds/48432445)) を issue に書くと、修正チェックをお願いしやすい
  * type: GitHub
  * Git repository: https://github.com/TeraTermProject/teraterm.git
  * image: Visual Studio 2022
  * Default branch: ビルドしたいブランチを随時制定する (例 #2-move_to_github)
  * yml: ci_scripts/appveyor_vs2022_bat.yml
* project [main](https://ci.appveyor.com/project/teraterm/main)
  * mainがビルドできる状態かの確認用
  * type: GitHub
  * Git repository: https://github.com/TeraTermProject/teraterm.git
  * image: Visual Studio 2022
  * Default branch: main
  * yml: ci_scripts/appveyor_vs2022_bat.yml
* project [release](https://ci.appveyor.com/project/teraterm/release)
  * リリース用
  * type: GitHub
  * Git repository: https://github.com/TeraTermProject/teraterm.git
  * image: Visual Studio 2022
  * Default branch: (例 v5.0)
  * yml: ci_scripts/appveyor_release_bat.yml


## メモ
* git clone する前に yml ファイルを読み込ませることができる
  * `Custom configuration .yml file name` を指定するか、指定しないと "appveyor.yml" が使われる
  * 指定しなかったとき、type が GitHub だとリポジトリの appveyor.yml を取りにいく。Generic Git だと取りに行かない。
* UI でも yml ファイルでも動作を指定できるので、どちらが使用されるか注意が必要
  * UI の設定で Build worker image が `Visual Studio 2019` でも、yml の `Visual Studio 2022` が使われる
  * 自動ビルドだと .yml が使われていそう
  * 手動ビルドだと UI の設定が使われていそう


## 過去の設定

### 2025/06/10 の設定値

残してはある。Genric Gitだとコミットメッセージが文字化けする。

* project [github-snapshot](https://ci.appveyor.com/project/teraterm/github-snapshot)
  * ブランチのsnapshot作成用
    * "Default branch" と "Custom configuration .yml file name" を、チェックしたいブランチ名に変えてビルドする
    * ブランチを切って修正をし、ビルドした artifacts の URL (ビルド番号のあるもの。[こう](https://ci.appveyor.com/project/teraterm/github-snapshot/build/artifacts) ではなく [こう](https://ci.appveyor.com/project/teraterm/github-snapshot/builds/48432445)) を issue に書くと、修正チェックをお願いしやすい
  * type: Generic Git
  * Git repository: https://github.com/TeraTermProject/teraterm.git
  * image: Visual Studio 2022
  * Default branch: ビルドしたいブランチを随時制定する (例 #2-move_to_github)
  * yml: ci_scripts/appveyor_vs2022_bat.yml
* project [github-main](https://ci.appveyor.com/project/teraterm/github-main)
  * mainがビルドできる状態かの確認用
  * type: Generic Git
  * Git repository: https://github.com/TeraTermProject/teraterm.git
  * image: Visual Studio 2022
  * Default branch: main
  * yml: ci_scripts/appveyor_vs2022_bat.yml
* project [github-release](https://ci.appveyor.com/project/teraterm/github-release)
  * リリース用
  * type: Generic Git
  * Git repository: https://github.com/TeraTermProject/teraterm.git
  * image: Visual Studio 2022
  * Default branch: (例 v5.0)
  * yml: ci_scripts/appveyor_release_bat.yml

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
