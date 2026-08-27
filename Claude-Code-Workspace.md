# 作業ディレクトリと /clear

## 作業ディレクトリの決まり方

**ここがターミナル版と VS Code 拡張版で違う。**

| | 作業ディレクトリ | 追加の指定 |
|---|---|---|
| ターミナル | `cd` した場所 | `claude --add-dir <パス>`（起動時フラグ） |
| VS Code 拡張 | **開いているワークスペースフォルダ** | `/add-dir <パス>`（会話内コマンド） |

`--add-dir` は CLI のフラグなので、拡張機能版では使えない。
代わりに**どのフォルダを開くか**で決まる。

### マルチルートワークスペース

VS Code は 1 つのワークスペースに複数フォルダを含められる。
`~/isce3-notes/isce3.code-workspace` がそれ:

```json
{
    "folders": [
        { "name": "isce3-notes", "path": "." },
        { "name": "isce3 (fork)", "path": "../isce3" }
    ]
}
```

**先頭のフォルダが主フォルダ**になるので、`CLAUDE.md` があるほうを先に書く。
パスは相対で書けるので、ユーザ名を含む絶対パスを残さずに済む。

> ⚠️ **未確認**: `/add-dir` で**追加した**ディレクトリの `CLAUDE.md` が
> 自動で読み込まれるかは確かめていない。
> 「`CLAUDE.md` があるフォルダを主フォルダにする」ほうが確実なので、
> 逆向き（`~/isce3` を開いて `/add-dir ~/isce3-notes`）は避けている。

### VS Code フォークでも同じ（Antigravity で確認済み）

**この環境では Antigravity を使っている。** Antigravity は VS Code のフォークなので、
`.code-workspace` はそのまま機能する。2026-08-23 に動作確認済み:

```
File → Open Workspace from File... → ~/isce3-notes/isce3.code-workspace
```

結果: カレントディレクトリ `~/isce3-notes` / `~/isce3` 参照可 /
`CLAUDE.md` と `STATUS.md`（@import 経由）とも読み込み済み。

Cursor や Windsurf など他の VS Code フォークでも同様に動くと思われる（未確認）。

### ⚠️ `CLAUDE.md` は Claude Code 専用

**IDE 内蔵のエージェントは `CLAUDE.md` を読まない。**
各ツールが自分の設定ファイル名を持っているため。

| 使うもの | `CLAUDE.md` のルール |
|---|---|
| Claude Code 拡張 | ✅ 効く |
| Antigravity 内蔵エージェント（Gemini ベース） | ❌ 効かない |

つまり **「`~/isce3` のソースを許可なく読まない」というルールも内蔵エージェントには
適用されない。** 使い分けるなら意識しておく。
Antigravity 側にも同等のルールファイルの仕組みがあるはずだが、名前と書式は未確認。


## `/clear` の挙動

**会話履歴を消すだけ。CLI のプロセスは終了しない。**

| 維持されるもの | 消えるもの |
|---|---|
| 作業ディレクトリ | 会話の内容 |
| `--add-dir` で追加したディレクトリ | それまでの文脈・記憶 |
| 権限モードなどの設定 | |

`CLAUDE.md` は新しい文脈に**再読み込みされる**ので、
`@STATUS.md` のインポートも効く。起動し直す必要はない。

### ただし実質的にはセッションの区切り

**会話の記憶が消えるので、`STATUS.md` に書いていないことは失われる。**

だから `/clear` の前に `STATUS.md` を更新する。
これを守っていれば、`/clear` しても次の文脈が現在地を把握した状態で始まる。

逆に言えば、**`STATUS.md` の品質がそのまま引き継ぎの品質になる。**


## 関連ページ

- [[CLAUDE.md の読まれ方|Claude-Code-Setup]]
- [[運用のしかた|Claude-Code-Operations]]
