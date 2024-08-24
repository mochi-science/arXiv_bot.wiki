# pyenvとは
Pythonのバージョン管理ツール。簡単にインタプリタのバージョン変更が可能。

# インストール方法

## Windowsへのインストール方法

以下の記事がわかりやすかったので参考にして入れてみる

[【pyenv-win】pyenv のインストールと実行 - Qiita](https://qiita.com/probabilityhill/items/9a22f395a1e93206c846)

エラーで **デジタル署名されていません。** と表示されたらこれを試す

[【pyenv】このエラーが出たとき→「デジタル署名されていません。このスクリプトは現在のシステムでは実行できません。」 - Qiita](https://qiita.com/sugimochi_1019/items/7be532081fc51992993f)

## Macへのインストール方法

[[mac] pyenvを使った、pythonのinstall](https://zenn.dev/kenghaya/articles/9f07914156fab5)

## Linuxへのインストール方法

[Ubuntuにpyenvをインストール](https://zenn.dev/hr0t15/articles/8ae3564bde2cce)

# 使い方（チートシート）

- `pyenv update`：検出可能なPythonのバージョンリストを更新
- `pyenv install -l` ：pyenvのサポートしているPythonのリストを表示
- `pyenv version` ：pyenvで使用している**Pythonのバージョン**を表示
- `pyenv versions` ：pyenvでインストールされている**Pythonのバージョンリスト**を表示
- `pyenv install <version>` ：Pythonの任意versionをインストール
- `pyenv global <version>` ：Pythonの任意versionをglobal環境として設定
- `pyenv local <version>` ：Pythonの任意versionをlocal環境として設定
- `pyenv unintall <version>` ：Pythonの任意versionをアンインストール