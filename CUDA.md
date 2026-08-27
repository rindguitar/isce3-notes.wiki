# CUDA

## CUDA

NVIDIA GPU 用の C++ 拡張。`nvcc` というコンパイラで翻訳する。

| 用語 | 意味 |
|---|---|
| **nvcc** | CUDA のコンパイラ |
| **ホストコンパイラ** | nvcc が内部で使う通常の C++ コンパイラ。`CUDAHOSTCXX` で指定 |
| **Compute Capability (CC)** | GPU の世代を表す番号。手元の GTX 1060 は **6.1** |
| **VRAM** | GPU 側のメモリ。手元は 6 GB |

nvcc は**ホストコンパイラのバージョンに厳しい**。
CUDA 12.0 が対応する GCC は 12.x までで、手元の環境（GCC 13 / 15）は範囲外。
今回 CUDA ビルドを見送った理由がこれ。

ISCE3 の `WITH_CUDA` は既定が `Auto` で、
**nvcc が見つかると勝手に CUDA ビルドに切り替わる**。
今回は `-DWITH_CUDA=OFF` で明示的に止めた。

## 関連ページ

- [[C++ の基礎|Cpp-Basics]]
- [[Python バインディング|Python-Bindings]]
- [[ビルドの全体像|Build-Overview]]
