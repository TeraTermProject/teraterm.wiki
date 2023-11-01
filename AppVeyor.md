# AppVeyor

## AppVeyor プロジェクトの使い分け

### github-snapshot

ブランチ用

ブランチを切って修正をし、ビルドした artifacts の URL (ビルド番号のあるもの) を issue に書くと、修正チェックをお願いしやすい

- slug: snapshot
- image: Visual Studio 2022
- Default branch: #2-move_to_github
- yml: ci_scripts/appveyor_vs2022_bat.yml

"Default branch" と "Custom configuration .yml file name" に、チェックしたいブランチ名を入れてビルドする

### [github-main](https://ci.appveyor.com/project/teraterm/github-main)

mainがビルドできる状態かの確認用

- slug: main
- image: Visual Studio 2022
- Default branch: main
- yml: ci_scripts/appveyor_vs2022_bat.yml

### github-release

リリース用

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
