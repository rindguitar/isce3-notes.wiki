# 環境変数と activate フック

## 環境変数

**プロセスに渡される名前付きの設定値。** 子プロセスに引き継がれる。

```bash
export NAME=value    # 設定して子プロセスに引き継ぐ
echo $NAME           # 参照
```

`export` を付けないと引き継がれない。

**注意: `export` はそのシェルの中だけ。** ターミナルを閉じると消える。
毎回必要な設定は、どこかに書いて自動実行させる必要がある。

### `PATH`

**コマンドを探すディレクトリの一覧。** `:` 区切り。

`python3` と打ったとき、シェルは `PATH` を**先頭から順に**探し、
最初に見つかったものを実行する。

`conda activate` が環境の `bin/` を先頭に追加するので、
conda の Python が優先されるようになる。

### `PYTHONPATH`

**Python がモジュールを探す場所の追加指定。**

`import isce3` したとき、Python は `sys.path` を順に探す。
`PYTHONPATH` の内容は **`site-packages` より先**に入るため、優先される。

今回これを設定するまで `import isce3` が
`ModuleNotFoundError` になっていた。CMake でインストールした先
（`~/isce3-build/install/packages`）を Python が知らなかったため。

なお pip 版と CMake 版が両方あると、この優先順位のせいで
**どちらを使っているか分からなくなる**。だから移行時に `pip uninstall isce3` した。

### `LD_LIBRARY_PATH`

**共有ライブラリ (`.so`) を探す場所の追加指定。** Linux 固有。

Python の拡張モジュール（`isce3.ext.isce3`）は C++ で書かれていて、
実行時に `libisce3.so` を読み込む必要がある。
その場所を教えるのがこれ。

`PYTHONPATH` が「Python のモジュールを探す道」なら、
`LD_LIBRARY_PATH` は「C++ のライブラリを探す道」。**両方要る。**

### `GDAL_MEM_ENABLE_OPEN`

GDAL 固有の設定。今回必要になった。

GDAL は `MEM:::DATAPOINTER=0x...` という
**生のメモリアドレスを指定してデータを開く構文**を持っていたが、
セキュリティ上の理由で既定無効になった。ISCE3 はこれを使っている。

```bash
export GDAL_MEM_ENABLE_OPEN=YES
```

これが無いとテストが 3 件落ちる。


## conda の activate フック

**`conda activate` したときに自動実行されるスクリプト。**

```
~/miniforge3/envs/isce3/etc/conda/
├── activate.d/     activate 時に実行
└── deactivate.d/   deactivate 時に実行
```

`~/.bashrc` に書くのとの違い:

| 置き場所 | 有効範囲 |
|---|---|
| `~/.bashrc` | **全てのシェル**。他のプロジェクトにも漏れる |
| `activate.d/` | **その環境を activate したときだけ** |

ISCE3 用の設定は後者に置いた。`PYTHONPATH` が他の conda 環境に
漏れると事故のもとになるため。

deactivate 側も作るのが作法。元の値を退避しておいて復元する。
これをやらないと `conda deactivate` しても設定が残り続ける。

### `~/.bashrc` と非対話シェル

Ubuntu の `~/.bashrc` は冒頭でこう書かれている:

```bash
case $- in
    *i*) ;;      # 対話シェルなら続行
      *) return;;  # 非対話シェルなら即終了
esac
```

そのため、**スクリプトから実行したシェルでは conda の初期化行に到達しない**。
今回「私の環境では `conda: command not found` になるが、
あなたの環境では動く」という食い違いが起きた原因がこれ。

スクリプトから conda を使うなら、明示的に読み込む:

```bash
source ~/miniforge3/etc/profile.d/conda.sh
```

## 関連ページ

- [[conda|Conda]]
- [[ビルドの全体像|Build-Overview]]
