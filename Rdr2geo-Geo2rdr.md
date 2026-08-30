# rdr2geo / geo2rdr（座標変換）

## rdr2geo / geo2rdr

**レーダ座標と地理座標の相互変換。** ISCE3 の中核機能のひとつ。

```mermaid
flowchart LR
    subgraph G["地図座標（他の地図と重ねられる）"]
        LL["経度・緯度"]
        H["高度"]
    end
    subgraph R["レーダ座標（SAR 画像がもともと持つ座標）"]
        AZ["方位時刻"]
        SR["斜距離"]
    end

    R -->|"rdr2geo"| G
    G -->|"geo2rdr"| R
```

SAR 画像はもともとレーダ座標で作られる。地図と重ねるには地図座標へ移す必要があり、
その逆向きの変換もまた必要になる（地上の既知点が画像のどこに写るかを知るため）。

| 関数 | 変換 |
|---|---|
| `rdr2geo` | レーダ座標（アジマス時刻・スラントレンジ）→ 地理座標 |
| `geo2rdr` | 地理座標 → レーダ座標 |

どちらも解析的には解けないので、**反復計算で解を求める**。
だから収束の許容誤差と最大反復回数を引数に取る（確認済み）:

```cpp
geo2rdr(llh, ellipsoid, orbit, doppler, aztime, slantRange,
        wavelength, lookSide, 1.0e-10, 50, 10.0);
//                            ^^^^^^^ 許容誤差  ^^ 最大反復
```

今回落ちていた `GeoToRdr` テストは、この収束に失敗していた。

> ✅ **原因は「初期値が未初期化だったこと」だった**（2026-08-30 に判明。
> upstream が 2026-08-24 に修正）。
>
> `geo2rdr` は **`aztime` を初期推定値として受け取る**反復解法だが、
> テストコードが `double aztime, slantRange;` と宣言したまま値を入れずに渡していた。
> `-O0` ではたまたま軌道の時間範囲内の値がスタックに残っていて収束し、
> `-O2` では別の値になって収束しなかった。
>
> **反復解法は初期値に依存する**という、この節の内容そのものが問題になった例。
> 詳細は [[未定義動作と最適化|Undefined-Behavior]]。

### 何を連立して解いているのか（確認済み: 2026-08-27）

レーダが直接測れるのは**方位時刻と斜距離だけ**で、地表のどこを見たかは
以下 3 つの拘束を同時に満たす点として解かれる。

| 拘束 | 内容 | 対応する引数 |
|---|---|---|
| 距離 | 衛星位置から目標までの直線距離 = 斜距離 | `range` |
| ドップラ | 視線方向と速度ベクトルの関係（既定はゼロドップラ） | `doppler`, `wavelength` |
| 地形 | 目標が DEM 面の上にある | `dem` |

Python 側のシグネチャ（確認済み）:

```python
llh = isce3.geometry.rdr2geo(aztime, range, orbit, side,
                             doppler=0.0, wavelength=0.0,
                             dem=DEMInterpolator(), ellipsoid=WGS84)
# -> array([lon, lat, height])  rad, rad, m

aztime, srange = isce3.geometry.geo2rdr(lon_lat_height, ellipsoid, orbit,
                                        doppler, wavelength, side,
                                        threshold=1e-8, maxiter=50,
                                        delta_range=10.0)
```

`rdr2geo` の出力がそのまま `geo2rdr` の入力形式になっているので、往復が書ける。

**実測した往復精度**（高度 700 km の円軌道、斜距離 850 km、DEM 0 m）:

| 検算 | 結果 |
|---|---|
| 求めた点までの距離を測り直す | 指定値との差 2.3e-10 m |
| その点のドップラを計算し直す | 1.8e-12 Hz |
| geo2rdr で戻した方位時刻 | 差 -2.4e-09 s（地上距離で 0.018 mm） |
| geo2rdr で戻した斜距離 | 差 0.0 m |

### 解が存在しないとき（確認済み）

衛星高度より短い斜距離を渡すと電波が地表に届かず、解がない。
このとき **`RuntimeError: rdr2geo failed to converge` を投げる**。
適当な値を返して先に進むことはない。


## 関連ページ

- [[座標系|Coordinate-Systems]]
- [[参照エポックと方位時刻|Reference-Epoch]]
- [[ドップラー|Doppler]]
- [[DEM（数値標高モデル）|DEM]]
- [[ジオコーディング|Geocoding]]
