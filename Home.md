# isce3-notes wiki

[isce3-notes](https://github.com/rindguitar/isce3-notes) の付属 wiki。

## リポジトリ本体との使い分け

| | 置くもの |
|---|---|
| **リポジトリ** | 作業ログ・設計判断・用語集。**Claude Code がセッション中に読み書きする対象** |
| **wiki** | リポジトリを clone していない人にも見せたい手引き |

wiki は本体とは別の git リポジトリなので、
**本体からの相対リンクも `CLAUDE.md` の `@import` も効かない。**
セッション中に参照・追記するものは本体側に置く。

## ページ

| ページ | 内容 |
|---|---|
| [NISAR Data Access](NISAR-Data-Access) | NISAR の実データを Earthdata Search から取得する手順。詰まったときの Earthdata Forum の使い方 |

## 図について

図は ` ```mermaid ` フェンスで直接埋める（GitHub が描画する）。**PNG はコミットしない。**
作り方と原則は本体の
[mermaid-guide.md](https://github.com/rindguitar/isce3-notes/blob/main/mermaid-guide.md) に従う。
