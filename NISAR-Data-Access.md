# NISAR データの取得

NISAR の実データ（画像）を手に入れるまでの手順。

## なぜこれが要るか

upstream の open issue 97 件のうち **約 40 件が NISAR プロダクトの仕様適合系**で、
「この属性が無い」「dtype が仕様と違う」といった内容。
**実データを持っていないと確認すらできない**ため、着手先の候補から外していた。

データが手に入ると、この 40 件が射程に入る。

> ⚠️ **未検証。** 2026-08-27 時点で NASA / ASF の公開ドキュメントを読んで整理したもので、
> **実際にダウンロードして確かめていない。** 実行したら結果をこのページに反映する。

## 全体の流れ

```mermaid
flowchart LR
    EDL["Earthdata Login<br/>無料アカウント"]
    SEARCH["Earthdata Search<br/>コレクションを絞る"]
    GRAN["granule を選ぶ<br/>観測 1 シーン"]
    DL["受け取る<br/>ダウンロード または S3"]
    FORUM["Earthdata Forum<br/>詰まったら質問する"]

    EDL --> SEARCH
    SEARCH --> GRAN
    GRAN --> DL
    SEARCH -.-> FORUM
```

## 前提: Earthdata Login

NASA 共通のアカウント（無料）。**これが無いと検索はできてもダウンロードできない。**
Earthdata Search の右上 `Log In` から認証する。

## 入口 1: Earthdata Search でデータを探す

https://search.earthdata.nasa.gov/search

JavaScript 必須の画面なので、`curl` や `WebFetch` では中身が取れない。ブラウザで開く。

### 1. 検索語を入れる

| 入れる語 | 何が出るか |
|---|---|
| `nisar_` | NISAR のコレクション全部 |
| `nisar provisional` | 較正済みのデータセット |
| `nisar*beta` | 較正前のデータセット |
| `NISAR_L2_GCOV_PROVISIONAL_V1` | 短縮名の直打ち。狙いが決まっているとき |

### 2. 左の絞り込みパネル

- **Platforms** → `Space-based Platforms` → `Earth Observation Satellites` → `NISAR`
- **Processing Levels** → Level 1 / 2 / 3
- **Organization** → `Alaska Satellite Facility`（NISAR の L バンドはここが配布元）

### 3. 範囲と期間で絞る

| 絞り方 | できること |
|---|---|
| **Spatial** | 地図上に矩形・多角形・円を描く／座標を直接入力／Shapefile・KML・GeoJSON・GeoRSS をアップロード |
| **Temporal** | 開始日と終了日を指定。毎年同じ期間、という指定もできる |

### 4. granule を選んで受け取る

コレクションをクリックすると **granule**（観測 1 シーン分のファイル）の一覧になる。
ダウンロードアイコンを押すと 3 通りの受け取り方が出る。

| タブ | 何ができるか |
|---|---|
| **Download Files** | ファイル名の横のアイコンから直接ダウンロード |
| **AWS S3 Access** | S3 のパスを取得。**大きいファイルを落とさずクラウド上で直接処理できる** |
| Harmony 経由 | GeoTIFF のレイヤ単位で切り出して取得 |

## 入口 2: Earthdata Forum で聞く

https://forum.earthdata.nasa.gov/viewforum.php?f=7

NASA の各 DAAC（ASF, LP DAAC, GES DISC ほか）の担当者と利用者コミュニティが答える場。
質問は 6,505 件あり、分野別・データセンター別に整理されている。

NISAR の話題も実際に立っている（例:「Data gap from July 28」
「NISAR - Availability and schedule of access in the Opera Viewer」）。

**ここは「バグかどうか」を確かめる場としても使える。**
ISCE3 側に issue を立てる前に、プロダクト側の既知の問題ではないかをここで確認できる。
処理系（ISCE3）の問題なのか、配布物の問題なのかを切り分けられる。

> ⚠️ フォーラムの URL に `sid=...` が付いていることがある。**これはセッション ID** なので、
> 共有したり記録に残したりするときは外す。上のリンクは `f=7` までに落としてある。

## いま何が取れるか（2026-08-27 時点）

| 版 | 公開 | 状態 |
|---|---|---|
| **PROVISIONAL** | 2026-07-20 | 較正済み。限られた検証サイトで検証済み。**L0 〜 L3 の全プロダクト**。L0B (RRSD) はこの版が初 |
| BETA | 2026-02 | 較正前。まだ入手できるが**処理ソフトが違うので PROVISIONAL と混ぜない** |

- **観測範囲**: 2026-06-17 以降の全取得ぶん。ほぼ全陸域
- **遅延**: RRSD が 2〜10 時間、L1 〜 L3 が 36〜72 時間
- ⚠️ **低緯度では要求を満たすが、電離層変動の大きい高緯度では精度が落ちる**
- S バンドの少量サンプルは ISRO の Bhoonidhi から

## プロダクトの種類

| 版 | 短縮名 | 中身 | 画素間隔 |
|---|---|---|---|
| L0B | **RRSD** | 補正・整列済みの生パルスデータ | — |
| L1 | **RSLC** | レーダ座標の複素画像。偏波ごと | レーダ座標なので該当なし |
| L1 | **RIFG** | 楕円体高で補正した**巻き付いた**干渉画像 + コヒーレンス | 30 m |
| L1 | **ROFF** | 密なピクセルオフセット（雪氷用） | 90 m |
| L1 | **RUNW** | **アンラップ済み**差分干渉画像 + 電離層 | 80 m |
| L2 | **GSLC** | 地図座標に貼り直した複素画像 + 水域・シャドウマスク | 5〜40 m |
| L2 | **GOFF** | 地理座標のピクセルオフセット | 80 m |
| L2 | **GCOV** | 地形補正済みの偏波共分散行列（後方散乱） | 10 / 20 / 80 m |
| L2 | **GUNW** | 地理座標のアンラップ済み差分干渉画像 | 80 m（巻き付き版は 20 m） |
| L3 | **SME2** | 土壌水分 3 種（DSG / PMI / TSR） | 200 m（サハラは 500 m） |

## この作業にどれが要るか

| やりたいこと | 要るもの |
|---|---|
| 仕様適合系の issue を確認する | 該当プロダクトの HDF5。**GCOV / RSLC / GUNW** あたり |
| ISCE3 のワークフローを端から回す | **RSLC** が入口 |
| まず何か 1 つ見る | **GCOV を 1 シーン**。地図座標なので中身の解釈が楽 |

**次の一歩は「1 シーン落として HDF5 の構造を見る」。**
仕様適合系の issue は「この階層にこの属性が無い」という指摘なので、
実物の階層構造が見えれば検証できる。

## 参考

- NISAR Data User Guide (ASF): https://nisar-docs.asf.alaska.edu/
- ASF DAAC のデータアクセスとツール: https://www.earthdata.nasa.gov/centers/asf-daac/data-access-tools
- ASF User Services: uso@asf.alaska.edu
