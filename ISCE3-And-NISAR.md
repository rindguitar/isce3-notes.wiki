# ISCE3 と NISAR の関係

**最初に読むページ。** ISCE3 が何をするソフトなのか、NISAR とどう繋がっているか。

## 一言でいうと

| | 正体 |
|---|---|
| **NISAR** | **人工衛星のミッション**（NASA と ISRO の共同）。ハードウェアと運用 |
| **ISCE3** | **ソフトウェア**。レーダの生データを画像・地図に変える処理エンジン |

> **ISCE3 は NISAR の「地上側の処理装置」。**
> 衛星が撃った電波の反射を、人が使える形に変える計算を担当する。

## ISCE3 は何をして、何をしないか

**やること: 画像を作ること と、それを地図に貼り直すこと。**
**やらないこと: 物体検出・分類などの解析。** ISCE3 が作った画像を、他の人が解析に使う。

なぜそんな工程が要るのか。**SAR の生データは、それ単体では画像にならない**から。
アンテナに返ってくるのは「どの距離から、どの強さで反射があったか」だけで、
左右の区別すらつかない。衛星が飛びながら何千発もパルスを撃ち、
**その全部を計算で合成して初めて像が結ぶ**（→ [[SAR（合成開口レーダ）|Synthetic-Aperture-Radar]]）。

この「計算で像を結ばせる」ところから ISCE3 の担当が始まる。
工程の全体像は [[処理レベルの連鎖|Processing-Chain]] を参照。

## 誰が作り、誰が回しているか

**ISCE3 を開発しているのと、それを使って製品を量産しているのは別の組織。**

```mermaid
flowchart LR
    ADT["ADT<br/>アルゴリズム開発チーム"]
    SDS["SDS<br/>科学データ運用系"]
    ASF["ASF<br/>配布機関"]
    USER["利用者"]

    ADT -->|"ISCE3 を Docker で納品"| SDS
    SDS -->|"プロダクトを量産"| ASF
    ASF -->|"ダウンロード"| USER
```

| 略語 | 意味 |
|---|---|
| **ADT** | Algorithm Development Team。**ISCE3 を開発している側** |
| **SDS** | Science Data System。**実際にデータを処理・配布する運用系** |
| **QA** | Quality Assurance。品質確認のソフトウェア |

確認済み: `docs/maintainer/docker-image-updates.md` に
「ADT が Docker イメージを SDS に納品する」と明記されている。

🔑 **だから、ASF から落とせる NISAR プロダクトは ISCE3 の出力。**
手元の ISCE3 で同じ設定を与えれば**再現できる**
（→ [[NISAR データの取得|NISAR-Data-Access]]）。

## コードの構成が、関係をそのまま映している

`python/packages/` の下が **2 つに分かれている**（確認済み: 2026-09-11）。

| パッケージ | 中身 | 性格 |
|---|---|---|
| **`isce3`** | `core` `geometry` `geocode` `focus` `signal` `unwrap` `io` ほか | **汎用のアルゴリズム。**どの衛星にも使える道具箱 |
| **`nisar`** | `products` `workflows` `mixed_mode` `pointing` ほか | **NISAR 固有。**製品仕様・ワークフロー・読み書き |

> **`isce3` は「SAR の計算ライブラリ」、`nisar` は「それを NISAR 用に組み立てた層」。**

各モジュールの役割は [[ISCE3 のサブモジュール|ISCE3-Submodules]] に一覧がある。

## ISCE3 は NISAR 専用ではない

**別の衛星のデータも扱える**（確認済み: 2026-09-11）。

* `isce3/stripmap/readers/l1/ALOS2/`、`l0raw/ALOS/` — 日本の ALOS / ALOS2 のリーダ
* 同梱テストデータにも ALOS PALSAR（`ALPSRP…`）や Envisat 由来のものが入っている

NISAR の処理基盤として開発されているが、**作りは汎用**。

## よくある勘違い

| 勘違い | 実際 |
|---|---|
| ISCE3 は NISAR 専用のソフト | ❌ 汎用の SAR ライブラリ。ALOS などにも対応 |
| ISCE3 は画像を解析する | ❌ **画像を作って地図に貼るまで。**解析は利用者の仕事 |
| GCOV を入力にできる | ❌ GCOV は**出力**。動かすには RSLC が要る |
| NISAR = ISCE3 | ❌ NISAR はミッション、ISCE3 はその処理ソフト |
| ASF のプロダクトは別のソフト製 | ❌ **ISCE3（を SDS が回したもの）**。だから手元で再現できる |

## 関連ページ

- [[処理レベルの連鎖|Processing-Chain]] - L0B → RSLC → GCOV という工程の全体像
- [[NISAR ミッション|NISAR-Mission]] - ADT / SDS / QA の役割
- [[NISAR のプロダクト|NISAR-Products]] - どんな製品が作られるか
- [[ISCE3 のサブモジュール|ISCE3-Submodules]] - 22 モジュールが何を担当するか
- [[SAR（合成開口レーダ）|Synthetic-Aperture-Radar]] - なぜ計算しないと画像にならないか
- [[ISCE3 を支える学問分野|Disciplines]] - どの学問に立っているか
