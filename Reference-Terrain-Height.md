# 参照地形高（referenceTerrainHeight）

## 何のための値か

レーダ画像を地図に貼り直す（→ [[ジオコーディング|Geocoding]]）には、
**「地面がどの高さにあるか」の仮定**が要る。衛星から見た斜め距離だけでは、
高い山の手前なのか低い谷の奥なのか区別できないため（→ [[rdr2geo / geo2rdr|Rdr2geo-Geo2rdr]]）。

その仮定に使った標高を、**後から検証できるようにプロダクトへ残した記録**が参照地形高。
実際の地形そのものは [[DEM|DEM]] が持つ。こちらは「処理がどの基準を使ったか」の記録。

## 2 つの姿を持つ

同じ名前のデータセットが、**プロダクトの中で 2 か所に別々の形で存在する。**

| | 場所 | 座標系 | 形 |
|---|---|---|---|
| **入力**（RSLC 由来の写し） | `metadata/sourceData/.../referenceTerrainHeight` | **レーダ座標** | **1 次元**（アジマス時刻の関数） |
| **出力**（L2 で作る） | `metadata/processingInformation/parameters/.../referenceTerrainHeight` | **地図座標** | **2 次元**（地図座標の関数） |

製品仕様（`products/XML/L2/nisar_L2_GCOV.xml`）が `shape` で書き分けている。

| 仕様の shape | 次元 |
|---|---|
| `sourceDataDopplerCentroidTimeLength` | 1 次元（`dimension` が 1 個） |
| `dopplerCentroidShape` | 2 次元（`dopplerCentroidLength` × `dopplerCentroidWidth`） |

> **この 2 つを繋ぐこと（レーダ座標 → 地図座標）が L2 ライタの役割。**
> 「1 次元を 2 次元にする」のではなく、**貼り直した結果として 2 次元になる。**

## なぜアジマス時刻の関数なのか

衛星は飛びながら撮るので、時刻が進めば見ている場所も変わる。
だから**時間方向にだけ並んだ数列**になる（実データで 31〜80 点程度）。

⚠️ 現状は**スワス方向（距離方向）には一定**。近距離でも遠距離でも同じ値を使っている。

## 将来は 2 次元 LUT へ移行する計画

ソースにそう明記されている（`BaseL2WriterSingleInput.py` の `LUT_1D_AZ_DATASETS` のコメント）。
軸は `zeroDopplerTime × slantRange`、つまり**レーダ座標のまま 2 次元になる**。

| | 現在 | 将来 |
|---|---|---|
| 軸 | アジマス時刻のみ | アジマス時刻 **× 斜距離** |
| 意味 | スワス方向には一定 | **スワス方向にも変えられる** |

⚠️ **「2 次元化」という言葉は 2 つの意味で使われるので混同しやすい。**

1. **地図座標へ貼る**（＝ジオコーディング。出力が 2 次元になる）
2. **格納形式を高度化する**（＝レーダ座標のまま時刻 × 距離にする。将来の計画）

## ⚠️ 現状の注意（2026-09 時点）

* RSLC 側は **ゼロ埋めで書かれる**（`writers/SLC.py` に `# TODO ref height`）。
  upstream の issue [#165](https://github.com/isce-framework/isce3/issues/165)
* **ジオコード済みのレイヤは全 NaN**。配布されている公式プロダクトでも同じ。
  調査の詳細は本体リポジトリの `drafts/` を参照
* 手元で確かめるときは **`ndim` を見る**。ISCE3 に 2 次元で書く経路は無いので、
  **現在の実データは 100% 1 次元**

## 関連ページ

- [[ジオコーディング|Geocoding]] - レーダ座標を地図に貼り直す処理そのもの
- [[DEM（数値標高モデル）|DEM]] - 実際の地形の高さを持つデータ
- [[rdr2geo / geo2rdr|Rdr2geo-Geo2rdr]] - 標高の仮定が必要になる理由
- [[座標系|Coordinate-Systems]] - レーダ座標と地図座標の違い
- [[NISAR のプロダクト|NISAR-Products]] - RSLC と GCOV / GSLC の関係
