# Ninja / Make / ccache

## Ninja / Make

CMake が生成した手順書を実行するツール。**ビルドを実際に走らせるのはこちら。**

| | 特徴 |
|---|---|
| **Make** | 古くからある定番 |
| **Ninja** | 速度重視。大規模プロジェクトでは体感差が出る |

ISCE3 のドキュメントは Ninja を推奨している。

```bash
cmake --build ~/isce3-build -j8   # CMake 経由で ninja を呼ぶ（推奨）
ninja -C ~/isce3-build            # 直接呼んでもよい
```


## ccache

**コンパイル結果をキャッシュするツール。**

同じソースを同じオプションでコンパイルしようとしたとき、
前回の結果を使い回して翻訳を丸ごと省略する。
ブランチを行き来する開発では効果が大きい。

ISCE3 の `CMakeLists.txt` は **PATH に ccache があれば自動で使う**。
configure のログに出ていた

```
-- Using ccache: /home/rindguitar/miniforge3/envs/isce3/bin/ccache
```

がその証拠。

注意: **オプションが変わると別物とみなされる。**
`-ffp-contract=off` を足した検証ビルドで ccache が効かなかったのはこのため。


## 関連ページ

- [[CMake|CMake]]
- [[ビルドの全体像|Build-Overview]]
