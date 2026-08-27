# Python のパッケージング

## pip と Python のビルド

### pip

Python のパッケージインストーラ。`pip install .` は
「カレントディレクトリのパッケージをビルドしてインストールする」。

### wheel (`.whl`)

**ビルド済み Python パッケージの配布形式。**
`pip install` は内部で一度 wheel を作り、それを展開して配置する。
ログの `Building wheel for isce3` はこの工程。

### pyproject.toml

Python パッケージの設定ファイル。**ビルド方法をここで宣言する。**

ISCE3 のものは短い:

```toml
[build-system]
requires = ["scikit-build-core"]
build-backend = "scikit_build_core.build"
```

「ビルドには scikit-build-core を使う」という宣言。

**重要**: ISCE3 の `pyproject.toml` には `dependencies` の記述が**ない**。
つまり `pip install .` は numpy や gdal を入れてくれない。
先に conda で環境を作る必要があるのはこのため。

### scikit-build-core

**pip と CMake の橋渡しをする部品。**
`pip install .` と打つと、裏で CMake を呼んでビルドし、結果を wheel に詰める。

CMake 変数を渡したいときはこう書く:

```bash
pip install . -C cmake.define.WITH_CUDA=OFF
```

`-C` は設定を渡すオプションで、`cmake.define.<変数>` が
CMake の `-D<変数>` に対応する。

### editable インストール

`pip install -e .` の形式。ソースを直接参照するので、
編集しても再インストール不要になる（純 Python の場合）。

ただし ISCE3 は C++ のコンパイルが要るので、**editable でも C++ の変更には再ビルドが必要**。
結局 CMake 直叩きのほうが扱いやすい。


## 関連ページ

- [[CMake|CMake]]
- [[Python バインディング|Python-Bindings]]
- [[conda|Conda]]
