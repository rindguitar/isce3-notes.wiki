# pytest

## pytest

Python 用のテストフレームワーク。

### 出力の読み方

```
    def test_slantrange_from_lookvec(self):
        ...
>       sr = geom.slantrange_from_lookvec(self._sc_pos_ecef, pnt_ecef)
E       TypeError: slantrange_from_lookvec(): incompatible function arguments.

/home/.../pntintersect.py:42: TypeError
```

- `>` が付いている行が**失敗した行**
- `E` が付いている行が**エラー内容**
- 最後にファイル名と行番号

pytest は失敗箇所の**前後のソースコードも表示する**ので、
文脈が分かりやすい代わりに出力が長くなる。

### `short test summary info`

末尾のまとめ。どれが FAILED でどれが PASSED か一覧になる。
**まずここを見て、それから詳細に戻る**のが速い。

### パラメータ化テスト

```
FAILED .../stage_dem.py::test_dem_description[1.0]
FAILED .../stage_dem.py::test_dem_description[1.1]
FAILED .../stage_dem.py::test_dem_description[1.2]
```

`[1.0]` `[1.1]` は**同じテストを別の入力で繰り返した**もの。
`@pytest.mark.parametrize` で書かれている。
3 つ並んでいても実質 1 つの問題であることが多い。


### 1 つの関数だけ走らせる: `-k`

```bash
python -m pytest tests/.../gcov.py -k test_run_envisat_1d_reference_terrain_height
```

`-k` は名前の一部でも絞れる。外れたものは `deselected` と数えられる。

### 合格したテストの出力も見る: `-rP`

ISCE3 の ctest は pytest を `-r apP` 付きで呼んでいる。`P` は**合格したテストの出力も最後に表示する**指定で、
合格しているのにエラーを出しているテストを見つけるのに使える。

## 関連ページ

- [[ctest|Ctest]]
- [[テストの全体像|Testing-Overview]]
