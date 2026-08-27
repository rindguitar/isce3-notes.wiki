# C++ の基礎

## C++ の基礎

### コンパイル型言語である

Python は書いたテキストをその場で解釈して実行する（インタプリタ型）。
C++ は違い、**実行する前に機械語へ翻訳する工程が必要**。これがコンパイル。

```
ソースコード (.cpp) → [コンパイル] → 機械語 (.o) → [リンク] → 実行可能ファイル / ライブラリ
```

今回 `cmake --build` に 15〜40 分かかったのは、この翻訳作業をしていたため。
Python なら不要な工程で、C++ を使う代償にあたる。

### ヘッダファイルとソースファイル

| 拡張子 | 呼び方 | 中身 |
|---|---|---|
| `.h` / `.hpp` | ヘッダ | **宣言**。「こういう関数がある」という目録 |
| `.cpp` | ソース | **定義**。関数の中身の実装 |
| `.cu` | CUDA ソース | GPU 用のコード |

今回読んだ `cxx/isce3/geometry/geometry.h` はヘッダで、
`slantRangeFromLookVec` という関数が「こういう引数を取る」とだけ書いてあった。

```cpp
double slantRangeFromLookVec(const isce3::core::Vec3& pos,
        const isce3::core::Vec3& lkvec,
        const isce3::core::Ellipsoid& ellips = {});
```

`double` が戻り値の型、`const ...&` が引数。`= {}` は既定値。

### ヘッダオンリーライブラリ

**ヘッダファイルだけで構成され、リンクが不要なライブラリ。**
使う側が `#include` するだけで済む。

今回関係したもの:

- **Eigen** — 線形代数（ベクトル・行列計算）
- **pybind11** — Python バインディング作成用

「ヘッダオンリーだから**ビルド時にしか要らない**」という性質が重要だった。
pybind11 を 2.x に下げたとき**再ビルドが必要**だったのはこのため。
実行時に差し替えることはできない。

### 名前空間 (namespace)

名前の衝突を防ぐ仕切り。`::` で区切る。

```cpp
isce3::core::Vec3
```

これは「`isce3` の中の `core` の中の `Vec3`」という意味。
Python の `isce3.core.Vec3` と同じ発想。

### テンプレート

**型を後から決められる仕組み。** 同じコードを `int` 用にも `double` 用にも使い回せる。

```cpp
template<int N, typename T>
class Vector : public Eigen::Matrix<T, N, 1> {
```

これは「`N` 個の `T` 型を持つベクトル」という設計図で、
`Vector<3, double>` と書くと「double 3 個のベクトル」が作られる。

`: public Eigen::Matrix<...>` の部分は**継承**で、
「Eigen の行列型を土台にして、その上に作る」という意味。
今回 `pntintersect` が失敗した原因は、まさにこの「継承している」という点にあった。
pybind11 3.x が「Eigen そのもの」は認識できても「Eigen を継承したもの」を
認識できていなかった。

### C++17

C++ の言語仕様のバージョン。2017 年版。ISCE3 はこれ以降を要求する。
コンパイラが古いと使えない機能があるため、`CMakeLists.txt` が起動時に確認している。

### ABI (Application Binary Interface)

**コンパイル済みのもの同士が噛み合うための約束事。**
関数の呼び方、構造体のメモリ配置など。

コンパイラのバージョンを変えると ABI が変わることがあり、
そうなると既存のライブラリと繋がらなくなる。
「GCC を下げたらフル再ビルドが必要」なのはこのため。


## 関連ページ

- [[未定義動作と最適化|Undefined-Behavior]]
- [[Python バインディング|Python-Bindings]]
- [[CUDA|CUDA]]
- [[ビルドの全体像|Build-Overview]]
