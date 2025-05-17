# SignPath

## SignPath のできること

- OSS 組織として登録する
- テスト証明書・リリース証明書を提供してくれる
- Artifact Configurations で、署名するファイルの設定をする
- 署名されたバイナリは "Signing Requests" (artifact 置き場) に出力される

SignPath が署名できるもの
- 単体の実行ファイル
- zip ファイル内の実行ファイル
- msi ファイル内の実行ファイルと msi ファイル

## AppVeyor

AppVeyor と連携する[サンプル](https://about.signpath.io/documentation/trusted-build-systems/appveyor#setup)を見ると、artifacts の後の deploy で署名を呼んでいる。
ポータブル.zip 内の実行ファイルは署名できると思うが、インストーラ.exe に含まれる各実行ファイルは署名できない。

調査中

## GitHub Action との連携

調査中