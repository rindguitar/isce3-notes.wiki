# ブランチとプルリクエスト

## ブランチとプルリクエスト

```mermaid
flowchart TD
    UPD["本家の develop<br/>upstream/develop"]
    MYD["手元の develop<br/>直接コミット禁止"]
    BR["作業ブランチ<br/>短命・マージ後に削除"]
    FORK["fork に push<br/>origin"]
    PR["プルリクエスト<br/>本家の develop 宛"]
    REV["レビュー待ち<br/>コアメンバー 2 名の承認<br/>数か月かかる前提"]

    UPD -->|"merge --ff-only"| MYD
    MYD -->|"checkout -b"| BR
    BR -->|"ローカルでテストしてから"| FORK
    FORK --> PR
    PR --> REV
```

### ブランチを切る

```bash
git checkout -b my-branch-name
```

`-b` は「新規作成して移動」。作業ごとに別のブランチを作るのが基本。

### プルリクエスト (PR)

**「この変更を取り込んでください」という提案。** GitHub の機能。

```
自分の fork のブランチ  →  PR  →  本家の develop
```

ISCE3 の場合、マージには**コアメンバー 2 名の承認**が必要。

### ISCE3 のブランチ構成

| ブランチ | 役割 |
|---|---|
| `develop` | 開発の主軸。**PR はここに出す** |
| `main` | 安定版 |

一般的な OSS では `main` に出すことが多いが、ISCE3 は `develop` が主軸。


## レビューと approve（確認済み: 2026-09-20）

**PR は「見てもらって、承認をもらう」ための道具**でもある。

| できること | 必要な権限 |
|---|---|
| PR にコメントする | 誰でも（public なら） |
| レビューを書く | 誰でも |
| **Approve する** | **write 権限**（collaborator） |

### ⚠️ approve と「マージをブロックする」は別の話

**ブランチ保護をしていなくても approve 機能はそのまま使える。**
承認の記録も残る。**保護が足すのは「承認前にマージできなくする」一点だけ。**

| | 保護なし | 保護あり |
|---|---|---|
| Approve する・記録に残す | ✅ できる | ✅ できる |
| **承認前にマージできてしまう** | ⚠️ **できてしまう** | ❌ ブロックされる |

つまり「approve を待つ」のは、保護をかけない限り**運用ルール**にすぎない。

### ⚠️ `gh pr edit` は使えない

Projects classic の廃止に伴う GraphQL エラーで失敗する（`gh issue view` と同根）。
レビュアーの追加は REST API を直接叩く。

```bash
gh api repos/<owner>/<repo>/pulls/<n>/requested_reviewers \
  -X POST -f 'reviewers[]=<ユーザ名>'
```

### 通知が飛ぶ条件

| 操作 | 通知 |
|---|---|
| ブランチへの push | ❌ 飛ばない（git の push は通知を生まない） |
| PR / issue の作成 | watch している人だけ |
| **@メンション / レビュー依頼 / assign** | ✅ **飛ぶ** |

**「見てほしいときだけ声をかける」**なら、メンションかレビュー依頼を使う。

## 関連ページ

- [[fork と upstream|Fork-And-Upstream]]
- [[コード品質のツール|Code-Quality-Tools]]
- [[テストの全体像|Testing-Overview]]
