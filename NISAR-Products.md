# NISAR のプロダクト

観測データは加工段階ごとに名前が付く。**どういう順で作られるか**は
[[処理レベルの連鎖|Processing-Chain]]、**ファイル名の読み方**は
[[granule の命名規則|Granule-Naming]] を参照。ここは「どれが何か」の一覧。

## 🔑 名前の頭文字が座標系を表す

これさえ覚えれば大半が読める。

| 頭文字 | 意味 | 例 |
|---|---|---|
| **R** | Radar。**レーダ座標**のまま。斜距離 × アジマスで並んでいる | RSLC / RIFG / RUNW / ROFF |
| **G** | **Geocoded**。地図座標に貼り直し済み。他の地図データと重ねられる | GSLC / GCOV / GUNW / GOFF |

R → G の変換が [[ジオコーディング|Geocoding]]。

## 一覧

| レベル | 短縮名 | 中身 | 画素間隔 |
|---|---|---|---|
| L0B | **RRSD** | 補正・整列済みの生パルスデータ。**まだ画像ではない** | — |
| L1 | **RSLC** | レーダ座標の複素画像。偏波ごと。**ISCE3 の処理の入口** | レーダ座標なので該当なし |
| L1 | **RIFG** | 楕円体高で補正した**巻き付いた**干渉画像 + コヒーレンス | 30 m |
| L1 | **RUNW** | **アンラップ済み**差分干渉画像 + 電離層 | 80 m |
| L1 | **ROFF** | 密なピクセルオフセット（雪氷用） | 90 m |
| L2 | **GSLC** | 地図座標に貼り直した複素画像 + 水域・シャドウマスク | 5〜40 m |
| L2 | **GCOV** | 地形補正済みの偏波共分散行列（後方散乱） | 10 / 20 / 80 m |
| L2 | **GUNW** | 地図座標のアンラップ済み差分干渉画像 | 80 m（巻き付き版は 20 m） |
| L2 | **GOFF** | 地図座標のピクセルオフセット | 80 m |
| L3 | **SME2** | 土壌水分 3 種（DSG / PMI / TSR） | 200 m（サハラは 500 m） |

画素間隔が帯域モードによって変わる（GSLC の 5〜40 m、GCOV の 10/20/80 m）のは、
**観測時の帯域が広いほど分解能が高い**ため。どのモードで撮られたかは
ファイル名から読める（→ [[granule の命名規則|Granule-Naming]]）。

## 位相を持つか、捨てるか

同じ「地図座標の画像」でも、GSLC と GCOV は用途が別物。

| | 位相 | 何に使うか |
|---|---|---|
| **RSLC / GSLC** | **持つ**（1 画素が複素数） | 位相差から地表変位を測る |
| **GCOV** | 捨てる（強度の統計） | 地表被覆・森林・土壌水分 |

位相が使えることが SAR の真価（→ [[SLC（Single Look Complex）|SLC]]、
[[InSAR（干渉 SAR）|InSAR-Interferometry]]）。
GCOV は位相を持たないぶん軽く、中身の解釈も楽なので**最初に触るのに向く**。

## ISCE3 との対応

`ctest` のテスト名に `nisar.workflows.gcov` があるのは、この GCOV を作る処理のテスト。
**ISCE3 は GCOV を作る側**であって、GCOV を入力に取るわけではない。

ワークフローの実体は `~/isce3/python/packages/nisar/workflows/` にあり、
`focus.py` / `gslc.py` / `gcov.py` / `insar.py` などのファイル名が
上の表のどの段を作るかに対応している（確認済み: 2026-08-28、ディレクトリ一覧）。

## プロダクトの形は仕様 XML で決まる（確認済み: 2026-09-10）

「このデータセットは何次元か」「欠損値は何か」は**製品仕様で決まっており、
その仕様がリポジトリに同梱されている**。

```
python/packages/nisar/products/XML/L2/nisar_L2_GCOV.xml
                                      nisar_L2_GSLC.xml
                                      nisar_L2_STATIC.xml
```

各データセットは `shape` で次元を、`annotation` で意味と `_FillValue` を宣言する。

```xml
<real name="/science/LSAR/GCOV/metadata/.../referenceTerrainHeight"
      shape="dopplerCentroidShape" width="32">
  <annotation ... _FillValue="nan" units="meters">
    Reference terrain height as a function of map coordinates</annotation>
</real>
```

`shape` の実体は同じ XML の中に定義があり、`<dimension>` が何個あるかで次元が決まる。

### 🔑 同じ名前でも、場所が違えば形が違う

例えば `referenceTerrainHeight` は 2 か所にあり、**仕様が別の形を与えている**。

| 場所 | shape | 次元 |
|---|---|---|
| `metadata/sourceData/...`（L1 からの写し） | `sourceDataDopplerCentroidTimeLength` | 1 次元 |
| `metadata/processingInformation/parameters/...`（ジオコード済み） | `dopplerCentroidShape` | 2 次元 |

**「この層は本来どうあるべきか」を確かめたいときは、まずこの XML を見る。**
実データと突き合わせれば、仕様どおりか判断できる。

## 関連ページ

- [[処理レベルの連鎖|Processing-Chain]]
- [[granule の命名規則|Granule-Naming]]
- [[NISAR ミッション|NISAR-Mission]]
- [[NISAR データの取得|NISAR-Data-Access]]
- [[SLC（Single Look Complex）|SLC]]
- [[ジオコーディング|Geocoding]]
