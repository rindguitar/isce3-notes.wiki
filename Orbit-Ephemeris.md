# 軌道暦（FOE / NOE / MOE / POE）

**軌道暦 (orbit ephemeris) = 衛星がいつどこにいたかの記録。**
状態ベクトル（時刻・位置・速度）の列で持つ。

SAR の幾何は**すべてここから始まる**。衛星の位置が決まらないと、
斜距離とドップラから地表のどこを見たかが解けない（→ [[rdr2geo / geo2rdr|Rdr2geo-Geo2rdr]]）。

## 4 種類ある

同じ観測でも、**いつ処理するか**で使える軌道の精度が違う。
ISCE3 は次の 5 通りを区別する（確認済み: 2026-08-30、
`nisar/products/writers/SLC.py` の `orbitType` の説明文）。

| 種別 | 正式名 | 意味 |
|---|---|---|
| `FOE` | Forecast Orbit Ephemeris | **予報**。まだ飛んでいない先を予測したもの |
| `NOE` | Near real-time Orbit Ephemeris | **準リアルタイム** |
| `MOE` | Medium precision Orbit Ephemeris | **中精度** |
| `POE` | Precise Orbit Ephemeris | **精密** |
| `Custom` | — | 自前で用意したもの |

名前のとおり **`FOE` → `NOE` → `MOE` → `POE` の順に精度が上がり、
そのぶん入手できるまでの待ち時間も延びる**（この順序関係は名前からの解釈で、
ISCE3 の実装には精度の数値は書かれていない）。

観測直後に処理したいなら予報を使うしかなく、精度が要るなら数日〜数週間待つ、
というトレードオフになる。**同じシーンを後で再処理すると軌道が変わる**ので、
幾何の結果もわずかに変わる。

## ISCE3 での扱い

軌道暦ファイル（XML）を読むとき、種別は
`productInformation/productType`、無ければ `productInformation/fileType`
から拾う。どちらも無ければ警告を出して種別なしで続行する
（確認済み: `nisar/products/readers/orbit.py`）。

**種別によって処理を変えてはいない。** あくまで由来の記録として持つ。

## 実データの中身（確認済み: 2026-08-30）

実際に落とした NISAR の RSLC の `metadata/orbit` を開いた結果。

```
orbitType    = MOE
interpMethod = Hermite
time         shape=(11,)     seconds since 2026-08-24T00:00:00
position     shape=(11, 3)   ECEF・メートル
velocity     shape=(11, 3)
```

| | 値 |
|---|---|
| 状態ベクトル数 | **11 点だけ** |
| 間隔 | 10 秒 |
| 時間範囲 | 100 秒間（76402 〜 76502 秒） |
| 地心距離 | 7136.5 km（高度およそ 780 km） |

**観測は 4 秒間なのに、軌道は 100 秒分入っている。** 前後に余裕を持たせてあり、
補間の端で精度が落ちないようにしている。

点が 11 個しかないのは、**補間する前提**だから。`interpMethod = Hermite` は
位置と速度の両方を使うエルミート補間で、位置だけの補間より少ない点で精度が出る。

時刻が `seconds since ...` の経過秒で入っているのは、
ISCE3 の時刻の持ち方そのもの（→ [[参照エポックと方位時刻|Reference-Epoch]]）。

## granule 名との関係

**ファイル名から軌道暦の種別は読めない**（確認済み: 2026-08-30）。

granule 名の CRID の次に `N` / `F` / `P` という 1 文字があり、
`NOE` / `FOE` / `POE` の頭文字と一致するので種別だろうと推定していたが、
**実物を開いたら `orbitType = MOE` に対してファイル名は `N` だった。**
一致しないので、この推定は捨てた（→ [[granule の命名規則|Granule-Naming]]）。

## 関連ページ

- [[参照エポックと方位時刻|Reference-Epoch]]
- [[rdr2geo / geo2rdr|Rdr2geo-Geo2rdr]]
- [[granule の命名規則|Granule-Naming]]
- [[座標系（ECEF / LLH / 楕円体 / EPSG）|Coordinate-Systems]]
