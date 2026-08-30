# 地形補正（RTC）と後方散乱の正規化

**Radiometric Terrain Correction。地形の傾きによる明るさの偏りを取り除く処理。**

同じ性質の地面でも、**斜面の向きによって明るく写ったり暗く写ったりする。**
衛星に正対する斜面は多くの電波を返し、背を向けた斜面は少ししか返さない。
地表の性質を比べたいのに、地形の形が邪魔をする。これを補正するのが RTC。

## 後方散乱の 3 つの正規化規約

「反射の強さ」は、**何の面積で割るか**で 3 通りの表し方がある。

| 記号 | 読み | 何で割るか |
|---|---|---|
| `beta0` | ベータノート | **斜距離平面**の面積。観測したままに近い |
| `sigma0` | シグマノート | **地表**の面積。楕円体を仮定 |
| `gamma0` | ガンマノート | **視線に垂直な面**の面積 |

ISCE3 の列挙型がそのまま対応している（確認済み: 2026-08-30、
`cxx/isce3/geometry/RTC.h`）。

```cpp
enum rtcInputTerrainRadiometry  { BETA_NAUGHT = 0, SIGMA_NAUGHT_ELLIPSOID = 1, ... };
enum rtcOutputTerrainRadiometry { SIGMA_NAUGHT = 0, GAMMA_NAUGHT = 1, ... };
```

**入力は `beta0`、出力は `gamma0` が既定**（確認済み: `RTC.h` の既定引数と
`share/nisar/defaults/gcov.yaml`）。NISAR の公式 GCOV もこの設定だった。

`gamma0` が選ばれるのは、**斜面の影響がいちばん小さくなる**ため。
地表被覆や森林バイオマスの推定では、地形ではなく地面の性質を見たいので都合がよい。

## 2 つのアルゴリズム

```cpp
enum rtcAlgorithm { RTC_BILINEAR_DISTRIBUTION = 0, RTC_AREA_PROJECTION = 1 };
```

**既定は `RTC_AREA_PROJECTION`**（確認済み: `RTC.h` の既定引数）。
レーダ画素の面積を地表へ投影して正規化係数を求める方式で、
[[ジオコーディング|Geocoding]] の `area_projection` と同じ論文に基づく
（Shiroma, Lavalle, Buckley, DOI: 10.1109/TGRS.2022.3147472）。

## runconfig での指定

```yaml
processing:
    geocode:
        apply_rtc: True          # 既定
    rtc:
        output_type: gamma0            # 既定
        input_terrain_radiometry: beta0  # 既定
        algorithm_type: area_projection  # 既定
        rtc_min_value_db: -30
        dem_upsampling: 2
```

`rtc_min_value_db` は**正規化係数の下限**。急峻な斜面では係数が極端に小さくなり、
割り算で値が発散するのを防ぐ。公式 GCOV は **−30 dB** を使っていた。

`dem_upsampling: 2` は DEM を 2 倍に細かく補間してから面積を計算する指定。
出力画素より DEM が粗いと斜面を取りこぼすため。

## 平坦な場所では、ほとんど効かない

**2026-08-30 に南極（棚氷、標高 17〜48 m）のシーンで公式 GCOV を再現したとき、
RTC を有効にしたうえで公式と一致した。** ただしこのシーンはほぼ平坦なので、
**RTC が効いているかどうかはこの比較では確かめられていない。**

RTC が本当に仕事をしているかを見るには、起伏のある地形が要る。
急峻な地形では[[レイオーバー / シャドウ|Layover-Shadow]]も絡んでくる。

## 関連ページ

- [[ジオコーディング|Geocoding]]
- [[DEM（数値標高モデル）|DEM]]
- [[レイオーバー / シャドウ|Layover-Shadow]]
- [[入射角とルック角|Incidence-Angle]]
- [[NISAR のプロダクト|NISAR-Products]]
- [[runconfig（ワークフローの設定）|Runconfig]]
