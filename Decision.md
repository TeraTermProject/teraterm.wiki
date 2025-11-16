# 決定事項

## Tera Term 5.x
### ブランチ
- main [issue 371](https://github.com/TeraTermProject/teraterm/issues/371)
  - 定期リリース用ブランチ
- stable_5_x [issue 371](https://github.com/TeraTermProject/teraterm/issues/371)
  - 安定版リリース用ブランチ
  - 5.4.x 用ブランチは stable_5_4 となる
  - main に入った大きな問題の修正を `cherry-pick -x` する
    - cf. [osdn-download/issue #13](https://github.com/TeraTermProject/osdn-download/issues/13), [issue #371](https://github.com/TeraTermProject/teraterm/issues/371#issuecomment-2436511264)
  - ライブラリは元になった定期リリースから更新しない（ライブラリにセキュリティ修正がある場合は要検討）
### 開発ツール
- ~~最新の Visual Studio [ttssh2-devel 4788](https://lists.osdn.me/mailman/private/ttssh2-devel/2021-February/004788.html), [4794](https://lists.osdn.me/mailman/private/ttssh2-devel/2021-February/004794.html)~~
  - ~~Visual Studio 2022（2023年10月現在）~~
  - ~~リリース時にプロジェクト内でバージョンを共有する [ttssh2-devel 4675](https://lists.osdn.me/mailman/private/ttssh2-devel/2020-August/004675.html), [4683](https://lists.osdn.me/mailman/private/ttssh2-devel/2020-August/004683.html), [4691](https://lists.osdn.me/mailman/private/ttssh2-devel/2020-August/004691.html)~~
- ~~最新の Windows SDK~~
  - ~~リリース時にプロジェクト内でバージョンを共有する [ttssh2-devel 4675](https://lists.osdn.me/mailman/private/ttssh2-devel/2020-August/004675.html), [4683](https://lists.osdn.me/mailman/private/ttssh2-devel/2020-August/004683.html), [4691](https://lists.osdn.me/mailman/private/ttssh2-devel/2020-August/004691.html)~~

~~リリースには AppVeyor を用いる [ttssh2-dev 665](https://osdn.net/projects/ttssh2/lists/archive/dev/2023-August/000664.html), [ttssh2-dev 670](https://osdn.net/projects/ttssh2/lists/archive/dev/2023-August/000669.html)~~<br>
~~そのため、マイナーバージョンをコントロールできない。~~

- ~~AppVeyor を用いるため、「その時点で AppVeyor にインストールされている Visual Studio マイナーバージョン」となる。 [ttssh2-dev 371](https://osdn.net/projects/ttssh2/lists/archive/dev/2022-April/000370.html), [373](https://osdn.net/projects/ttssh2/lists/archive/dev/2022-April/000372.html), [ttssh2-dev 375](https://osdn.net/projects/ttssh2/lists/archive/dev/2022-April/000374.html), [377](https://osdn.net/projects/ttssh2/lists/archive/dev/2022-April/000376.html), [ttssh2-dev 666](https://osdn.net/projects/ttssh2/lists/archive/dev/2023-August/000665.html)~~
- ~~AppVeyor を用いるため、「その時点で AppVeyor にインストールされている SDK バージョン」となる。 [ttssh2-dev 371](https://osdn.net/projects/ttssh2/lists/archive/dev/2022-April/000370.html), [373](https://osdn.net/projects/ttssh2/lists/archive/dev/2022-April/000372.html), [ttssh2-dev 375](https://osdn.net/projects/ttssh2/lists/archive/dev/2022-April/000374.html), [377](https://osdn.net/projects/ttssh2/lists/archive/dev/2022-April/000376.html), [ttssh2-dev 666](https://osdn.net/projects/ttssh2/lists/archive/dev/2023-August/000665.html)~~

リリースには GitHub Actions 用いる (issue [#504](https://github.com/TeraTermProject/teraterm/issues/504#issuecomment-3110639334))<br>
そのため、マイナーバージョンをコントロールできない。

- GitHub Actions を用いるため、「その時点の GitHub Actions Runner Image の Visual Studio マイナーバージョン」となる。
- GitHub Actions を用いるため、「その時点の GitHub Actions Runner Image の SDK マイナーバージョン」となる。
- cf. https://github.com/actions/runner-images/blob/main/images/windows/Windows2022-Readme.md

### 動作環境
- 最新の Visual Studio がサポートする Windows
  - 2019 であれば Vista-10 になる [ttssh2-devel 4788](https://lists.osdn.me/mailman/private/ttssh2-devel/2021-February/004788.html), [4794](https://lists.osdn.me/mailman/private/ttssh2-devel/2021-February/004794.html), [4795](https://lists.osdn.me/mailman/private/ttssh2-devel/2021-February/004795.html), 
   - 2022 であれば 7-になる [ttssh2-dev 112](https://osdn.net/projects/ttssh2/lists/archive/dev/2021-November/000111.html)
### プロジェクトからのリリース
- 最新の Visual Studio でビルドした1つのみ [ttssh2-devel 4757](https://lists.osdn.me/mailman/private/ttssh2-devel/2020-December/004757.html), [4759](https://lists.osdn.me/mailman/private/ttssh2-devel/2020-December/004759.html), [4769](https://lists.osdn.me/mailman/private/ttssh2-devel/2021-January/004769.html), [4770](https://lists.osdn.me/mailman/private/ttssh2-devel/2021-January/004770.html), [4771](https://lists.osdn.me/mailman/private/ttssh2-devel/2021-January/004771.html), [4773](https://lists.osdn.me/mailman/private/ttssh2-devel/2021-January/004773.html), [4776](https://lists.osdn.me/mailman/private/ttssh2-devel/2021-January/004776.html)
### リリース種類・リリース間隔
- 定期リリース [issue 371](https://github.com/TeraTermProject/teraterm/issues/371)
  - 2/8/月の年2回 [issue 23](https://github.com/TeraTermProject/teraterm/issues/23#issuecomment-1803944516)
- 安定版リリース [issue 371](https://github.com/TeraTermProject/teraterm/issues/371)
  - 直前の定期リリースに対する修正のみを含めたリリース
  - セキュリティホールや大きな不具合が見つかった場合にリリースする
### ライブラリ
- Oniguruma 最新
- PuTTY 最新 [ttssh2-devel 4748](https://lists.osdn.me/mailman/private/ttssh2-devel/2020-November/004748.html), [4759](https://lists.osdn.me/mailman/private/ttssh2-devel/2020-December/004759.html)
- LibreSSL 最新 [ttssh2-dev 169](https://osdn.net/projects/ttssh2/lists/archive/dev/2022-January/000168.html)
  - ~~LibreSSL は 3.4.x 最新で止める [ticket 45656](https://osdn.net/projects/ttssh2/ticket/45656)~~
      - 3.7.2 でビルドできるようになったので「最新」でよい
- zlib 最新
- SFMT 最新
### インストーラ作成ソフト
- Inno Setup Unicode 版の最新 [ttssh2-devel 4794](https://lists.osdn.me/mailman/private/ttssh2-devel/2021-February/004794.html)
### Cygterm+ ビルド環境
- Cygwin 最新
### コード署名
- SignPath.io (issue [#316](https://github.com/TeraTermProject/teraterm/issues/316#issuecomment-3110579329))
### 備考
- 「最新」を使うことになっているもので、最新にしたことで不具合が出た場合には協議する
- その他の開発ツール・動作環境以外のOSで動作させるためのコミットを禁止しない [ttssh2-devel 4788](https://lists.osdn.me/mailman/private/ttssh2-devel/2021-February/004788.html)

## Tera Term 4.x
### ブランチ
- 4-stable
### 開発ツール
- Visual Studio 2005
  - Windows 95 で動作させるため
- Windows Server 2003 R2 Platform SDK(Microsoft Windows SDK for Windows 7 and .NET Framework 3.5 SP1)
### 動作環境
- Windows 95 以降
### プロジェクトからのリリース
- Visual Studio 2005 でビルドした1つのみ
### リリース間隔
- 2/5/8/11月の年4回（2019年まで）
### ライブラリ
- Oniguruma 最新
- OpenSSL 1.1.1系最新（+パッチ）
  OpenSSL 1.1.1系 EOL（2023-09-11）後もそのまま [ttssh2-devel 4760](https://lists.osdn.me/mailman/private/ttssh2-devel/2020-December/004760.html), [4761](https://lists.osdn.me/mailman/private/ttssh2-devel/2020-December/004761.html), [4764](https://lists.osdn.me/mailman/private/ttssh2-devel/2020-December/004764.html)
- zlib 最新
- PuTTY 0.70
  - 0.71 は VS2005 でビルドできなかった [ttssh2-devel 3759](https://lists.osdn.me/mailman/private/ttssh2-devel/2019-May/003759.html)
- SFMT 最新
### インストーラ作成ソフト
- Inno Setup 5.x ANSI 版の最新
  - Inno Setup 5.3.0 から登場した Unicode 版は Windows 2000 以上が動作環境だったので採用を見送った https://jrsoftware.org/files/is5.5-whatsnew.htm#5.3.0
  - Inno Setup 5.5.0 からは ANSI 版も Windows 2000 以上が動作環境となった https://jrsoftware.org/files/is5.5-whatsnew.htm#5.5.0
  - 脆弱性が修正されたため Inno Setup 5.5.9 が出たタイミングでアップデートした https://jrsoftware.org/files/is5.5-whatsnew.htm#5.5.9
### Cygterm+ ビルド環境
- Cygwin 最新
### 備考
- 「最新」を使うことになっているもので、最新にしたことで不具合が出た場合には協議する


## その他細かい点
- メモリの解放
  - 動的に確保したメモリはプログラム終了時に自動的に解放されるが、できるだけ使わなくなった時点で解放する [ttssh2-dev 407](https://osdn.net/projects/ttssh2/lists/archive/dev/2022-May/000406.html)
  - 意図的に解放しないようにしているものは、コメントを書いておく [ttssh2-dev 407](https://osdn.net/projects/ttssh2/lists/archive/dev/2022-May/000406.html)
    - プログラムのウィンドウアイコン（ダイアログのアイコンではない）は、終了時に自動的に解放する [ttssh2-dev 455](https://osdn.net/projects/ttssh2/lists/archive/dev/2022-June/000454.html)
- 変更履歴には issue へのリンクを入れる [issue 472](https://github.com/TeraTermProject/teraterm/issues/472)