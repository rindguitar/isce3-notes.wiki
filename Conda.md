# conda

## conda

### 何をするものか

**プログラムとその依存関係を、隔離された箱の中に入れて管理するツール。**

Python パッケージだけでなく、**C++ ライブラリやコンパイラも同じ仕組みで扱える**のが
`pip` との決定的な違い。ISCE3 は GDAL・HDF5・Eigen といった C++ ライブラリに
依存するので、conda が向いている。

### Miniforge

conda の配布形態のひとつ。**conda-forge を既定チャネルにした最小構成**。
ISCE3 の公式ドキュメントもこれを推奨している。

| 配布 | 特徴 |
|---|---|
| Anaconda | 大量のパッケージ同梱。商用利用にライセンス上の注意 |
| Miniconda | 最小構成。既定チャネルは Anaconda 社のもの |
| **Miniforge** | 最小構成 + conda-forge 既定。**これを使った** |

### チャネル (channel)

パッケージの配布元。`conda-forge` はコミュニティ運営の最大手。

`environment.yml` の記述:

```yaml
channels:
  - conda-forge
  - nodefaults
```

`nodefaults` は「Anaconda 社の既定チャネルを**使うな**」という指定。
配布元を混ぜるとライブラリの噛み合わせが壊れやすいため。

### 環境 (environment)

**隔離された箱そのもの。** 名前を付けて管理する。

```
~/miniforge3/                 conda 本体
  └── envs/
       └── isce3/             ← これが「環境」。この中に全部入っている
            ├── bin/python
            ├── lib/
            └── include/
```

重要なのは、**環境はディレクトリに紐づかない**こと。

| ツール | 置き場所 | 参照方法 |
|---|---|---|
| npm | `<project>/node_modules` | プロジェクト内から自動解決 |
| venv | `<project>/.venv` | パス指定 |
| **conda** | **`~/miniforge3/envs/<名前>`** | **名前で参照** |

だから isce3 の環境をクローンの中に作らなかった。
conda の標準的な使い方ではないうえ、リポジトリが汚れる。

### `conda activate` は「起動」ではない

**プロセスは 1 つも立たない。** シェルの環境変数を書き換えているだけ。

```bash
conda activate isce3
```

これがやること:
- `PATH` の先頭に `~/miniforge3/envs/isce3/bin` を追加
- `activate.d/*.sh` を順に実行

ターミナルを閉じても「何かが止まる」わけではない。停止操作は不要。

### `environment.yml`

環境の設計図。「何を入れるか」を書いたファイル。

```yaml
name: isce3
dependencies:
  - eigen>=3.3
  - gdal>=3.6
```

### バージョン指定の書き方

| 書き方 | 意味 |
|---|---|
| `eigen>=3.3` | 3.3 以上。**上限なし** |
| `eigen<4` | 4 未満 |
| `hdf5>=1.10.2,!=1.14.0` | 1.10.2 以上、ただし 1.14.0 は除外 |
| `pybind11=2.13.6` | ちょうどこの版 |

**ISCE3 の `environment.yml` はほぼ全て下限のみ。** 上限がない。
そのため conda は常に最新を入れようとし、
メジャーバージョンが上がった依存で壊れる。
今回これで 4 回連続で壊れた（eigen / gdal / pybind11 / gcc）。

### セマンティックバージョニング

`3.4.0` のような 3 つ組を **メジャー.マイナー.パッチ** と読む慣習。

| 位置 | 上がるとき |
|---|---|
| メジャー | 互換性が壊れる変更 |
| マイナー | 機能追加（互換性は保つ） |
| パッチ | バグ修正 |

**メジャーが上がったら壊れて当然**という前提の仕組み。
だから「壊れたらまずメジャーバージョンを疑う」が有効。

### spec file

`environment.yml` が「条件」なのに対し、spec file は
**解決済みの具体的なバージョンを全部並べたもの**。完全に同じ環境を再現できる。

ISCE3 は Docker イメージ用にこれを持っている（`tools/` 配下、未確認）。
`environment.yml` の緩さを根本的に避けたいなら、こちらへの乗り換えを検討する。


## 関連ページ

- [[環境変数と activate フック|Environment-Variables]]
- [[Python のパッケージング|Python-Packaging]]
- [[依存の取得方法|Dependency-Fetching]]
