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


## 関連ページ

- [[fork と upstream|Fork-And-Upstream]]
- [[コード品質のツール|Code-Quality-Tools]]
- [[テストの全体像|Testing-Overview]]
