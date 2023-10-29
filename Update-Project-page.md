# プロジェクトページの更新手順

プロジェクトページのコンテンツ（一部を除く）は、SVN リポジトリ [trunk/doc/web/](https://osdn.net/projects/ttssh2/scm/svn/tree/head/trunk/doc/web/) で管理されています。

プロジェクトページは、SVN リポジトリをチェックアウトした作業コピーになっています。

## 更新手順

- 更新者は trunk/doc/web/（を含むソースツリー）をローカルにチェックアウトし、修正してコミットします
- プロジェクトページに反映するには、シェルサーバ（shell.osdn.net）にログインし、アップデートします
- "# manual" 以降も実行するとマニュアルもアップデートします

```
cd /home/groups/t/tt/ttssh2/htdocs
umask 002
svn update
# manual
pushd manual/5/ja
svn update
popd
pushd manual/5/en
svn update
popd
```

## スクリプトを使ったマニュアルの更新

マニュアルだけを更新するスクリプト(カレントフォルダはどこで実行しても大丈夫です)

```
/home/groups/t/tt/ttssh2/bin/manual-checkout.sh
```

## 参照

- シェルサーバへのログインについては[シェルサーバーが提供するサービスとその利用方法](https://osdn.net/docs/ShellServer)を参照
