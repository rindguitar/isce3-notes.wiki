# 依存の取得方法

## 依存の取得方法

### `ISCE3_FETCH_DEPS`

ISCE3 が「依存ライブラリを自分でネットから取ってくるか」を決める設定。

| 状況 | 既定値 | 意味 |
|---|---|---|
| `pip install .` 経由 | `OFF` | conda に入っているものを使う |
| CMake 直叩き | **`ON`** | **ネットから取り直す** |

直叩きに移行したとき `-DISCE3_FETCH_DEPS=OFF` を明示したのは、
せっかく `eigen<4` に揃えた conda の Eigen を無視されないため。

### `cmake_dependent_option` の落とし穴

```cmake
cmake_dependent_option(ISCE3_FETCH_EIGEN "..." ON "ISCE3_FETCH_DEPS" OFF)
```

「`ISCE3_FETCH_DEPS` が真なら既定 ON、**偽なら強制的に OFF**」という意味。

つまり `ISCE3_FETCH_DEPS=OFF` の状態で `ISCE3_FETCH_EIGEN=ON` を指定しても**無視される**。
個別に有効化することはできない。

## 関連ページ

- [[CMake|CMake]]
- [[conda|Conda]]
- [[ビルドの全体像|Build-Overview]]
