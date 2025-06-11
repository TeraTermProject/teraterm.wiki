# CI/CD tool

## AppVeyor

| | [github-snapshot](https://ci.appveyor.com/project/teraterm/github-snapshot) | [github-main](https://ci.appveyor.com/project/teraterm/github-main) | [github-release](https://ci.appveyor.com/project/teraterm/github-release) |
|-|-|-|-|
| 目的 | 開発中ブランチのテスト | mainがビルドできる状態かの確認 | リリース |
| 種類 | Generic Git | <- | <- |
| プロジェクト設定<br>ブランチ | 手動ビルド用に指定 | 手動ビルド用に指定 | "main" |
| プロジェクト設定<br>yml | "ci_scripts/appveyor_vs2022_bat.yml" | "ci_scripts/appveyor_vs2022_bat.yml" | "ci_scripts/appveyor_vs2022_bat.yml" |
| 手動実行 | 設定したブランチで実行 | 設定したブランチで実行 | 設定したブランチで実行 |
| 自動実行 | - | - | - |
| CD | しない | <- | <- |

| | [snapshot](https://ci.appveyor.com/project/teraterm/snapshot) | [main](https://ci.appveyor.com/project/teraterm/main) |
|-|-|-|
| 目的 | 開発中ブランチのテスト | mainがビルドできる状態かの確認 |
| 種類 | GitHub | <- |
| プロジェクト設定<br>ブランチ | 手動ビルド用に指定 | "main" |
| プロジェクト設定<br>yml | "ci_scripts/appveyor_vs2022_snapshot.yml"<br>"main"ブランチを除外 | "ci_scripts/appveyor_vs2022_main.yml"<br>"main"ブランチのみ許可 |
| 手動ビルド | 設定したブランチで実行*1 | 設定したブランチで実行*1 |
| 自動ビルド | pushしたブランチでビルドが開始される*2<br>ymlの指定により"main"はストップする | pushしたブランチでビルドが開始される*2<br>ymlの指定により"main"以外はストップする |
| CD | しない | <- |

*1 yml で指定したブランチのホワイトリスト・ブラックリストは、手動ビルドでは無視される<br>
*2 プロジェクト設定のブランチ（手動実行用に指定したもの）は、自動ビルドでは無視される

## GitHub Actions

| | [Build installer](https://github.com/TeraTermProject/teraterm/actions/workflows/msbuild.yml) |
|-|-|
| 目的 | [お試し](https://github.com/TeraTermProject/teraterm/pull/484) |
| 実行 | 自動（push/PR作成 のたび） |
| CD | しない |
