# CMake

## CMake

### 何をするものか

**ビルドの手順書を生成するツール。** CMake 自体はコンパイルしない。

```
CMakeLists.txt  →  [cmake]  →  build.ninja  →  [ninja]  →  実際のビルド
（設計図）                      （手順書）
```

なぜ 2 段階かというと、環境ごとに事情が違うため。
「Eigen はどこにある？」「コンパイラは何？」を調べてから手順書を作る必要がある。
この調査工程が **configure（構成）**。

### 今回使ったコマンド

```bash
cmake -S ~/isce3 -B ~/isce3-build -G Ninja \
  -DISCE3_FETCH_DEPS=OFF \
  -DWITH_CUDA=OFF \
  -DCMAKE_INSTALL_PREFIX=$HOME/isce3-build/install
```

| 部分 | 意味 |
|---|---|
| `-S ~/isce3` | **S**ource。ソースがどこにあるか |
| `-B ~/isce3-build` | **B**uild。作業場所をどこにするか |
| `-G Ninja` | **G**enerator。どの形式の手順書を作るか |
| `-D<名前>=<値>` | **D**efine。CMake 変数を設定する |

`-S` と `-B` を分けられるので、**ビルド場所をリポジトリの外に置けた**。
これで `~/isce3` を汚さずに済んだ。

### アウトオブソースビルド (out-of-source build)

**ソースとは別のディレクトリでビルドすること。** 逆はインソースビルド。

ISCE3 は `AssureOutOfSourceBuilds()` でインソースビルドを**明示的に拒否**する。
ソースディレクトリが中間生成物で埋まると、git で管理しづらくなるため。

### CMakeCache.txt

configure の結果を記録したファイル。ビルドディレクトリの中にある。
一度指定した `-D` の値はここに保存され、次回から省略できる。

逆に言うと、**一度設定した値は消さない限り残る**。
おかしくなったらビルドディレクトリごと消して作り直すのが早い。

### `find_package`

「Eigen はどこ？」を探す仕組み。今回のビルド失敗はここで起きた。

```
find_package(Eigen3 3.3.7)
```

「Eigen3 のバージョン 3.3.7 以上を探す」という意味だが、
互換性の判定方法はライブラリ側が決める。
Eigen は「**メジャーバージョンが一致すること**」を条件にしているため、
5.0.1 は 3.3.7 の要求を満たさないと判定された。

**数値の大小ではなくメジャーバージョンの一致**という点が重要。

### 主な CMake 変数

| 変数 | 意味 |
|---|---|
| `CMAKE_BUILD_TYPE` | `Debug` / `Release` / `RelWithDebInfo`。最適化の強さ |
| `CMAKE_INSTALL_PREFIX` | インストール先のルート |
| `CMAKE_CXX_FLAGS` | コンパイラに直接渡す追加オプション |

`RelWithDebInfo` は「最適化あり + デバッグ情報あり」。ISCE3 の既定値。


## 関連ページ

- [[ビルドの全体像|Build-Overview]]
- [[Ninja / Make / ccache|Ninja-Make-Ccache]]
- [[依存の取得方法|Dependency-Fetching]]
