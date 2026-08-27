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


## 関連ページ

- [[テストの全体像|Testing-Overview]]
- [[gtest|Gtest]]
- [[pytest|Pytest]]
- [[flaky なテストと切り分け|Flaky-Tests]]
