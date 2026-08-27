# ISCE3 のサブモジュールとライセンス

## ISCE3 のサブモジュール対応（推測）

`import isce3` で見えた 22 個のモジュール。
**名前からの推測であり、中身は未確認。**
（2026-08-27 に再確認。モジュール一覧は 22 個で変わらず。
うち `core` と `geometry` の役割は実際に叩いて確認済み → 下表）

| モジュール | 推測される役割 |
|---|---|
| `core` | 基本型（Vec3, Ellipsoid, Orbit, DateTime など） |
| `geometry` | rdr2geo / geo2rdr などの幾何計算 |
| `geocode`, `geogrid` | ジオコーディングと出力格子の定義 |
| `focus` | 生信号 → SLC の合成開口処理 |
| `signal` | 信号処理一般（FFT、フィルタ） |
| `unwrap` | 位相アンラッピング |
| `container`, `product`, `io` | データの入れ物とファイル入出力 |
| `atmosphere` | 大気遅延の補正 |
| `solid_earth_tides` | 固体地球潮汐の補正 |
| `splitspectrum` | 電離層補正 |
| `polsar` | 偏波処理 |
| `antenna`, `cal`, `noise` | アンテナパターン、校正、雑音評価 |
| `matchtemplate` | 画像間のずれ推定（オフセットトラッキング）か |
| `image`, `math`, `ext` | 画像操作、数学関数、C++ 拡張本体 |


## 補足: 輸出管理

`README.md` に物々しい記述がある。

> EXPORT OF THIS SOFTWARE IS SUBJECT TO U.S. EXPORT CONTROL LAWS AND
> REGULATIONS AS SPECIFIED BY THE TERMS OF ITS **EAR99 NLR** CLASSIFICATION.

**EAR99 / NLR は「輸出許可不要 (No License Required)」を意味する、
米国輸出管理上もっとも緩い分類。** ライセンスは Apache 2.0。

衛星やレーダの分野は規制が厳しいものもあるため一応の明記だが、
ISCE3 自体の利用や、手順のメモを公開することに制約はない。

## 関連ページ

- [[SAR（合成開口レーダ）|Synthetic-Aperture-Radar]]
- [[学問分野|Disciplines]]
