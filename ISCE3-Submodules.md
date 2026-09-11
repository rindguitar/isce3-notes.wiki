# ISCE3 のサブモジュールとライセンス

## サブモジュールの対応

`import isce3` で見えるのは **22 個**（確認済み: 2026-08-28 に実行して再確認。
`extisce3` を含む）。役割は **C++ 側 `cxx/isce3/<名前>/` のヘッダ構成から確認した**
（確認済み: 2026-08-28）。

| モジュール | 役割 | 根拠にしたもの |
|---|---|---|
| `core` | **基本型**。時刻・軌道・姿勢・楕円体・投影・補間・多項式 | `DateTime.h` `Orbit.h` `Attitude.h` `Ellipsoid.h` `Projections.h` `Quaternion.h` `LUT2d.h` |
| `geometry` | **幾何**。rdr2geo / geo2rdr、DEM 補間、地形の放射補正 | `Topo.h`（rdr2geo の実体）`Geo2rdr.h` `DEMInterpolator.h` `RTC.h` |
| `geocode` | **GCOV と GSLC を作る本体** | `GeocodeCov.h` `geocodeSlc.h` `GeocodePolygon.h` |
| `geogrid` | 出力格子の算出とラスタの張り替え | `getRadarGrid.h` `relocateRaster.h` |
| `focus` | **合成開口処理**。チャープ・レンジ圧縮・バックプロジェクション | `Chirp.h` `RangeComp.h` `Backproject.h` `Presum.h` |
| `signal` | 信号処理。FFT・フィルタ・マルチルック・クロスマルチプライ | `Signal.h` `Filter.h` `multilook.h` `Crossmul.h` `NFFT.h` |
| `unwrap` | **位相アンラッピング。実装が 2 つある**（`icu` と `phass`） | `unwrap/icu/ICU.h` `unwrap/phass/` |
| `io` | 入出力。HDF5 と GDAL ラスタ | `IH5.h` `Raster.h` |
| `container` | 生信号とレーダ幾何の入れ物 | `RSD.h`（Raw Signal Data）`RadarGeometry.h` |
| `product` | プロダクトの格子定義とメタデータ | `RadarGridParameters.h` `GeoGridParameters.h` `Swath.h` `SubSwaths.h` |
| `image` | **SLC の再サンプリング**（干渉処理で副画像を主画像の格子へ合わせる） | `ResampSlc.h` `Resample.h` `Tile.h` |
| `math` | 数値計算の道具。**1 次元求根が 3 種**・補間・統計 | `RootFind1dBracket.h` `RootFind1dNewton.h` `RootFind1dSecant.h` `Sinc.h` `Stats.h` `Bessel.h` |
| `matchtemplate` | **振幅の相互相関によるオフセット推定**（ampcor） | 中身が `pycuampcor/`（`cuAmpcorController` ほか） |
| `atmosphere` | **主に電離層**。推定・フィルタ・TEC | `ionosphere_estimation.py` `tec_product.py` `split_band_estimation.py` |
| `splitspectrum` | 帯域分割（電離層補正の手法） | `splitspectrum.py` |
| `solid_earth_tides` | 固体地球潮汐の補正 | `solid_earth_tides.py` |
| `polsar` | **偏波の対称化のみ。** 偏波処理一般ではない | `symmetrize.h` **1 本だけ** |
| `antenna` | アンテナパターンと EL 方向の推定 | `Frame.h` `ElPatternEst.h` `ElNullRangeEst.h` |
| `cal` | 校正。コーナーリフレクタ・点目標解析・レーダ断面積 | `corner_reflector.py` `point_target_info.py` `radar_cross_section.py` |
| `noise` | 雑音電力の推定 | `noise_power_est_func.py` |
| `ext` / `extisce3` | C++ 拡張本体（`.so`） | → [[Python バインディング\|Python-Bindings]] |

### 気づいたこと

- **`geometry/Topo.h` が rdr2geo の実体。** ファイル名からは結び付かない
- **`math` に 1 次元の求根が 3 種類ある**（区間・Newton・割線）。
  [[rdr2geo / geo2rdr|Rdr2geo-Geo2rdr]] が反復解法なのは、この土台があるため
- **`unwrap` は実装を 2 つ持っている。** 位相アンラッピングが
  一意に解けない問題だから（→ [[位相アンラッピング|Phase-Unwrapping]]）
- **`polsar` は `symmetrize.h` しか無い。** 偏波の本格的な解析は ISCE3 の守備範囲外で、
  GCOV が共分散行列を出すところまでが仕事

### ソースツリーとの差

C++ 側 `cxx/isce3/` には 19 ディレクトリあり、Python から見える 22 個とは一致しない。

- **C++ にしか無い**: `cuda`（GPU 実装）、`fft`、`error` / `except`（例外）
- **Python 側にしか無い**: `atmosphere` `splitspectrum` `solid_earth_tides` `cal` `noise`
  （Python で書かれている）
- **`python/packages/isce3/` にはあるが `import isce3` では見えない**:
  `parsers`（CEOS）、`stripmap`、`cuda`（この環境は CUDA 無効ビルドのため）

## 補足: 輸出管理

`README.md` に物々しい記述がある。

> EXPORT OF THIS SOFTWARE IS SUBJECT TO U.S. EXPORT CONTROL LAWS AND
> REGULATIONS AS SPECIFIED BY THE TERMS OF ITS **EAR99 NLR** CLASSIFICATION.

**EAR99 / NLR は「輸出許可不要 (No License Required)」を意味する、
米国輸出管理上もっとも緩い分類。** ライセンスは Apache 2.0。

衛星やレーダの分野は規制が厳しいものもあるため一応の明記だが、
ISCE3 自体の利用や、手順のメモを公開することに制約はない。

## 関連ページ


- [[ISCE3 と NISAR の関係|ISCE3-And-NISAR]] - ISCE3 全体の位置づけ
- [[SAR（合成開口レーダ）|Synthetic-Aperture-Radar]]
- [[学問分野|Disciplines]]
- [[処理レベルの連鎖|Processing-Chain]]
- [[Python バインディング|Python-Bindings]]
