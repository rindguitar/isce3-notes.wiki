# granule の命名規則

**granule** = 観測 1 シーン分のファイル。NISAR のファイル名は長いが、全部意味がある。
**名前を読めるとダウンロードする前に中身とサイズの見当がつく**ので、無駄な取得を減らせる。

> ✅ **ISCE3 のソースと、実データの両方で裏を取ってある**（確認済み: 2026-08-30）。
> 命名規則そのものは JPL の内部文書 **D-102255B** が正本で、それは手元にない。
> ただし ISCE3 が granule ID を組み立てるコードにテンプレートが書かれており、
> さらに実際に落とした NISAR プロダクトの `identification` と全フィールドを照合した。

## テンプレート

`python/packages/nisar/products/writers/BaseWriterSingleInput.py` の
`get_granule_id_single_input()` の docstring に、そのまま載っている。

```
NISAR_IL_PT_PROD_CYL_REL_P_FRM_{MODE}_{POLE}_S_{StartDateTime}_{EndDateTime}_CRID_A_C_LOC_CTR.EXT
```

実例と突き合わせるとこうなる。

```
NISAR_L1_PR_RSLC_028_152_A_156_2005_DHDH_A_20260823T185248_20260823T185253_P05023_N_P_J_001
```

| 記号 | 値 | 意味 |
|---|---|---|
| `IL` | `L1` | 処理レベル |
| `PT` | `PR` | **処理種別。`PR` = nominal（定常生産） / `OD` = custom（随時処理）** |
| `PROD` | `RSLC` | プロダクト種別 |
| `CYL` | `028` | サイクル番号 |
| `REL` | `152` | トラック番号（相対軌道） |
| `P` | `A` | 軌道の向き。昇交 `A` / 降交 `D` |
| `FRM` | `156` | フレーム番号 |
| `MODE` | `2005` | 帯域モード（下記） |
| `POLE` | `DHDH` | 偏波（下記） |
| `S` | `A` | **未確定**（下記） |
| `StartDateTime` | `20260823T185248` | 観測開始。`YYYYMMDDTHHMMSS`、UTC、ゼロドップラ基準 |
| `EndDateTime` | `20260823T185253` | 観測終了 |
| `CRID` | `P05023` | 処理版の識別子（Composite Release ID）。6 桁英数 |
| `A` | `N` | **未確定**（下記） |
| `C` | `P` | **フレーム被覆**（下記） |
| `LOC` | `J` | **処理センター。JPL なら `J`、それ以外は `X`** |
| `CTR` | `001` | 通番 |

### 実データとの照合（確認済み: 2026-08-30）

実際に落とした RSLC の `/science/LSAR/identification` と突き合わせた結果。

対象: `NISAR_L1_PR_RSLC_028_168_D_126_0005_NASV_A_20260824T211408_20260824T211412_P05023_N_P_J_001`

| 記号 | ファイル名の値 | メタデータ | |
|---|---|---|---|
| `IL` | `L1` | `productLevel = L1` | ✅ |
| `PT` | `PR` | **`processingType = PR`** | ✅ |
| `PROD` | `RSLC` | `productType = RSLC` | ✅ |
| `REL` | `168` | `trackNumber = 168` | ✅ |
| `P` | `D` | `orbitPassDirection = Descending` | ✅ |
| `FRM` | `126` | `frameNumber = 126` | ✅ |
| `MODE` | `0005` | `listOfFrequencies = ['B']`、`frequencyB` の帯域 **5.0 MHz** | ✅ |
| `POLE` | `NASV` | 周波数 A なし、`frequencyB` の偏波 `['VV']` | ✅ |
| `StartDateTime` | `20260824T211408` | `zeroDopplerStartTime = 2026-08-24T21:14:08` | ✅ |
| `EndDateTime` | `20260824T211412` | `zeroDopplerEndTime = 2026-08-24T21:14:12.99` | ✅ |
| `CRID` | `P05023` | `compositeReleaseId = P05023` | ✅ |
| `C` | `P` | **`isFullFrame = False`** | ✅ |
| `LOC` | `J` | **`processingCenter = J`** | ✅ |

**時刻はゼロドップラ時刻**で、終了時刻は切り捨てられている（`21:14:12.99` → `211412`）。

### ⚠️ `PR` は「PROVISIONAL」ではない

紛らわしいが、**`PT` は成熟度ではなく処理種別**。
BETA コレクションの granule も `PR` を持っている（確認済み: 2026-08-28、検索 API で実物を確認）。

```
NISAR_L2_PR_GCOV_002_109_D_063_4005_DHDH_A_..._X05010_N_P_J_001   ← BETA だが PR
NISAR_L2_PR_GCOV_028_167_A_144_0005_NASV_A_..._P05023_N_P_J_001   ← PROVISIONAL
```

**成熟度の違いは CRID の頭文字に出ている**（BETA が `X`、PROVISIONAL が `P`）。
コレクション名でも区別できる。

## 帯域モード（MODE、4 桁）

**`<周波数 A の帯域><周波数 B の帯域>`（MHz、2 桁ずつゼロ埋め）。**

NISAR の L バンドは 2 つの副帯域を同時に使える（`freq_id` は `"A"` か `"B"` の 2 値。
確認済み: `nisar/mixed_mode/logic.py` の `PolChannel`）。

| 値 | 意味 |
|---|---|
| `77` / `40` / `20` / `05` | その帯域幅（MHz）で観測した |
| `00` | **その周波数を使っていない** |

ISCE3 は `["40", "20", "77", "05"]` 以外を見ると警告を出す。
`00` は副帯域が無い場合にのみ入る。

```python
if freq not in freq_pols_dict.keys():
    mode_str += '00'
    pol_mode_str += 'NA'
    continue
```

**モードの `00` と偏波の `NA` は必ず同時に立つ。** 同じ `if` で書かれているため。

## 偏波（POLE、4 文字）

**`<周波数 A の偏波><周波数 B の偏波>`** で 2 文字ずつ。
`nisar/products/granule_id.py` の `POL_MAPPING` が正本。

| 記号 | 中身 | 意味 |
|---|---|---|
| `SH` | HH | 単一偏波（H 送信・H 受信） |
| `SV` | VV | 単一偏波（V 送信・V 受信） |
| `DH` | HH + HV | 2 偏波（H 送信） |
| `DV` | VV + VH | 2 偏波（V 送信） |
| `CL` | LH + LV | 円偏波（左回り送信） |
| `CR` | RH + RV | 円偏波（右回り送信） |
| `QP` | HH + HV + VH + VV | 4 偏波 |
| `QD` | HH + VV | 同偏波のみ。**InSAR が 4 偏波入力から同偏波だけ処理したとき** |
| `NA` | （空） | **その周波数が存在しない** |

`NA` は空集合に対応する（`frozenset({}): "NA"`）。
偏波そのものの意味は [[偏波|Polarization]] を参照。

## フレーム被覆（C）

**サイズに直結する。** 値は `F` / `P` / `X`。

`nisar/products/writers/SLC.py` の `fill_partial_granule_id()` で決まる。

```python
overlap = isce3.geometry.compute_polygon_overlap(frame_polygon, image_polygon)
coverage = "F" if overlap >= coverage_threshold else "P"
```

- **狙ったフレームの多角形と、実際に写った多角形の重なり率**で決める
- しきい値の既定は **0.75**
- 重なりを計算できなかった場合は `X` が入る

実測（確認済み: 2026-08-28）:

```
028_139_A_023_2005_DHDH_A_..._N_P_J_001    2,402 MB   ← 部分
028_139_A_024_2005_DHDH_A_..._N_F_J_001   14,348 MB   ← フル
```

**まず `_P_` を探すのが、小さい granule を見つける近道。**

## まだ確定していない 2 つ

**この 2 つは ISCE3 が埋めていない。** ISCE3 は `{MODE}` `{POLE}` `{StartDateTime}`
`{EndDateTime}` `{C}` だけを差し替え、**残りは runconfig の `partial_granule_id` に
最初から書かれた状態で渡ってくる**（確認済み: `get_granule_id_single_input()`）。
つまり値を決めているのは ISCE3 の外側なので、このリポジトリからは追い切れない。

### `S`（偏波の次、観測値 `A` / `M`）

**混合モードではないかと考えている。** 状況証拠は 3 つ。

- ISCE3 に `isMixedMode` という識別フィールドがある
- 実データでも `M` は帯域が切り替わる区間（同じフレームに `2005..._M` と
  `4005..._A` が併存）にだけ現れた
- 実物 1 件で照合したところ、**`S = A` に対して `isMixedMode = False`**
  （確認済み: 2026-08-30）。矛盾しない

ただし `M` の実物をまだ開いていないので確定はしない。

### `A`（CRID の次、観測値 `N` / `F` / `P`）

**⚠️ 軌道暦の種別だという仮説は反証された**（2026-08-30）。

観測値 `N` / `F` / `P` が `NOE` / `FOE` / `POE` の頭文字と一致するため
軌道暦の種別だと推定していたが、実物を開いたら食い違った。

```
metadata/orbit/orbitType   = MOE   ← 軌道暦は MOE（中精度）
ファイル名の該当フィールド = N     ← M ではない
```

同じプロダクトの `isUrgentObservation = False` とは整合するが、
それだと観測値に `F` や `P` が現れる説明がつかない。**現時点で不明。**

> 推定を書くときは、後で反証できる形（どの値を見れば否定できるか）で
> 書いておくと、実物が手に入ったときに一発で片が付く。今回がその実例。

## サイズは「モード × 被覆」でほぼ決まる

実測（確認済み: 2026-08-28）。**同じプロダクト種別でも 100 倍以上の開きがある。**

| 例 | RSLC | 対になる GCOV |
|---|---|---|
| `0005 NASV` 部分（南極） | 205 MB | 308 MB |
| `2005 DHDH` 部分（ニュージーランド） | 2,327 MB | 434 MB |
| `4005 DHDH` 部分（北イタリア） | 3,476 MB | 1,178 MB |
| `4005 DHDH` フル（北海道） | 25,217 MB | 5,933 MB |

**陸域は高分解能・2 偏波が既定**なので、山地や都市を狙うと自動的に大きくなる。
日本上空の RSLC を検索した範囲では、**最小でも 14 GB、モードは `DHDH` の 20/40 MHz のみ**だった。

### RSLC と GCOV は同じ名前で対になる

プロダクト種別の 4 文字を差し替えるだけで、もう片方が引ける（確認済み: 2026-08-28）。

```
NISAR_L1_PR_RSLC_028_152_A_156_2005_DHDH_A_...   ← 入力
NISAR_L2_PR_GCOV_028_152_A_156_2005_DHDH_A_...   ← 同じ観測から作られた公式の出力
```

**同じ観測から作られるので `MODE` も `POLE` も一致する。**
これが[[処理レベルの連鎖|Processing-Chain]]の「答え合わせ」を可能にしている。

## 関連ページ

- [[NISAR のプロダクト|NISAR-Products]]
- [[NISAR データの取得|NISAR-Data-Access]]
- [[処理レベルの連鎖|Processing-Chain]]
- [[偏波|Polarization]]
