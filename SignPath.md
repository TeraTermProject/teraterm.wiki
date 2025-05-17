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

#### appveyor.yml
> The build configuration must be stored in the root directory under the name appveyor.yml or .appveyor.yml (no custom name is allowed to be set under Project settings and Custom configuration .yml file name)

とあるが、プロジェクトの `Custom configuration .yml file name` の指定を削除したらまともにビルドできない。ビルドするブランチの root に appveyor.yml を置いても、main の root の appveyor.yml に置いても[失敗する](https://ci.appveyor.com/project/teraterm/github-snapshot/builds/52073690)。yml は git clone する前に必要なはずだが、git clone の前に取りに行っているわけではなさそう。

アカウント（プロジェクトではない）の Global YAML を設定したら設定が反映されてビルドが始まるが、[失敗する](https://ci.appveyor.com/project/teraterm/github-snapshot/builds/52073704)。

## GitHub Action との連携

GtiHub Action の Artifact は zip される。インストーラ.exe も ポータブル.zip も zip される。
SignPath が「zipファイルの中のzipファイルの中の実行ファイル」を署名できるかはわからない。
