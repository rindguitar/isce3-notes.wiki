# git の基礎

## git の基礎

**変更履歴を記録するツール。** 「いつ・誰が・何を変えたか」を全部残す。

| 用語 | 意味 |
|---|---|
| **リポジトリ (repository)** | 履歴を含むプロジェクト全体。「リポ」と略される |
| **コミット (commit)** | 変更の記録 1 単位。スナップショット |
| **ブランチ (branch)** | 履歴の枝。並行して別の作業を進められる |
| **HEAD** | いま自分がいる位置 |
| **リモート (remote)** | ネット上にあるリポジトリの別名 |
| **クローン (clone)** | リモートを手元に複製すること |

### 作業の流れ

```
編集  →  git add（記録する対象を選ぶ） →  git commit（記録する） →  git push（送る）
```

`git add` を挟むのは、**変更の一部だけをコミットできる**ようにするため。

### よく使う確認コマンド

```bash
git status          # いま何が変わっているか
git status --short  # 短縮表示。何も出なければ「変更なし」
git log --oneline   # 履歴を 1 行ずつ
git diff            # 変更内容の詳細
```

今回 `git -C ~/isce3 status --short` を繰り返し実行して
「リポジトリを汚していない」ことを確認していた。
`-C <パス>` は「そのディレクトリで実行する」という指定。


## コミットメッセージ

慣習として、こう書く:

```
Fix the troposphere phase screen datacube across the dateline

（空行）
なぜこの変更が必要だったか、何をしたかの説明。
```

- 1 行目は**要約**。50〜72 文字程度、命令形（`Fix`, `Add`, `Remove`）
- 空行を 1 つ空ける
- 以降に詳細

ISCE3 の実際の履歴もこの形式:

```
0d1600d8 Update STATIC workflow for new water mask spec (#334)
be7b3d99 Fix failing unit test test.cxx.isce3.io.raster.raster (#348)
```

末尾の `(#334)` は PR 番号。


## `.gitignore`

**git に記録させないファイルの一覧。**
ビルド生成物やエディタの設定など、履歴に残す意味のないものを書く。

今回はビルドディレクトリを**リポジトリの外**（`~/isce3-build`）に置いたので、
`.gitignore` を気にする必要がなくなった。


## 関連ページ

- [[fork と upstream|Fork-And-Upstream]]
- [[プルリクエスト|Pull-Request]]
- [[コード品質のツール|Code-Quality-Tools]]
