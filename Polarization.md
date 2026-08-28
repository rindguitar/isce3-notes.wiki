# 偏波（polarization）

## 偏波 (polarization)

電波の振動方向。**送信の偏波、受信の偏波の順**に 2 文字で書く。

直線偏波（H = 水平、V = 垂直）の組み合わせで 4 通り。

`HH` / `HV` / `VH` / `VV`

組み合わせによって反射の仕方が変わるので、地表の性質を推定できる。
これを扱うのが**偏波 SAR (PolSAR)**。

### ISCE3 が受け付けるのは 8 通り（確認済み: 2026-08-28）

直線偏波だけでなく、**円偏波での送信**も型として認めている。

```python
# nisar/mixed_mode/logic.py の PolChannel
valid_pols = {"HH", "HV", "VH", "VV", "LH", "LV", "RH", "RV"}
```

`L` は左回り、`R` は右回りの円偏波。**送信側にのみ現れる**（受信は H か V）。

> ⚠️ **`polsar` モジュールは偏波処理一般ではない。** 中身は `symmetrize.h` 1 本だけで、
> **クロスポール成分の対称化**をするもの（確認済み: 2026-08-28）。
> ISCE3 の仕事は GCOV が共分散行列を出すところまでで、
> その先の偏波分解などは守備範囲外（→ [[ISCE3 のサブモジュール|ISCE3-Submodules]]）。

## granule 名に出てくる偏波コード

ファイル名では 2 文字に圧縮される（`SH` `DH` `QP` など）。
対応表は [[granule の命名規則|Granule-Naming]] にある。


## 関連ページ

- [[SAR（合成開口レーダ）|Synthetic-Aperture-Radar]]
- [[NISAR のプロダクト|NISAR-Products]]
- [[granule の命名規則|Granule-Naming]]
- [[ISCE3 のサブモジュール|ISCE3-Submodules]]
