# コード品質のツール

## ISCE3 の開発で使うツール

CONTRIBUTING.md で要求されているもの。

### clang-format

**C++ コードの整形ツール。** インデントや改行位置を機械的に揃える。

設定は `.clang-format` に書かれている（LLVM ベース、インデント 4、タブ禁止）。

**注意: pre-commit では自動実行されない。push 前に手動で走らせる必要がある。**

### pre-commit

**コミット前に自動でチェックを走らせる仕組み。**

```bash
pre-commit install    # 有効化。これをやらないと動かない
```

ISCE3 で設定されているフックは **detect-secrets 1 つだけ**。

### detect-secrets

**パスワードや API キーの混入を検出するツール。**
一度公開リポジトリに入れてしまうと履歴から完全に消すのは困難なので、
入口で止める。

### CI (Continuous Integration)

**PR を出すと自動でビルドとテストが走る仕組み。** GitHub Actions で動く。

CI が通らないとマージされない。CONTRIBUTING.md には
「資源の無駄を避けるため、ローカルでテストしてからまとめて push せよ」とある。

**手元で `ctest` を通せる状態にしたのは、このため。**

## 関連ページ

- [[プルリクエスト|Pull-Request]]
- [[git の基礎|Git-Basics]]
