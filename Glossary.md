# 用語集

ISCE3 を触るうえで出てくる技術・用語の解説。初歩から書いてある。

リポジトリ本体の [logs/](https://github.com/rindguitar/isce3-notes/tree/main/logs) や
[reference/](https://github.com/rindguitar/isce3-notes/tree/main/reference) が
「何をやったか / いまどうなっているか」なのに対し、
ここは「**そもそもそれは何か**」を置く場所。
新しい用語・概念に出会ったら該当ページに追記していく。

## 章どうしの関係

```mermaid
flowchart TB
    subgraph DO["手を動かすための章"]
        direction LR
        E["03 環境<br/>conda・パス"]
        B["02 ビルド<br/>CMake・Ninja"]
        T["05 テスト<br/>ctest・pytest"]
        E --> B --> T
    end

    subgraph KNOW["中身を知るための章"]
        direction LR
        S["06 SAR / InSAR<br/>ドメイン用語"]
        D["08 学問分野<br/>何を勉強するか"]
        S <--> D
    end

    C["07 Claude Code<br/>この repo の運用"]
```

**独立した 3 つの塊に分かれている。** どこから入ってもよい。

- 環境を整えてビルドし、テストを回すまでが 1 本の線（03 → 02 → 05）
- SAR の用語と学問分野は互いを参照し合う（06 ↔ 08）
- Claude Code の運用（07）はどこにも繋がらない。ISCE3 の話ではないため

**01（言語）と 04（git）は図から外した。**
どちらも ISCE3 固有ではない一般知識で、全体の土台として効くため。
実際にリンクを数えると**この 2 章は他章から一度も参照されていない**。
名指しされる代わりに、常に前提として背後にある。

> 図に描かなかった実リンクは以下がすべて。02 → 03、06 ↔ 08 の 3 本だけで、
> 章どうしは思ったより繋がっていない。

## 読む順

上から順に読むと積み上がるように並べてある。急ぐなら 03 と 05 だけでも実用になる。

| # | ページ | 内容 |
|---|---|---|
| 01 | [01 言語](01-Languages) | C++ / Python / CUDA。なぜ 2 言語で書かれているのか、バインディングとは何か |
| 02 | [02 ビルド](02-Build) | コンパイル・リンクとは何か。CMake / Ninja / ccache / pip |
| 03 | [03 環境](03-Environment) | conda、環境変数、`PATH` と `PYTHONPATH`、共有ライブラリの探し方 |
| 04 | [04 git](04-Git) | git、fork、`upstream`、PR。OSS への参加手順 |
| 05 | [05 テスト](05-Testing) | ctest / gtest / pytest。テストの読み方 |
| 06 | [06 SAR / InSAR](06-SAR) | SAR / InSAR / NISAR のドメイン用語 |
| 07 | [07 Claude Code](07-Claude-Code) | Claude Code の仕組み。`CLAUDE.md` の探索規則、`/clear`、ワークスペース |
| 08 | [08 学問分野](08-Disciplines) | 06 の背景。ISCE3 を支える学問分野と、どこから勉強するか |

## 書き方の方針

- **実際に出てきたコマンドや現象と結びつける。**
  抽象的な定義だけでは後で読み返しても使えないため
- 分からないまま流したものも「分かっていない」と書いて残す
- 実装で裏を取ったものには「**確認済み**」と書く。推測と区別する
- 図は ` ```mermaid ` フェンスで埋める。作り方は
  [mermaid-guide.md](https://github.com/rindguitar/isce3-notes/blob/main/mermaid-guide.md)
