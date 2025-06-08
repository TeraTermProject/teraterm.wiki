# CI/CD tool

## AppVeyor

| | [github-snapshot](https://ci.appveyor.com/project/teraterm/github-snapshot) | [github-main](https://ci.appveyor.com/project/teraterm/github-main) | [github-release](https://ci.appveyor.com/project/teraterm/github-release) |
|-|-|-|-|
| 目的 | 開発中ブランチのテスト | mainがビルドできる状態かの確認 | リリース |
| 実行 | 手動(*1) | 手動(*1) | 手動(*1) |
| CD | しない | しない | しない |

*1 Generic Git であるため

## GitHub Actions

| | [Build installer](https://github.com/TeraTermProject/teraterm/actions/workflows/msbuild.yml) |
|-|-|
| 目的 | [お試し](https://github.com/TeraTermProject/teraterm/pull/484) |
| 実行 | 自動（push/PR作成 のたび） |
| CD | しない |
