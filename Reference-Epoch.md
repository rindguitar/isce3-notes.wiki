# 参照エポックと方位時刻

## 参照エポック (reference epoch) と方位時刻

SAR の幾何では**時刻も座標の一部**。「いつ観測したか」が決まらないと
衛星がどこにいたかが決まらず、地表のどこを見たかも解けない。

ISCE3 の時刻の持ち方は 2 段構え。

| | 型 | 意味 |
|---|---|---|
| 基準 | `core.DateTime` | 絶対時刻。ISO-8601 文字列から作れる |
| 経過 | `float`（秒） | 基準からの経過秒数。API が受け取るのはこちら |

`rdr2geo` の `aztime` などは、すべて
**「`orbit.reference_epoch` からの経過秒数」**（確認済み: docstring に
*in seconds since orbit.reference_epoch* と明記）。

> ⚠️ **`Orbit` は参照エポックを勝手に付け替える**（確認済み: 2026-08-27 に実測）。
>
> `DateTime("2026-08-27T00:00:00")` を基準に `-100 s 〜 +300 s` の状態ベクトルを
> 作って `Orbit` に渡すと、`orbit.reference_epoch` は
> **先頭の状態ベクトルの時刻**（`2026-08-26T23:58:20`）に変わり、
> 時間軸は `0..400 s` になる。
>
> 渡したエポックが残ると思い込むと、100 秒 = **地上 750 km** ずれる。
> 例外もエラーも出ないので気付きにくい。**時刻を扱う前に
> `orbit.reference_epoch` を確認する**のが安全。


## 関連ページ

- [[座標系|Coordinate-Systems]]
- [[rdr2geo / geo2rdr|Rdr2geo-Geo2rdr]]
