# インストール方法

## Windows

[Poetryをwindows10にinstallしてみた](https://zenn.dev/pejpo/articles/5080662546764c)

- 環境変数設定時の注意点
    - そもそも、コマンドでインストールするとプロンプトに英語で「C:\Users\…\Scriptsをパスとして設定して」と案内が出てきます。これに従えばいいと思います。

## Mac

[pythonのパッケージ管理でpoetryを使ってみる（brewでinstall）](https://zenn.dev/uchitaka/articles/37fa8c7bee50a6)

# 使い方

## 設定

- `poetry config —list`：設定項目一覧を表示
- `poetry config <項目名> <値>` ：設定の変更

## プロジェクトの作成

- `poetry new <プロジェクト名> --name <PJ内のディレクトリ名>` ：指定したプロジェクト名でプロジェクトを作成

```python
# poetry new example_pj --name example_app と入力したときの例
example_pj
├─pyproject.toml
├─README.md
├─example_app
│ └─__init__.py
└─tests
  └─__init__.py
```

## プロジェクトにパッケージを追加

- `poetry add <パッケージ名>` ：指定したパッケージをインストール。`pip install`と同じ。pipと同じサーバなので[[pypi](https://pypi.org/)](https://pypi.org/)から確認しつつ入れることが可能。
- インストールが完了すると、`pyproject.toml`が以下のように変化している。（例は`tqdm`、`pandas`、`lightgbm`をインストールした場合）

```python
[tool.poetry]
name = "app"
version = "0.1.0"
description = ""
authors = [<自動で入る>]
readme = "README.md"

[tool.poetry.dependencies]
python = "^3.12"
tqdm = "^4.66.5"
pandas = "^2.2.2"
lightgbm = "^4.5.0"

[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"
```

- `poetry remove <パッケージ名>` ：パッケージを削除
- `poetry install` ：まだプロジェクトにインストールされていない、pyproject.tomlに書かれているパッケージをインストール
    - `pyproject.toml changed significantly since poetry.lock was last generated. Run poetry lock [--no-update] to fix the lock file.`
        - このエラーが発生したら、 `poetry lock --no-update` を使い、`poetry.lock`を更新する必要がある
- `poetry update` ：プロジェクトにインストールされているパッケージの更新

## Pythonの実行

### Pythonファイルの場合

- vscodeで実行する場合はPythonインタプリタをPoetryで起動している仮想環境にする必要がある。
- 仮想環境系のコマンド
    - `poetry env use python`：環境を立ち上げる
    - `poetry env list` ：立ち上げている環境の一覧を確認
    - `poetry env remove <仮想環境名>`  ：環境の削除
- そのまま実行ボタンからできる。

### Poetryを使った実行

- 上記のディレクトリ構造をもとに説明。
- `exmaple_app`ディレクトリに、`main.py`として以下のコードを追加。

```python
import pandas as pd

def main():
        data = [[1, 2, 3],
                [4, 5, 6],
                [7, 8, 9]]

        df_data = pd.DataFrame(data, columns=["A", "B", "C"])
        print(df_data)
```

- 同じディレクトリの`__init__.py`に以下を追加。

```python
from project01.main import *

__version__ = '0.1.0'
```

- `pyproject.toml`に以下を追加

```python
[tool.poetry.scripts]
start = "project01:main"
```

- 最後に`poetry run start`コマンドを実行する。

参考：[Windows 10 で Python のインストールから Poetry と pyenv の利用](https://qiita.com/kerobot/items/3f4064d5174676080585)