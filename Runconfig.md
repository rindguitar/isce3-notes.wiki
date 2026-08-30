# runconfig（ワークフローの設定）

**ISCE3 の NISAR ワークフローは、YAML ファイル 1 つで駆動する。**
入力・出力・処理パラメータをすべてここに書く。

```bash
python -m nisar.workflows.gcov my_runconfig.yaml
```

## 既定値と上書きの二段構え

**利用者が書くのは「既定値と違うところ」だけでよい。**

| 場所 | 中身 |
|---|---|
| `~/isce3/share/nisar/defaults/` | ワークフローごとの既定値（`focus` `gcov` `gslc` `insar` `static`） |
| `~/isce3/share/nisar/schemas/` | 検証用スキーマ（上記 + `rslc_calibration`） |

読み込みの流れ（確認済み: 2026-08-30、`nisar/workflows/runconfig.py`）:

1. `defaults/<ワークフロー名>.yaml` を読む
2. 利用者の YAML を **yamale** でスキーマ検証する
3. `helpers.deep_update()` で既定値に上書きする

**スキーマ違反はここで弾かれる**ので、項目名を間違えると実行前に分かる。

既定値ファイルはコメントが手厚く、選択肢と既定がその場に書いてある。
**設定項目を調べるときは、まず `defaults/` を読むのが早い。**

```yaml
# share/nisar/defaults/gcov.yaml より
# Output type (defines the terrain radiometry convention for
# the output). Choices:
# "gamma0" (default)
# "sigma0"
output_type: gamma0
```

## 最低限の骨格（GCOV の例）

```yaml
runconfig:
    name: 任意の名前
    groups:
        input_file_group:
            input_file_path: <RSLC の .h5>          # REQUIRED
        dynamic_ancillary_file_group:
            dem_file: <DEM>                          # REQUIRED
            tec_file: <TEC の .json>                 # 任意（電離層補正に使う）
            orbit_file: <軌道の .xml>                # 任意（省略時は RSLC 内の軌道）
        product_path_group:
            product_path: <出力先>
            scratch_path: <作業用>
            sas_output_file: <出力ファイル>
        primary_executable:
            product_type: GCOV
        processing:
            geocode:
                output_epsg: 3031
                output_posting: {A: {x_posting: 80, y_posting: 80}, B: {...}}
                top_left:     {x_abs: ..., y_abs: ...}
                bottom_right: {x_abs: ..., y_abs: ...}
        worker:
            gpu_enabled: False
```

**`top_left` / `bottom_right` で出力範囲を絞れる。** 大きい RSLC でも
一部だけ処理できるので、手元の資源が足りないときに効く。

## 🔑 プロダクトが自分の作られ方を持っている

**これが実務上いちばん効く。**

NISAR の公式プロダクトは、**それを作った runconfig の全文を HDF5 の中に埋め込んでいる**
（確認済み: 2026-08-30、実データで確認）。

```
/science/LSAR/GCOV/metadata/processingInformation/parameters/runConfigurationContents
```

実測では **5912 文字**の YAML がそのまま入っていた。
さらに同じ `processingInformation` の下に、使った入力そのものも記録されている。

| 場所 | 中身 |
|---|---|
| `inputs/l1SlcGranules` | 入力 RSLC の granule 名 |
| `inputs/demSource` | DEM の説明（版・由来・投影） |
| `inputs/orbitFiles` | 軌道暦ファイル名 |
| `inputs/tecFiles` | TEC ファイル名 |
| `algorithms/` | 使ったアルゴリズム名と論文 DOI |
| `parameters/` | 実際に効いた設定値 |
| `algorithms/softwareVersion` | **ISCE3 のバージョン** |

**推測で runconfig を組む必要がない。** 公式プロダクトを 1 つ落とせば、
それと同じ条件を再現できる。[[処理レベルの連鎖|Processing-Chain]]の「答え合わせ」は
これがあって初めて成立する。

> 2026-08-30 に実際にこの方法で公式 GCOV を再現し、
> 有効画素マスクが 100.0000% 一致、値の相対差が保存精度未満に収まった。

## 出力は非可逆に圧縮できる

```yaml
output:
    output_gcov_terms:
        mantissa_nbits: 16
        compression_level: 1
```

`mantissa_nbits` は**浮動小数の仮数部を切り詰める**指定。
公式 GCOV は 16 ビットを使っている。相対精度が **2⁻¹⁶ ≈ 1.5e-05** に落ちる代わりに、
gzip の効きがよくなってファイルが小さくなる。

**比較するときはこれを揃える。** 揃えないと、圧縮による差なのか処理の差なのか
区別できなくなる。

## 関連ページ

- [[処理レベルの連鎖|Processing-Chain]]
- [[地形補正（RTC）と後方散乱の正規化|Radiometric-Terrain-Correction]]
- [[NISAR のプロダクト|NISAR-Products]]
- [[NISAR データの取得|NISAR-Data-Access]]
- [[軌道暦|Orbit-Ephemeris]]
