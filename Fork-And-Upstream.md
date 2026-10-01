# fork と upstream

## fork と upstream

### fork（フォーク）

**他人のリポジトリを、自分のアカウントにコピーすること。** GitHub の機能。

なぜ必要かというと、**他人のリポジトリには直接書き込めない**から。
ISCE3 の CONTRIBUTING.md にもこう書かれている:

> External contributors cannot directly create or modify branches on the isce3 repository.

### origin と upstream

fork して作業するとき、リモートが 2 つになる。

| 名前 | 指す先 | 用途 |
|---|---|---|
| **origin** | 自分の fork | push する先 |
| **upstream** | 本家 | 最新を取り込む元 |

```bash
git remote -v    # 設定を確認
```

名前は単なる慣習で、git が特別扱いしているわけではない。

### 最新を取り込む

本家が進んだら、自分の手元にも反映する。

```bash
git checkout develop
git fetch upstream                    # 本家の最新を取得（まだ反映はしない）
git merge upstream/develop --ff-only  # 反映する
```

`fetch` と `merge` が分かれているのは、
「取得」と「自分の作業への反映」を分けて考えられるようにするため。

### fast-forward (`--ff-only`)

**自分が何も変更していない場合に、履歴を一直線に進める**マージ方法。
余計なマージコミットができないので履歴がきれいになる。

ISCE3 の CONTRIBUTING.md はこれを推奨している。
失敗した場合は自分側にも変更があるということなので、通常の merge に切り替える。


## upstream に追従したら確かめること

取り込んだのがコードだけとは限らない。追従のたびに、次の 3 つが変わっていないかを見る。

| 何が変わるか | 確かめ方 | 見落とすと |
|---|---|---|
| 依存（`environment.yml`） | `git diff <前> <後> -- environment.yml` | `ModuleNotFoundError` でテストが落ちる |
| テストの数 | `ctest -N` | 総数の増加を自分の変更と取り違える |
| 引用していた行番号 | SHA 付きの permalink で引用する | issue の文面が古い行を指す |

## 関連ページ

- [[GitHub の issue|GitHub-Issue]]
- [[git の基礎|Git-Basics]]
- [[プルリクエスト|Pull-Request]]
