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

## 他の衛星はどう扱うか — 「入口で NISAR 形式に変換する」

⚠️ **「他の衛星にも対応しているから、処理の全段で各衛星に対応している」わけではない。**
そこは誤解しやすい。実際は逆で、**入口で NISAR 形式に詰め替えてから、
以降は同じ NISAR のパイプラインに流す**（確認済み: 2026-09-16）。

根拠は変換スクリプトの説明文そのもの。

```
share/nisar/examples/alos2_to_nisar_l1.py
  "Package ALOS-2 L1 stripmap data into NISAR L1 RSLC HDF5"
   ↑ ALOS-2 のデータを NISAR の L1 RSLC 形式に「詰める」

share/nisar/examples/alos_to_nisar_l0b.py
  "Package ALOS L0 stripmap data into NISAR L0B HDF5"
```

```mermaid
flowchart LR
    ALOS["ALOS / ALOS-2<br/>のデータ"]
    CONV["変換<br/>alos*_to_nisar_*.py"]
    NISAR["NISAR 形式<br/>L0B / RSLC"]
    PIPE["以降は共通の<br/>NISAR パイプライン"]

    ALOS --> CONV --> NISAR --> PIPE
```

**維持されている主経路は NISAR**（確認済み: 2026-09-16）。

| | 数 |
|---|---|
| ctest の総数 | 237 |
| `nisar` 関連 | **61** |
| `stripmap`（ALOS 系）関連 | **0** |

`isce3/stripmap/` は `nisar` パッケージからは一度も参照されておらず、
使われるのは `share/nisar/examples/` の変換スクリプトだけ。

🔑 **だから NISAR 向けの修正を書くとき、他衛星への配慮は要らない。**
`nisar/products/writers/` の中は NISAR 専用の層。

## よくある勘違い

| 勘違い | 実際 |
|---|---|
| ISCE3 は NISAR 専用のソフト | ❌ 汎用の SAR ライブラリ。ALOS などにも対応 |
| ISCE3 は画像を解析する | ❌ **画像を作って地図に貼るまで。**解析は利用者の仕事 |
| GCOV を入力にできる | ❌ GCOV は**出力**。動かすには RSLC が要る |
| NISAR = ISCE3 | ❌ NISAR はミッション、ISCE3 はその処理ソフト |
| ASF のプロダクトは別のソフト製 | ❌ **ISCE3（を SDS が回したもの）**。だから手元で再現できる |
| 他衛星対応 = 全段で各衛星に対応 | ❌ **入口で NISAR 形式に変換**し、以降は共通の経路 |

## 関連ページ

- [[処理レベルの連鎖|Processing-Chain]] - L0B → RSLC → GCOV という工程の全体像
- [[NISAR ミッション|NISAR-Mission]] - ADT / SDS / QA の役割
- [[NISAR のプロダクト|NISAR-Products]] - どんな製品が作られるか
- [[ISCE3 のサブモジュール|ISCE3-Submodules]] - 22 モジュールが何を担当するか
- [[SAR（合成開口レーダ）|Synthetic-Aperture-Radar]] - なぜ計算しないと画像にならないか
- [[ISCE3 を支える学問分野|Disciplines]] - どの学問に立っているか
