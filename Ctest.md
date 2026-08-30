# ctest

## ctest

CMake に付属するテストランナー。**ビルドディレクトリの中で動く。**

```bash
ctest --test-dir ~/isce3-build --output-on-failure
```

| オプション | 意味 |
|---|---|
| `--test-dir <パス>` | どのビルドディレクトリのテストか |
| `--output-on-failure` | **失敗したものだけ詳細を表示**。これが無いと原因が分からない |
| `-R <正規表現>` | 名前が一致するテストだけ実行 |
| `-E <正規表現>` | 名前が一致するテストを除外 |
| `--rerun-failed` | **前回失敗したものだけ再実行**。切り分けで重宝する |
| `--timeout <秒>` | 1 テストあたりの上限。ハング対策 |
| `-j<N>` | 並列実行 |

今回 613 秒かかる全実行を毎回繰り返さずに済んだのは `--rerun-failed` のおかげ。


## 出力の読み方

```
99% tests passed, 2 tests failed out of 237

The following tests FAILED:
         41 - test.cxx.isce3.geometry.geometry.geometry (Failed)
        211 - test.python.pkg.nisar.workflows.stage_dem (Failed)
```

左の数字は**テスト番号**で、`-I` オプションで指定できる。
ただし番号は絶対ではないので、名前で指定するほうが安全。

テスト名の構造:

```
test.cxx.isce3.geometry.geometry.geometry
     ^^^ C++ のテスト

test.python.pybind.io.gdal.raster
     ^^^^^^ ^^^^^^ Python から pybind バインディングをテスト

test.python.pkg.nisar.workflows.stage_dem
            ^^^ Python パッケージのテスト
```


## ⚠️ `-R` で絞ると、前提テストが走らない

**ctest の `DEPENDS` は実行順序を決めるだけで、前提テストを自動で含めない。**

ISCE3 の InSAR 系ワークフローは互いの出力を食う連鎖になっていて、
`tests/python/packages/CMakeLists.txt` に依存が明示されている。

```cmake
set_tests_properties(...workflows.resample_slc  PROPERTIES DEPENDS ...workflows.geo2rdr)
set_tests_properties(...workflows.crossmul      PROPERTIES DEPENDS "...resample_slc;...resample_slc_v2")
set_tests_properties(...workflows.geocode_insar PROPERTIES DEPENDS "...rdr2geo;...unwrap")
```

**実例（2026-08-30）:** `ctest -R 'gslc|insar'` で絞ったところ 4 件が落ちた。

```
crossmul / geocode_insar / resample_slc / resample_slc_v2
```

正規表現が `rdr2geo` / `geo2rdr` / `unwrap` を含んでいなかったため、
中間ファイル（`range.off` など）が無いか、別のテストが書いた**サイズ違いのもの**が
残っていた。エラーは次のように出る。

```
RuntimeError: range.off, band 1: Access window out of range in RasterIO().
Requested (0,42) of size 250x1 on raster of 200x150.
```

**回帰ではない。** 絞り込みの副作用。

| やりたいこと | どうするか |
|---|---|
| 1 件だけ確認する | 独立したテストなら `-R '^完全な名前$'` でよい |
| 連鎖するテストを確認する | **依存元も正規表現に含める**か、全実行する |
| 落ちた原因を切り分ける | まず全実行して基準値と比べる（→ [[flaky なテストと切り分け\|Flaky-Tests]]） |

## 関連ページ

- [[テストの全体像|Testing-Overview]]
- [[gtest|Gtest]]
- [[pytest|Pytest]]
- [[flaky なテストと切り分け|Flaky-Tests]]
