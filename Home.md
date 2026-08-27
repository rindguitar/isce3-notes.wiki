# isce3-notes wiki

[isce3-notes](https://github.com/rindguitar/isce3-notes) の付属 wiki。
**用語集と手引きはここに置く。**

## リポジトリ本体との使い分け

| | 置くもの |
|---|---|
| **wiki** | 用語集（そもそもそれは何か）と、外部向けの手引き |
| **リポジトリ本体** | 作業ログ・現況資料・設計判断。セッション中に読み書きするもの |

wiki は本体とは別の git リポジトリなので、
**本体からの相対リンクも `CLAUDE.md` の `@import` も効かない。**
編集するには wiki を clone する必要がある。

```bash
git clone https://github.com/rindguitar/isce3-notes.wiki.git
```

## 中身

| | 内容 |
|---|---|
| [用語集](Glossary) | 8 章。C++ / ビルド / 環境 / git / テスト / SAR / Claude Code / 学問分野 |
| [NISAR Data Access](NISAR-Data-Access) | NISAR の実データを Earthdata Search から取得する手順 |

## 本体側にあるもの

| | 内容 |
|---|---|
| [STATUS.md](https://github.com/rindguitar/isce3-notes/blob/main/STATUS.md) | 現在地・次の一手・未解決事項 |
| [decisions.md](https://github.com/rindguitar/isce3-notes/blob/main/decisions.md) | 設計判断の記録 |
| [logs/](https://github.com/rindguitar/isce3-notes/tree/main/logs) | 日付ごとの作業ログ。追記のみ |
| [reference/](https://github.com/rindguitar/isce3-notes/tree/main/reference) | 現時点の事実。変わったら上書き |
| [mermaid-guide.md](https://github.com/rindguitar/isce3-notes/blob/main/mermaid-guide.md) | 図の作り方と原則 |

## 図について

図は ` ```mermaid ` フェンスで直接埋める（GitHub が描画する）。**PNG はコミットしない。**
