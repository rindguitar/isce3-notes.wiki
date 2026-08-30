# NISAR データの取得

NISAR の実データ（画像）を手に入れるまでの手順。

## なぜこれが要るか

upstream の open issue 97 件のうち **約 40 件が NISAR プロダクトの仕様適合系**で、
「この属性が無い」「dtype が仕様と違う」といった内容。
**実データを持っていないと確認すらできない**ため、着手先の候補から外していた。

データが手に入ると、この 40 件が射程に入る。

> ✅ **取得まで検証済み**（2026-08-30 に実際にダウンロードした）。
> 検索・認証・取得・ISCE3 での読み込みまで一通り通っている。
> ブラウザ側の手順（入口 1）だけは未検証のまま。

## 全体の流れ

```mermaid
flowchart TB
    ACC["Earthdata Login<br/>アカウントを作る"]
    APP["配布元アプリを認可し<br/>利用許諾に同意する"]
    TOK["ユーザトークンを発行<br/>有効期間 60 日"]
    FIND["granule を探す<br/>検索 API または asf_search"]
    GET["取得する"]

    ACC --> APP
    APP --> TOK
    TOK -->|"認証が要る"| GET
    FIND -->|"認証は不要"| GET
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

## 入口 3: コマンドラインから探す（確認済み）

ブラウザを使わずに検索できる。**2026-08-28 に実行して結果を得た。**

### 検索 API を直接叩く

NASA 共通のメタデータ検索 (CMR)。**認証不要**で、granule 名・サイズ・範囲が取れる。

```bash
curl -s 'https://cmr.earthdata.nasa.gov/search/granules.json?short_name=NISAR_L2_GCOV_PROVISIONAL_V1&page_size=10&sort_key=-start_date'
```

`bounding_box=<西>,<南>,<東>,<北>` で範囲を絞れる。
コレクション短縮名の一覧は `collections.json?keyword=NISAR&provider=ASF` で引ける。

### `asf_search` を使う

**isce3 の conda 環境に既に入っている**（確認済み: 2026-08-28）。

```python
import asf_search as asf
r = asf.granule_search(["NISAR_L1_PR_RSLC_028_152_A_156_2005_DHDH_A_..."])
print(r[0].properties['url'], r[0].geometry)
```

granule 名が分かっていれば、対になる別プロダクトも 4 文字差し替えで引ける。

> ⚠️ **ダウンロードには `~/.netrc` に Earthdata の資格情報が要る。**
> 検索は認証不要だが、取得は認証が要る。手元にはまだ `~/.netrc` が無い（確認済み）。

## 認証（ここが唯一の関門）

検索は認証不要。**ダウンロードだけ Earthdata Login が要る**（認証なしの GET は 401）。

### ⚠️ アカウントを作るだけでは足りない

いちばん引っかかるのがこれ。**配布元ごとにアプリの認可と利用許諾（EULA）への同意が別途要る。**

`asf_search` はこの状態でも次のように言ってくるので、原因が分からなくなる。

```
ASFAuthenticationError: Invalid/Expired token passed
```

**トークンは有効なのにトークンのせいだと言われる。** 実際の応答はこう:

```json
{"status_code":403,
 "error_description":"EULA Acceptance Failure",
 "resolution_url":"https://urs.earthdata.nasa.gov/approve_app?client_id=BO_n7nTIlMljdvU6kRRB3g"}
```

`resolution_url` を開いて承認すれば通る。`BO_n7nTIlMljdvU6kRRB3g` は `asf_search` が
使う ASF の client_id（`ASFSession().edl_client_id` で確認できる）。

> `asf_search` はステータスコードも `error_description` も `resolution_url` も
> 握り潰している。**改善提案の issue を立てる価値がある**（ISCE3 ではなく
> [asf_search](https://github.com/asfadmin/Discovery-asf_search) 側）。

### 資格情報の渡し方

`asf_search` の認証は 3 通り（確認済み: 実装を参照）。

| 方法 | 内容 |
|---|---|
| `auth_with_token(トークン)` | **推奨。** パスワードを保存せずに済み、失効させられる |
| `auth_with_creds(ユーザ名, パスワード)` | 実行時に渡す |
| `auth_with_cookiejar(cookies)` | 取得済み cookie を使い回す |

`~/.netrc` はこれとは別枠で、`rebuild_auth()` 内でリダイレクト時に参照される
補助経路。**必須ではない。**

トークンは https://urs.earthdata.nasa.gov/user_tokens で発行する（JWT、有効期間 60 日）。

### 実測（2026-08-30）

| | |
|---|---|
| 速度 | **約 7 MB/s** |
| RSLC 214 MB | 31 秒 |
| GCOV 323 MB | 45 秒 |

この速度なら 2.8 GB で約 7 分。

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

**一覧は [[NISAR のプロダクト|NISAR-Products]] に集約した**（二重に持つとどちらかが古くなるため）。
ファイル名からモード・偏波・サイズの見当をつける方法は [[granule の命名規則|Granule-Naming]]。

## この作業にどれが要るか

| やりたいこと | 要るもの |
|---|---|
| 仕様適合系の issue を確認する | 該当プロダクトの HDF5。**GCOV / RSLC / GUNW** あたり |
| **ISCE3 を動かす** | **RSLC**（入口）と、**同じ granule の GCOV**（答え合わせ用）を**対で**取る |
| 中身を眺めるだけ | **GCOV を 1 シーン**。地図座標なので解釈が楽 |

> ⚠️ **GCOV だけ落としても ISCE3 を動かしたことにはならない。**
> GCOV は ISCE3 の**出力**であって入力ではない。動かすなら RSLC が要る。
> 理由と比較のやり方は [[処理レベルの連鎖|Processing-Chain]] を参照。

### 地形データ（DEM）も要る

レーダ座標から地図座標へ貼り直すには標高が要る（→ [[DEM（数値標高モデル）|DEM]]）。
ASF に **`NISAR_DEM`** というコレクションがある（確認済み: 2026-08-28）。

- **1°×1° の GeoTIFF タイル、1 枚あたり約 3 MB**、v1.2 / EPSG:4326
- ミッションが公式プロダクトを作るのに使った、修正版 Copernicus DEM そのもの

**これを使うと「差分が DEM 由来か ISCE3 由来か」で悩まずに済む。**
ISCE3 には `stage_dem.py` という取得用ワークフローもあるが、
**この環境では ctest が既知失敗している**ので初手では当てにしない
（→ [[flaky なテストと切り分け|Flaky-Tests]]）。

## 参考

- NISAR Data User Guide (ASF): https://nisar-docs.asf.alaska.edu/
- ASF DAAC のデータアクセスとツール: https://www.earthdata.nasa.gov/centers/asf-daac/data-access-tools
- ASF User Services: uso@asf.alaska.edu

## 関連ページ

- [[処理レベルの連鎖|Processing-Chain]]
- [[NISAR のプロダクト|NISAR-Products]]
- [[granule の命名規則|Granule-Naming]]
- [[DEM（数値標高モデル）|DEM]]
- [[NISAR ミッション|NISAR-Mission]]
- [[軌道暦|Orbit-Ephemeris]]
