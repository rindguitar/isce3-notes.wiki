# Python バインディング

## なぜ ISCE3 は 2 つの言語で書かれているのか

ISCE3 は **C++ で計算し、Python から操作する**構造になっている。

| | 役割 | 理由 |
|---|---|---|
| **C++** | 実際の数値計算（画像処理、幾何計算、信号処理） | 速い。SAR データは巨大なので、速度が実用性を左右する |
| **Python** | 処理の組み立て、設定の読み込み、ワークフロー | 書きやすい。試行錯誤が速い |
| **CUDA** | C++ の一部を GPU で動かす版 | さらに速い。ただし NVIDIA GPU が要る |

「Python から `import isce3` して使う」と言っても、**中身の重い処理は C++ で動いている**。
Python は指示を出しているだけ。


## Python 側

### バインディング (binding)

**C++ の関数を Python から呼べるようにする接着剤。**

C++ と Python はデータの持ち方が全く違う。
Python の `numpy` 配列と C++ の `Eigen::Matrix` は別物なので、
呼び出しのたびに変換が要る。この変換を書いたものがバインディング。

ISCE3 は **pybind11** を使っている。書き方はこうなる:

```cpp
m.def("slantrange_from_lookvec", &geom::slantRangeFromLookVec,
        py::arg("pos"), py::arg("lkvec"), ...);
```

「`slantrange_from_lookvec` という名前で、C++ の
`slantRangeFromLookVec` を Python に公開する」という意味。

### 型変換器 (type caster)

pybind11 が「Python のこの型 ↔ C++ のこの型」を変換する部品。
numpy 配列 ↔ Eigen ベクトルの変換器は `#include <pybind11/eigen.h>` で入る。

今回のエラー

```
1. (pos: isce3::core::Vector<3, double>, ...)
```

で `pos` が **C++ の生の型名のまま表示された**のは、
「この型の変換器が見つからない」というサイン。
変換器が効いていれば `numpy.ndarray[numpy.float64[3,1]]` のように
Python 側の型名で表示される。

**エラーメッセージの型名の書き方で、変換器が効いているか判別できる。**

### `isce3.ext.isce3`

`isce3.__init__.py` からたどれる `isce3.ext.isce3` は、
**C++ で書かれた拡張モジュール本体**（`.so` ファイル）。
純粋な Python コードではない。


## 関連ページ

- [[C++ の基礎|Cpp-Basics]]
- [[CUDA|CUDA]]
- [[ISCE3 のサブモジュール|ISCE3-Submodules]]
