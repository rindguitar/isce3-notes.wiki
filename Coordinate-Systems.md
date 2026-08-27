# 座標系（ECEF / LLH / 楕円体 / EPSG）

## ECEF

**Earth-Centered, Earth-Fixed。地球の中心を原点とする 3 次元直交座標。**
単位はメートル。地球と一緒に回転する。

今回テストのエラーに出ていた配列がこれ:

```
array([-2434576.30959459, -4820687.17249525, 4646675.11971689])
```

3 つの数字がそれぞれ x, y, z（メートル）。


## LLH

**Longitude / Latitude / Height。経度・緯度・高さ。**
ISCE3 の内部では経度緯度を**ラジアン**で持つことが多い（確認済み: テストコードで
`np.deg2rad` を使って変換していた）。

**順番は「経度・緯度・高度」で、緯度経度ではない**（確認済み: 2026-08-27、
`rdr2geo` の docstring に *Returns (longitude, latitude, height) of target in
(rad,rad,m) units* と明記。実際に `lon_lat_to_xyz` へ渡して往復が一致した）。
日本語で「緯度経度」と言う順序と逆なので、取り違えやすい。

なお `xyz_to_lon_lat` が返す緯度は**測地緯度**（楕円体の法線から測る）で、
地球中心から測る地心緯度とは別物。楕円体上では「真下」が地球中心を向かない
ため、この区別が要る（→ [[学問分野|Disciplines]] の測地学）。


## 参照楕円体 (reference ellipsoid) / WGS84

地球は完全な球ではなく、赤道方向にわずかに膨らんだ回転楕円体に近い。
その形を数式で定義したものが**参照楕円体**で、**WGS84** が標準。

GPS の座標もこれを基準にしている。
ISCE3 の `Ellipsoid` 型の既定値が WGS84（確認済み: バインディングに
`py::arg_v("ellips", isce3::core::Ellipsoid(), "WGS84")` とあった）。


## EPSG コード

座標系に振られた番号。`4326` が WGS84 の経度緯度。


## 関連ページ

- [[参照エポックと方位時刻|Reference-Epoch]]
- [[rdr2geo / geo2rdr|Rdr2geo-Geo2rdr]]
- [[学問分野（測地学）|Disciplines]]
