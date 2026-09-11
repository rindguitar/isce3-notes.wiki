# 処理レベルの連鎖

> ✅ **連鎖の各段は ISCE3 のソースで裏を取ってある**（確認済み: 2026-08-28）。
> どのワークフローが何を入力に取り、何を出すかは、runconfig の既定値と
> 各ワークフローの import から確認した。信号処理の中身までは追っていない。

## ISCE3 は「画像を解析する」ライブラリではない

最初に誤解を解いておく。**ISCE3 の仕事は、画像を作ることと、それを地図に貼り直すこと。**
物体検出や分類のような解析はやらない。ISCE3 が作った画像を、他の人が解析に使う。

なぜそんな工程が要るのか。**SAR の生データは、それ単体では画像にならない**から。

アンテナに返ってくるのは「どの距離から、どの強さで反射があったか」という情報だけで、
左右の区別すらつかない。衛星が飛びながら何千発もパルスを撃ち、その全部を計算で
合成して、初めて像が結ぶ（→ [[SAR（合成開口レーダ）|Synthetic-Aperture-Radar]]）。

この「計算で像を結ばせる」ところから、ISCE3 の担当が始まる。

## 連鎖の全体像

```mermaid
flowchart TB
    RAW["電波のエコー<br/>生データ RRSD"]
    RSLC["レーダ座標の複素画像<br/>RSLC"]
    GSLC["地図座標の複素画像<br/>GSLC"]
    GCOV["地図座標の後方散乱<br/>GCOV"]
    IFG["地表の変位<br/>干渉画像 GUNW ほか"]

    RAW -->|"focus.py"| RSLC
    RSLC -->|"gslc.py"| GSLC
    RSLC -->|"gcov.py"| GCOV
    RSLC -->|"insar.py"| IFG
```

**矢印のラベルは実在するワークフローのファイル名**で、
`~/isce3/python/packages/nisar/workflows/` にある。

### 🔑 R で始まる = レーダ座標、G で始まる = 地図座標

プロダクト名を読むときの最重要ルール。

| 頭文字 | 意味 | 例 |
|---|---|---|
| **R** | Radar。**レーダ座標**のまま | RSLC / RIFG / RUNW / ROFF |
| **G** | **Geocoded**。地図座標に貼り直し済み | GSLC / GCOV / GUNW / GOFF |

R → G の変換が[[ジオコーディング|Geocoding]]で、ISCE3 の中核。

## 各段が何をするか

| 段 | 入口 → 出口 | やっていること |
|---|---|---|
| **focus** | 生データ → RSLC | 何千発ものパルスを合成し、像を結ばせる。**ここで初めて「画像」になる** |
| **gslc / gcov** | RSLC → GSLC / GCOV | 地形データを使い、レーダ座標の画素を地図の格子へ取り直す |
| **insar** | RSLC × 2 → 干渉画像 | 2 回の観測の**位相差**をとり、地面がどれだけ動いたかを出す |

### 入出力の裏取り（確認済み: 2026-08-28）

| 主張 | 根拠 |
|---|---|
| focus は生データを読んで RSLC を書く | `focus.py` が `nisar.products.readers.Raw` の `Raw` / `open_rrsd` を import し、`nisar.products.writers` の `SLC` を import している |
| gcov の入力は RSLC | `share/nisar/defaults/gcov.yaml` に `# REQUIRED - One NISAR L1 RSLC formatted HDF5 file` と明記。`gcov.py` も `from nisar.products.readers import SLC` |
| gcov には地形データが要る | 同じ runconfig に `# REQUIRED - Digital elevation model` |
| insar は RSLC を 2 枚取る | `share/nisar/defaults/insar.yaml` に `reference_rslc_file` と `secondary_rslc_file` |
| GCOV は共分散を出す | `GcovWriter.py` に `"List of processed covariance terms"`、`fullcovariance` の分岐 |

`focus` という名前は SAR の分野で「生データを画像化する」ことを指す定訳
（*focusing*）。同じ意味で「圧縮 (compression)」とも呼ぶ。

### 出力範囲は絞れる

`gcov.yaml` の `processing.geocode` に `top_left` / `bottom_right`（出力 EPSG の座標系で
指定）、`output_posting`（周波数 A / B ごとの画素間隔）、`x_snap` / `y_snap` がある。

**大きい RSLC でも、地図座標で窓を切って一部だけ処理できる**（確認済み: 2026-08-28）。
日本上空のように 1 シーン 14 GB を超える場合はこれが要る。
ブロックサイズも `min_block_size` / `max_block_size` で制御できる。

## なぜレーダ座標のままではだめか

SAR が観測するときの座標軸は、東西・南北ではない。

- **斜距離**: 衛星からの直線距離
- **アジマス**: 衛星が飛んだ時間

つまり**「衛星から見た遠近」で並んだ画像**で、そのままでは地図に重ねられない。
しかも地上での画素間隔が場所によって変わる（→ [[ジオコーディング|Geocoding]] に実測あり）。
さらに、同じ斜距離にある山頂と谷底は**同じ画素に潰れて入る**
（→ [[レイオーバー / シャドウ|Layover-Shadow]]）。

だから貼り直しには標高データが要る（→ [[DEM（数値標高モデル）|DEM]]）。
この座標変換そのものが [[rdr2geo / geo2rdr|Rdr2geo-Geo2rdr]]。

## 複素数を持つ段と、捨てる段

| | 位相 | 何に使うか |
|---|---|---|
| **RSLC / GSLC** | **持つ** | 位相差から地表変位を測る（→ [[InSAR（干渉 SAR）|InSAR-Interferometry]]） |
| **GCOV** | 捨てる | 偏波ごとの強度の統計。地表被覆・森林・土壌水分 |

位相は「電波が何波長分往復したかの端数」で、波長が数 cm なので
**cm 単位の地面の動きが読める**（→ [[SLC（Single Look Complex）|SLC]]）。
これが NISAR の主目的（地震・地盤沈下・火山）。

GCOV はその位相を捨てて強度の統計にしたもの。位相を持たないぶん軽く、
中身の解釈も楽なので、**最初に触る対象として扱いやすい**。

## ISCE3 が正しく動いたかをどう確かめるか

ここが実務上いちばん効く。**同じ RSLC から、自分と公式の 2 通りで GCOV を作って比べる。**

```mermaid
flowchart LR
    IN["入力<br/>レーダ座標の複素画像 RSLC<br/>地形の高さ DEM"]
    MINE["自分が作った<br/>地図座標の後方散乱"]
    REF["公式が配布している<br/>地図座標の後方散乱"]
    DIFF["数値で比べる<br/>食い違えばバグの候補"]

    IN -->|"手元の gcov.py で処理する"| MINE
    IN -->|"公式のものを取得する"| REF
    MINE --> DIFF
    REF --> DIFF
```

### ⚠️ 比べるのは「出力どうし」

**入力と出力を並べて 3 つ比較するのではない。** RSLC も DEM も**入力**で、
比べるのは自分の GCOV と公式の GCOV の 2 つだけ。

| | 役割 | どこから |
|---|---|---|
| **RSLC** | 入力。処理の素材 | 配布元から取得 |
| **DEM** | 入力。**地図座標へ貼り直すのに必須** | 配布元から取得 |
| **公式 GCOV** | 正解 | 配布元から取得 |
| **自分の GCOV** | 答案 | 手元で作る |

図では入力 2 つを 1 つの箱にまとめてある（分けると線が交差するため）。
実際には別のファイルで、runconfig の別の項目に書く。

```yaml
input_file_group:
    # REQUIRED - One NISAR L1 RSLC formatted HDF5 file
    input_file_path:
dynamic_ancillary_file_group:
    # REQUIRED - Digital elevation model
    dem_file:
```

**DEM は公式が使ったものと同じにする。** 違う DEM を使うと、差が出たときに
「DEM が違うから」なのか「ISCE3 がおかしいから」なのか切り分けられない
（→ [[NISAR データの取得|NISAR-Data-Access]] の `NISAR_DEM`）。

**GCOV は ISCE3 の出力であって入力ではない。** だから GCOV だけ落としても
中身を眺めるだけで終わる。動かすなら入口である **RSLC** が要る。
runconfig にも入力はそう書かれている（確認済み: 2026-08-28）。

```yaml
# share/nisar/defaults/gcov.yaml
input_file_group:
    # REQUIRED - One NISAR L1 RSLC formatted HDF5 file
    input_file_path:
```

そのうえで同じシーンの公式 GCOV も持っておくと:

- 一致すれば **環境とビルドが正しいことの証明**になる
- 食い違えば **それ自体がバグの候補**になる

### 実際にやってみた結果（2026-08-30）

南極のシーン（5 MHz 単偏波）で通した。

| 検査 | 結果 |
|---|---|
| 出力ファイルサイズ | **公式と 1 バイト単位で同じ** |
| 格子（x / y 座標） | 完全一致 |
| 有効画素マスク | **100.0000% 一致**（1,224,572 画素、食い違い 0） |
| 後方散乱の値 | 相対差の最大 1.46e-05（保存精度 2⁻¹⁶ = 1.53e-05 未満） |

処理時間 100 秒、メモリ 3.9 GB、CPU 4.3 コア相当。

**環境とビルドが正しいことの証明**になった。手元は 0.26.0-dev、公式は 0.25.16 なので、
**バージョン間で回帰していない**ことも同時に分かった。

条件を揃えられたのは、公式プロダクトが自分の runconfig を持っているから
（→ [[runconfig（ワークフローの設定）|Runconfig]]）。

> ⚠️ **ただし、このシーンは平坦な棚氷。** 単偏波・80 m 間隔でもある。
> 一致したからといって、地形補正や偏波の処理が正しい証明にはならない。
> そこを確かめるには起伏のある地形と 2 偏波のシーンが要る。

### 副産物: バグが 1 件見つかった

比較の過程で、`referenceTerrainHeight` のジオコーディングが失敗して
**レイヤ全体が NaN になる**ことが分かった。処理は終了コード 0 で完了し、
GDAL のエラーが 1 行出るだけなので気づきにくい。

原因は次元の判定に**同じグループに `slantRange` があるかどうか**を使っている点。
実データではそのグループに 1 次元の `referenceTerrainHeight` と、
別 LUT 用の `slantRange` が同居しているため、2 次元と誤判定される。

**公式プロダクトにも同じ症状が出ている。** 詳細は
`logs/2026-08-30-first-real-data.md`。

配布元では RSLC と GCOV が**同じ granule 名で対になっている**ので、
片方を見つければもう片方も取れる（確認済み: 2026-08-28、
[[granule の命名規則|Granule-Naming]] を参照）。

## 関連ページ


- [[ISCE3 と NISAR の関係|ISCE3-And-NISAR]] - ISCE3 が何をするソフトなのか
- [[SAR（合成開口レーダ）|Synthetic-Aperture-Radar]]
- [[NISAR のプロダクト|NISAR-Products]]
- [[granule の命名規則|Granule-Naming]]
- [[ジオコーディング|Geocoding]]
- [[NISAR データの取得|NISAR-Data-Access]]
- [[DEM（数値標高モデル）|DEM]]
- [[runconfig（ワークフローの設定）|Runconfig]]
- [[地形補正（RTC）と後方散乱の正規化|Radiometric-Terrain-Correction]]
