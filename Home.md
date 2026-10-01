# isce3-notes - Wiki

NASA JPL の InSAR / SAR 処理ライブラリ **ISCE3** を触るための用語集と手引き

各ジャンルをクリックすると開きます。

> 🚪 **はじめての方は [ISCE3 と NISAR の関係](ISCE3-And-NISAR) から。**
> ISCE3 が何をするソフトなのか、NISAR とどう繋がっているかを 1 ページにまとめてある。

> 🗺️ **[ドキュメントマップ](Documentation-Map)** — 全49ページが実際にどう繋がっているかの実測。
> どこから読むか迷ったとき、どのページが孤立しているかを見たいときはこちら。

> 📌 **表記の約束** — ISCE3 の実装や実行で裏を取ったものには **「確認済み」** と書いてある。
> 書いていないものは分野の一般知識に基づく未確認の記述。

---

## 📚 技術ドキュメント

<details>
<summary><b>SAR / InSAR の基礎</b> — 電波で地表を測る仕組み</summary>

- **[SAR（合成開口レーダ）](Synthetic-Aperture-Radar)** - 光学との違い・なぜ「合成開口」なのか・レンジ/アジマスという方向の呼び方
- **[SLC（Single Look Complex）](SLC)** - 1画素が複素数の基本画像・振幅と位相・位相が距離を持つ理由
- **[InSAR（干渉 SAR）](InSAR-Interferometry)** - 2回の観測の位相差から地殻変動を測る・干渉画像とフリンジ・コヒーレンス
- **[位相アンラッピング](Phase-Unwrapping)** - 0〜2πに折り返す位相を連続値に戻す・InSARで最難の工程・SNAPHU
- **[偏波（polarization）](Polarization)** - HH/HV/VH/VVと**円偏波を含む8通り**・地表の性質推定・`polsar`は対称化のみ
- **[大気・電離層・潮汐の補正](Atmospheric-Corrections)** - 「地面が動いた」と「大気でそう見えた」の区別・split-spectrum

</details>

<details>
<summary><b>座標系と観測幾何</b> — レーダ座標と地図座標をどう行き来するか</summary>

- **[座標系（ECEF / LLH / 楕円体 / EPSG）](Coordinate-Systems)** - 地心直交座標と測地座標・**LLHは経度緯度高度の順でラジアン**・WGS84
- **[参照エポックと方位時刻](Reference-Epoch)** - 時刻も座標の一部・**`Orbit`が参照エポックを付け替える**（知らないと地上750kmずれる）
- **[rdr2geo / geo2rdr](Rdr2geo-Geo2rdr)** - SAR処理の心臓部・距離/ドップラ/地形の3拘束を反復で解く・往復精度の実測付き
- **[ドップラー（Doppler）](Doppler)** - 相対運動による周波数のずれ・ゼロドップラ幾何
- **[入射角とルック角](Incidence-Angle)** - 衛星側と地表側で測る角度の違い・1枚の画像の中で一定ではない
- **[レイオーバー / シャドウ](Layover-Shadow)** - 斜めから見ることによる地形の歪み・山頂が麓より手前に写る
- **[軌道暦（FOE / NOE / MOE / POE）](Orbit-Ephemeris)** - 衛星がいつどこにいたかの記録・精度と待ち時間のトレードオフ・**実データは11点10秒間隔**
- **[DEM（数値標高モデル）](DEM)** - 地形の高さがないと座標変換ができない理由
- **[地形補正（RTC）と後方散乱の正規化](Radiometric-Terrain-Correction)** - 斜面による明るさの偏りを消す・beta0/sigma0/**gamma0**・平坦地では効果が見えない
- **[ジオコーディング](Geocoding)** - レーダ座標を地図に貼り直す・**近距離ほど地上分解能が粗い**（実測付き）
- **[参照地形高（referenceTerrainHeight）](Reference-Terrain-Height)** - ジオコーディングが使う基準標高・**レーダ座標の1次元LUTを地図座標の2次元レイヤへ**・将来は2次元格納へ移行予定

</details>

<details>
<summary><b>NISAR</b> — ミッションとプロダクト、実データの取得</summary>

- **[処理レベルの連鎖](Processing-Chain)** - **ISCE3は画像を「作る」側**・生データ→RSLC→GSLC/GCOV/干渉画像・**Rはレーダ座標/Gは地図座標**・答え合わせのやり方
- **[NISAR ミッション](NISAR-Mission)** - NASAとISROの共同SARミッション・ADT/SDS/QAの役割分担
- **[NISAR のプロダクト](NISAR-Products)** - RSLC/GSLC/GCOV/GUNWなど階層ごとの中身と画素間隔
- **[runconfig（ワークフローの設定）](Runconfig)** - 既定値と上書きの二段構え・**プロダクトが自分の作られ方を埋め込んでいる**・出力範囲の絞り方
- **[NISAR データの取得](NISAR-Data-Access)** - Earthdata Searchでの探し方・受け取り方3通り・詰まったときのEarthdata Forum
- **[granule の命名規則](Granule-Naming)** - 長いファイル名の読み方・**帯域モードと偏波の対応**・`_P_`は部分フレームで数分の1・サイズの実測

</details>

<details>
<summary><b>ISCE3 と学問分野</b> — 何でできていて、どの学問に立っているか</summary>

- **[ISCE3 と NISAR の関係](ISCE3-And-NISAR)** - **最初に読むページ**・ISCE3は画像を作って地図に貼るまで・ADT/SDSの役割・`isce3`と`nisar`のパッケージ分け
- **[ISCE3 のサブモジュールとライセンス](ISCE3-Submodules)** - 22モジュールの役割を**実装で確認**・`Topo.h`がrdr2geoの実体・Apache 2.0・輸出管理（EAR99 NLR）
- **[ISCE3 を支える学問分野](Disciplines)** - 測地学/信号処理/軌道力学ほか・工程と分野の対応・どこから勉強するか

</details>

<details>
<summary><b>C++ / Python / CUDA</b> — なぜ2言語で書かれているのか</summary>

- **[C++ の基礎](Cpp-Basics)** - コンパイル型・ヘッダとソース・名前空間・テンプレート・ABI
- **[未定義動作と最適化](Undefined-Behavior)** - UBとは何か・最適化レベルで結果が変わる・FMA・**`GeoToRdr`失敗の背景**
- **[Python バインディング](Python-Bindings)** - pybind11で C++ を Python から呼ぶ仕組み・型変換器・`isce3.ext.isce3`
- **[CUDA](CUDA)** - GPU実行の位置づけ・この環境でビルドできない理由

</details>

<details>
<summary><b>ビルド</b> — ソースから `import isce3` まで</summary>

- **[ビルドの全体像](Build-Overview)** - コンパイルとリンク・差分ビルド・静的/共有/ヘッダオンリー
- **[CMake](CMake)** - 何をするものか・アウトオブソースビルド・`CMakeCache.txt`・`find_package`
- **[Ninja / Make / ccache](Ninja-Make-Ccache)** - ビルドを実行する側・キャッシュで再ビルドを速くする
- **[Python のパッケージング](Python-Packaging)** - pip / wheel / pyproject.toml / scikit-build-core / editable
- **[依存の取得方法](Dependency-Fetching)** - `ISCE3_FETCH_DEPS`の既定がONという罠・`cmake_dependent_option`

</details>

<details>
<summary><b>環境</b> — conda と環境変数</summary>

- **[conda](Conda)** - Miniforge・チャネル・`environment.yml`・**バージョン指定に上限がない問題**
- **[環境変数と activate フック](Environment-Variables)** - `PATH`/`PYTHONPATH`/`LD_LIBRARY_PATH`/`GDAL_MEM_ENABLE_OPEN`

</details>

<details>
<summary><b>テスト</b> — 落ちたときにどう読むか</summary>

- **[テストの全体像](Testing-Overview)** - なぜ要るのか・3層構造・**基準値235/237を把握する意味**
- **[ctest](Ctest)** - 実行の仕方・出力の読み方・一部だけ回す
- **[gtest (GoogleTest)](Gtest)** - C++側のテスト・アサーション・`unknown file: Failure`
- **[pytest](Pytest)** - Python側のテスト・`short test summary info`・パラメータ化テスト
- **[flaky なテストと切り分け](Flaky-Tests)** - 落ちても再実行で判断するもの・大量に落ちたときの手順

</details>

<details>
<summary><b>git と OSS への参加</b> — fork から PR まで</summary>

- **[git の基礎](Git-Basics)** - 作業の流れ・よく使う確認コマンド・コミットメッセージ・`.gitignore`
- **[fork と upstream](Fork-And-Upstream)** - originとupstreamの違い・最新の取り込み方・`--ff-only`
- **[ブランチとプルリクエスト](Pull-Request)** - 作業ブランチの切り方・ISCE3のブランチ構成・**コアメンバー2名の承認**
- **[GitHub の issue](GitHub-Issue)** - 冒頭で伝わる書き方・**改行 1 つが `<br>` になる**・`#番号` の相互参照・自動で閉じる書き方
- **[コード品質のツール](Code-Quality-Tools)** - clang-format / pre-commit / detect-secrets / CI

</details>

<details>
<summary><b>Claude Code</b> — この記録をどう運用するか</summary>

- **[CLAUDE.md の読まれ方](Claude-Code-Setup)** - 起点から親方向へしか探索されない・`@`インポート
- **[作業ディレクトリと /clear](Claude-Code-Workspace)** - マルチルートワークスペース・`/clear`はプロセスを終了しない
- **[Claude Code の運用](Claude-Code-Operations)** - 主なファイルの役割・サブエージェント・用語

</details>

---

## 📖 プロジェクト情報

メインリポジトリの[CLAUDE.md](https://github.com/rindguitar/isce3-notes/blob/main/CLAUDE.md)および[README.md](https://github.com/rindguitar/isce3-notes/blob/main/README.md)を参照してください。

作業ログ・現況資料・設計判断は本体側にあります。

- [STATUS.md](https://github.com/rindguitar/isce3-notes/blob/main/STATUS.md) — 現在地・次の一手・未解決事項
- [decisions.md](https://github.com/rindguitar/isce3-notes/blob/main/decisions.md) — 設計判断の記録
- [logs/](https://github.com/rindguitar/isce3-notes/tree/main/logs) — 日付ごとの作業ログ（追記のみ）
- [reference/](https://github.com/rindguitar/isce3-notes/tree/main/reference) — 現時点の事実（変わったら上書き）
- [mermaid-guide.md](https://github.com/rindguitar/isce3-notes/blob/main/mermaid-guide.md) — 図の作り方と原則

---

## 🔄 更新履歴

<details>
<summary>クリックで開閉</summary>

- 2026-10-01: **新規 [GitHub の issue](GitHub-Issue)**（冒頭で伝わる書き方・改行 1 つが `<br>` になる・SHA 付きの permalink・`#番号` の相互参照・自動で閉じる書き方・REST で立てる）。**既存 8 ページに追記**: [プルリクエスト](Pull-Request)に draft PR・fork からの CI は承認待ち・レビュー後はコメントで伝える／[git の基礎](Git-Basics)に `-w` と `--word-diff`・`worktree`・`--force-with-lease`／[fork と upstream](Fork-And-Upstream)に追従したら確かめること／[conda](Conda)に `--dry-run` の読み方・solver が見つけられないとき・`environment.yml` は増える／[ctest](Ctest)に総数は変わる・`--show-only`／[pytest](Pytest)に `-k` と `-rP`／[テストの全体像](Testing-Overview)に回帰テストの作り方／[Claude Code の運用](Claude-Code-Operations)にサブエージェントの報告を確かめる
- 2026-09-20: **既存 4 ページに追記。**[プルリクエスト](Pull-Request)に**レビューと approve**（保護が無くても approve は使える／ブロックには保護が要る／`gh pr edit` は使えない／通知が飛ぶ条件）。[git の基礎](Git-Basics)に**履歴を掘るコマンド**（`-S` と `-L` は測るものが違う実例つき）と**`.github/` を ignore してはいけない**理由。[ビルドの全体像](Build-Overview)に**ソース／ビルド／インストール先の 3 つの場所**（図つき・版名は configure 時に確定・mtime は当てにならない）。[NISAR のプロダクト](NISAR-Products)に**プロダクトの形は仕様 XML で決まる**
- 2026-09-16: [参照地形高](Reference-Terrain-Height)に**「1 次元の LUT をどうやって地図に貼るのか」**を追加。距離方向へ引き伸ばして面にする理由と、**2 次元に同じことをすると 3 次元に膨らんで落ちる**ことを実測で示した（`(80,240)` → `(240,19200,1)`）
- 2026-09-16: [ISCE3 と NISAR の関係](ISCE3-And-NISAR)の「他衛星」の節を書き直した。**「他の衛星にも対応している」は「全段で各衛星に対応している」ではない。**実際は**入口で NISAR 形式に変換**し、以降は共通の NISAR パイプラインに流す（変換スクリプトの説明文と、ctest 237 件中 stripmap 関連 0 件で確認）
- 2026-09-11: **[ISCE3 と NISAR の関係](ISCE3-And-NISAR)を新設（入口ページ）。** 「ミッション / 運用系 / ソフトウェア」の3層と、`isce3`（汎用）と`nisar`（NISAR固有）のパッケージ分けを軸にした。**ASF のプロダクトは ISCE3 の出力**なので手元で再現できる、という関係もここに集約。よくある勘違いの表つき
- 2026-09-10: **[参照地形高](Reference-Terrain-Height)を新設。** 製品仕様が「レーダ座標の1次元」と「地図座標の2次元」を `shape` で書き分けていることを確認した（`sourceDataDopplerCentroidTimeLength` と `dopplerCentroidShape`）。ISCE3 に2次元で書く経路は存在せず、**現在の実データは 100% 1 次元**。「2次元化」が①地図座標へ貼る話と②格納形式の話の2つを指すため、分けて記述した
- 2026-08-30: **公式 GCOV の再現に成功**（有効画素マスク 100.0000% 一致、値の差は保存精度未満）。[runconfig](Runconfig) と [地形補正](Radiometric-Terrain-Correction) を新設。比較の過程で `referenceTerrainHeight` のジオコーディングが全 NaN になるバグを発見
- 2026-08-30: **NISAR の実プロダクトを初めて取得。** ファイル名の全フィールドを実データの `identification` と照合し、[granule の命名規則](Granule-Naming)を実測ベースに格上げ。**軌道暦の種別だという推定は反証されたので訂正**。[軌道暦](Orbit-Ephemeris)を新設し、[NISAR データの取得](NISAR-Data-Access)に認証と EULA の関門を追記（図も差し替え）
- 2026-08-28: **`~/isce3` のソース読み取りが全面許可されたので、記述の裏取りを実施。**[ISCE3 のサブモジュール](ISCE3-Submodules)の「推測」表を実装ベースに置換（`polsar` は偏波処理一般ではなく対称化のみ、`atmosphere` は主に電離層、と判明）。[granule の命名規則](Granule-Naming)は命名テンプレートがソースにあり、**`PR` を「PROVISIONAL」と誤記していたのを修正**。[偏波](Polarization)に円偏波を追記（ISCE3 は 8 通りを受け付ける）
- 2026-08-28: ドキュメントマップの「ISCE3 の中身」が**全結合になったため図を廃し表に置換**（`mermaid-guide.md` の「ほぼ全結合なら図にしない」に従った）
- 2026-08-28: **[処理レベルの連鎖](Processing-Chain)** と **[granule の命名規則](Granule-Naming)** を追加（「ISCE3が画像解析で何をやるのか」が既存ページに無かったため。図を2枚追加）
- 2026-08-28: [NISAR のプロダクト](NISAR-Products)を正本にし、[NISAR データの取得](NISAR-Data-Access)と二重に持っていたプロダクト表を解消。検索APIでの取得手順を**検証済みとして**追記
- 2026-08-27: ドキュメントマップを追加（全42ページの相互リンクを実測。ジャンルをまたぐ12本を2枚に分け、図から落とした2本を本文で補完）
- 2026-08-27: 用語集を8章立てから**1ページ1概念の42ページ**に再編（章どうしのリンクを実測したところ3本しかなく、章立ての粒度が粗すぎたため）
- 2026-08-27: NISARデータの取得手順を追加（Earthdata Search / Earthdata Forum・**未検証**）
- 2026-08-27: Wiki初期化。リポジトリ本体の `glossary/` 8章を移行

</details>
