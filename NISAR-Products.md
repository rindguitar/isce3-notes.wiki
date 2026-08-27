# NISAR のプロダクト

## プロダクトの階層

観測データは加工段階ごとに名前が付く。

| 名前 | 内容 |
|---|---|
| **RSLC** | Range-Doppler SLC。レーダ座標のままの複素画像 |
| **GSLC** | Geocoded SLC。地図座標に貼り直した複素画像 |
| **GCOV** | Geocoded Covariance。偏波の共分散行列を地図座標で持つ |

ctest のテスト名に `nisar.workflows.gcov` があったのは、この GCOV を作る処理のテスト。


## 関連ページ

- [[NISAR ミッション|NISAR-Mission]]
- [[NISAR データの取得|NISAR-Data-Access]]
- [[SLC（Single Look Complex）|SLC]]
- [[ジオコーディング|Geocoding]]
