# プロジェクトWebサイトの更新手順

## プロジェクトWebサイトの構成
- プロジェクトのWebサイトは https://teratermproject.github.io/ です。
- プロジェクトのWebサイトは https://github.com/TeraTermProject/TeraTermProject.github.io で管理されています。
- Webサイトのコンテンツは https://github.com/TeraTermProject/web で管理されています。
  - コンテンツは自動的に TeraTermProject/TeraTermProject.github.io へコピーされます。
- オンラインマニュアルは、ヘルプ用の https://github.com/TeraTermProject/teraterm/main/doc の en, ja、https://github.com/TeraTermProject/teraterm/4-stable/doc の en,ja が元になっています。
  - これも自動的に TeraTermProject/TeraTermProject.github.io へコピーされます。

```
+--------------------------+
| TeraTermProject/web      |
|   [git repository] ---------------+
|     main/                |        |
+--------------------------+        |
                                    |
+--------------------------+        |
| TeraTermProject/teraterm |        |
|   [git repository] ---------------+
|     main/doc/ja          |        |
|     main/doc/en          |        |
|     4-stable/doc/en      |        |
|     4-stable/doc/ja      |        |
+--------------------------+        |
                                    |
+--------------------------------+  |
| TeraTermProject/update_website |  |
|   [workflow]                   |  |
|     git clone <-------------------+
|     copy                       |
|     convert to utf8            |
|     git push --------------------------------+
|                                |             |
+--------------------------------+             |
                                               |
+-------------------------------------------+  |
| TeraTermProject/TeraTermProject.github.io |  |
|   [git repository     ] <--------------------+
|     /                                     | https://teratermproject.github.io/
|     /manual/5/en                          |
|     /manual/5/ja                          |
|     /manual/4/en                          |
|     /manual/4/ja                          |
+-------------------------------------------+
```


## 更新手順

- https://github.com/TeraTermProject/web または https://github.com/TeraTermProject/teraterm/main/doc を修正します。
- 毎日 Action により自動更新されます cf. https://github.com/TeraTermProject/update_website/blob/main/.github/workflows/update_website.yml
  - または https://github.com/TeraTermProject/update_website/actions/workflows/update_website.yml からワークフローを実行します。
