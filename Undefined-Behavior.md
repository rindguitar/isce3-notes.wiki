# 未定義動作と最適化

## 未定義動作 (UB / Undefined Behavior)

**C++ の規格が「こう書いたらどうなるか決めない」としている操作。**
未初期化の変数を読む、配列の範囲外にアクセスする、などが該当する。

厄介なのは、**エラーにならず「たまたま動いてしまう」**こと。
そして最適化の強さによって挙動が変わる。

今回 `GeoToRdr` が

- `-O0`（最適化なし）で通り
- `-O2`（最適化あり）で落ちる

という挙動を示したのは、UB の典型的な兆候だった。
「最適化を強めたら壊れた」は「最適化のバグ」よりも
「もともと UB があって、たまたま動いていただけ」であることが多い。

### ✅ 原因が確定した（2026-08-30）

**推測は当たっていた。しかも UB の内容は、この節の冒頭に挙げた
「未初期化の変数を読む」そのものだった。**

upstream が 2026-08-24 に修正していた
（`tests/cxx/isce3/geometry/geometry/geometry.cpp`）。

```cpp
-    double aztime, slantRange;
+    // aztime is used as the initial azimuth time guess, so it must be
+    // initialized to a value within the orbit's time span rather than left
+    // undefined.  It also needs to fall within the domain of the Doppler
+    // LUT2d, or the LUT2d must be configured to allow extrapolation.
+    // In this case, orbit.midTime() satisfies both constraints.
+    double aztime = orbit.midTime(), slantRange = 0.0;
```

`geo2rdr` は反復解法で、**`aztime` を初期値として受け取る**
（→ [[rdr2geo / geo2rdr|Rdr2geo-Geo2rdr]]）。
それが未初期化のまま渡っていた。

- `-O0` では、たまたまスタック上に軌道の時間範囲内の値が残っていて収束した
- `-O2` では別の値になり、収束しなかった

**「テスト側のバグ」だった**点も見落としやすい。本体の実装ではなく、
テストコードが初期値を用意していなかった。

> **教訓**: 最適化レベルで結果が変わったら、まず**未初期化変数**を疑う。
> UB の中でもいちばん頻度が高く、いちばん再現条件が不安定。

同じ 2 コミットで `cxx/isce3/geometry/TopoLayers.cpp` の範囲外アクセスも
直っている（要求されなかったレイヤの空 `valarray` に `&valarray[0]` していた）。
**こちらも UB。**


## 最適化レベル

| フラグ | 意味 |
|---|---|
| `-O0` | 最適化しない。書いたとおりに動く。デバッグ向き。遅い |
| `-O2` | 標準的な最適化。実用ビルドはこれ |
| `-O3` | さらに強い最適化 |

CMake の `CMAKE_BUILD_TYPE` がこれを切り替える。
`Debug` = `-O0`、`Release` / `RelWithDebInfo` = `-O2` 相当。


## FMA（積和融合 / Fused Multiply-Add）

`a * b + c` を **1 命令で、途中の丸めを 1 回だけにして**計算する CPU 機能。
速く、かつ精度も高い。ただし「掛けてから丸めて、足してまた丸める」場合と
**結果の最下位桁が変わりうる**。

今回 `-ffp-contract=off` でこれを止めて検証した。
結果が変わらなかったので、FMA は原因ではないと分かった。


## 関連ページ

- [[C++ の基礎|Cpp-Basics]]
- [[テストが落ちたときの切り分け|Flaky-Tests]]
- [[rdr2geo / geo2rdr|Rdr2geo-Geo2rdr]]
