# ビルドの全体像

## 全体の流れ

```mermaid
flowchart LR
    ENV["conda 環境 isce3<br/>依存を揃える"]
    SRC["ソース<br/>~/isce3"]
    CONF["構成<br/>cmake -S -B"]
    BUILD["ビルドツリー<br/>~/isce3-build"]
    INST["インストール<br/>cmake --install"]
    TEST["テスト<br/>ctest 基準 235/237"]
    PY["Python から使う<br/>import isce3"]

    SRC --> CONF
    ENV --> CONF
    CONF --> BUILD
    BUILD --> TEST
    BUILD --> INST
    INST --> PY
```

`ctest` はビルドツリー（`~/isce3-build`）に対して走る。
**`pip install .` だとビルドツリーが残らないのでテストできない**（→ `decisions.md`）。


## そもそもビルドとは

**ソースコード（人間が読む文字列）を、実行できる形に変換する作業全体。**

```
[1] .cpp を 1 個ずつ機械語に翻訳            → コンパイル
[2] 翻訳結果を繋ぎ合わせて 1 個にまとめる    → リンク
[3] 完成物を所定の場所へ配置                → インストール
```

ISCE3 は `.cpp` が数百個あるので、[1] を数百回繰り返す。これがビルド時間の正体。

### コンパイル (compile)

`.cpp` 1 個を `.o`（オブジェクトファイル）1 個に翻訳する。
ファイル単位で独立しているので、**並列実行できる**。
`-j8` はこれを 8 個同時にやるという指定（CPU が 8 コアなので 8）。

### リンク (link)

バラバラの `.o` を繋いで、ライブラリや実行ファイルにする。
「A.cpp が呼んでいる関数 f の実体は B.o の中にある」という対応付けをする作業。

### 差分ビルド (incremental build)

**変更されたファイルだけを再コンパイルする**仕組み。
1 個直したら 1 個だけ翻訳し直せばよいので、2 回目以降は劇的に速い。

`pip install .` を捨てて CMake 直叩きに移行した最大の理由がこれ。
`pip install .` は毎回一時ディレクトリで作り直すので差分が効かない。


## ライブラリの種類

| 種類 | 拡張子 | 説明 |
|---|---|---|
| **静的ライブラリ** | `.a` | 実行ファイルの中に埋め込まれる |
| **共有ライブラリ** | `.so` | 実行時に別ファイルとして読み込まれる。Windows の `.dll` に相当 |
| **ヘッダオンリー** | `.h` のみ | コンパイル時に取り込まれるだけ。実体ファイルなし |

ISCE3 本体は `.so` として `~/isce3-build/install/lib/` に置かれる。
実行時にこれを見つけられないと動かないので、`LD_LIBRARY_PATH` の設定が必要になる
（→ [[環境変数と activate フック|Environment-Variables]]）。


## ソース・ビルド・インストール先は別物（確認済み: 2026-09-10）

CMake を使うと**場所が 3 つ**になる。混同すると「直したはずなのに変わらない」が起きる。

| 場所 | 中身 | 作るコマンド |
|---|---|---|
| ソース | git 管理下のコード | `git` |
| ビルドディレクトリ | 中間生成物・テストの実行場所 | `cmake -S … -B …` / `cmake --build` |
| **インストール先** | **実際に読み込まれるもの**（`.so` と `.py` の複製） | `cmake --install` |

```mermaid
flowchart LR
    SRC["ソース<br/>（git の HEAD）"]
    BUILD["ビルド生成物"]
    INST["インストール先"]
    PY["import して使う"]

    SRC -->|"cmake -S -B<br/>（configure）"| BUILD
    SRC -->|"cmake --build"| BUILD
    BUILD -->|"cmake --install"| INST
    INST -->|"PYTHONPATH / LD_LIBRARY_PATH"| PY
```

**`import` が読むのはインストール先だけ。** ソースを直接読んでいるわけではない。
ビルドディレクトリの目印は **`CMakeCache.txt`** がある場所。

### ⚠️ 版名は configure 時に確定する

`0.26.0-dev+<コミットハッシュ>` のようにハッシュが付く場合、それは
**最後に configure したときの HEAD** を指す。**最後にビルドしたソースとは限らない。**

### ⚠️ 更新時刻（mtime）は当てにならない

`cmake --install` は**ソース側の更新時刻を保持する**ので、
インストール先のほうが古く見えることがある。**中身で比べる。**

```bash
diff -rq <インストール先> <ソース>
md5sum <インストール先のファイル> <ソースのファイル>
```

## 関連ページ

- [[CMake|CMake]]
- [[Ninja / Make / ccache|Ninja-Make-Ccache]]
- [[Python のパッケージング|Python-Packaging]]
- [[テストの全体像|Testing-Overview]]
