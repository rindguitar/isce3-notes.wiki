# gtest (GoogleTest)

## gtest (GoogleTest)

C++ 用のテストフレームワーク。

### 出力の読み方

```
[ RUN      ] GeometryTest.GeoToRdr
/home/rindguitar/isce3/tests/cxx/isce3/geometry/geometry/geometry.cpp:143: Failure
Expected equality of these values:
  stat
    Which is: 0
  1
[  FAILED  ] GeometryTest.GeoToRdr (3 ms)
```

> この失敗自体は 2026-08-30 に解決済み（未初期化変数が原因。
> → [[未定義動作と最適化|Undefined-Behavior]]）。以下は出力の読み方の例として残す。

- `GeometryTest` が**テストスイート**、`GeoToRdr` が**テストケース**
- `geometry.cpp:143` が失敗した場所
- `Expected equality of these values` は「この 2 つが等しいはず」
  - `stat` の実際の値が `0`
  - 期待値が `1`

### アサーション (assertion)

**「こうなっているはず」を書いた検査。** 満たされないとテストが失敗する。

| 書き方 | 意味 |
|---|---|
| `ASSERT_EQ(a, b)` | `a == b`。失敗したら**その場で中断** |
| `EXPECT_EQ(a, b)` | `a == b`。失敗しても**続行** |
| `ASSERT_NEAR(a, b, tol)` | `a` と `b` の差が `tol` 以内 |

`ASSERT_NEAR` があるのは、**浮動小数点は厳密比較できない**から。
計算順序が変わるだけで最下位桁が変わるため、許容誤差 (tolerance) を決めて比較する。

今回問題になった箇所:

```cpp
int stat = isce3::geometry::geo2rdr(..., 1.0e-10, 50, 10.0);
ASSERT_EQ(stat, 1);
```

`1.0e-10` が**収束の許容誤差**、`50` が**最大反復回数**。
`stat` は「収束したか」を表す戻り値で、`1` が成功、`0` が失敗。
つまり「50 回繰り返しても 1e-10 の精度に届かなかった」という失敗だった。

### `unknown file: Failure`

失敗場所が表示されないパターン。
**テスト本体の外（初期化処理など）で例外が投げられた**ことを意味する。

今回の GDAL 関連の失敗がこれで、
`C++ exception with description "..." thrown in the test body` と続いていた。


## 関連ページ

- [[ctest|Ctest]]
- [[テストの全体像|Testing-Overview]]
- [[未定義動作と最適化|Undefined-Behavior]]
