# 作業ログ（Rmd → Quarto (qmd) 移行）

このファイルには、講義資料（econome_ml_with_R）をR Markdown（.Rmd）からQuarto（.qmd）へ移行していく作業の記録を残す。今後も1ファイルずつ移行していく予定なので、セッションごとに追記していく。

## 2026-09-23: 01_elements.Rmd → 01_elements.qmd

### やったこと

1. **[01_elements.Rmd](01_elements.Rmd) を [01_elements.qmd](01_elements.qmd) に変換**
   - 本文・コードチャンク・画像パスはそのまま維持。
   - YAMLヘッダーをQuarto形式に書き換え（`output: html_document:` → `format: html:`、`self_contained` → `embed-resources`、`toc_depth` → `toc-depth` など）。
   - `date: "This version: \`r Sys.Date()\`"` はQuartoだと実際の日付として解釈され独自書式（例: "September 23, 2026"）で上書きされ、「This version: 」の接頭辞が消えてしまう問題があったため、`subtitle:` フィールドに変更して対処。

2. **[R_style.css](R_style.css) を更新**
   - Quartoが生成するHTML構造（`<section class="level1">` など）は、旧来のRmarkdown（`<div class="section level1">`）と異なるため、見出しの装飾（h1の縞模様の背景、h2の下線）が効かなくなっていた。
   - `div.section.levelN` セレクタに加えて `section.levelN > hN` セレクタを追加し、両方の出力形式に対応させた（既存のRmd由来の出力には影響しない、後方互換な変更）。

3. **URL・リンクまわりの修正**
   - 参考サイト一覧やPosit Cloudの案内にあった裸のURL（クリックできないプレーンテキスト）をMarkdownリンク `[URL](URL)` 形式に変更。
   - 死んでいる/古い参考リンク「統計解析フリーソフト R の備忘録頁」を削除。
   - 「Rではじめるデータサイエンス」のAmazonリンクを短縮版URL（`https://www.amazon.co.jp/R.../dp/487311814X/`）に更新。
   - `format: html:` に `link-external-newwindow: true` を追加し、外部リンクは新しいタブで開く設定に（`target="_blank" rel="noopener"` が自動付与される）。

4. **その他のクリーンアップ（提案し、承認を得た上で実施）**
   - `write.csv()` チャンクが `eval=FALSE` だったため、ゼロから render すると直後の `read.csv("df1.csv")` が失敗する問題があった。`eval=TRUE` に変更し、実際にファイルを書き出すようにした。
   - コメントアウトされたまま残っていた古い節（列の取り出し方の説明ブロック、JIN'S PAGEへのリンク）を削除。
   - Posit Cloudの無料枠に関する記述（「1ヶ月につき25時間」）は情報が古くなりがちなため削除。大学PC/自PCへのインストールを勧める本題の文は維持。
   - ワーキングディレクトリの節（`getwd()`/`setwd(".")`）は現状維持でよいとのことで変更なし。

5. 各変更後、Quarto CLIで実際にレンダリングし、ブラウザでリンクの動作・見た目（見出し装飾、TOC、コードハイライトなど）を確認した上で [01_elements.html](01_elements.html) を上書き。html上書き前にユーザー側でバックアップ済みであることを都度確認。

### 技術メモ（今後の移行作業のために）

- このマシンにQuartoはPATHに入っていないが、RStudio.appに同梱されている：
  `/Applications/RStudio.app/Contents/Resources/app/quarto/bin/quarto`（確認時点でv1.8.25）
- `date:` フィールドはQuartoのtitle-blockが日付としてパースして独自フォーマットで表示するため、「This version: 」のような接頭辞をつけたい場合は `subtitle:` を使うと回避できる。
- Quartoの標準HTML出力は見出しを `<section class="levelN">` で囲む（Rmarkdownの `<div class="section levelN">` とは異なる）。共通の `R_style.css` を使う場合はセレクタを両対応させる必要がある。
- `link-external-newwindow: true` は静的HTMLの属性としてではなく、ページ読み込み時に実行されるJS（quarto.jsから注入されるインラインスクリプト）によって `target="_blank"` が付与される。そのためHTMLソースをgrepしても属性は見つからない（ブラウザのDOMで確認する必要がある）。
- `write.csv(..., eval=FALSE)` のようなチャンクの後に同じファイルを `read.csv()` するチャンクがある場合、ゼロからrenderすると失敗する（過去に手元にファイルが残っていた状態でしかknitが通らない構成になっていた）。他のRmd/qmdファイルにも同様のパターンがないか、移行時に確認するとよい。

### 次にやること

- 残りの `.Rmd` ファイル（02_data_wrangling以降）を同様の方針で `.qmd` へ移行。

## 2026-09-23: 「11 （おまけ）Pythonで同様の作業を行う場合」を追加

演習はRで行うが、参考としてPythonでの対応コードを簡単に紹介するセクションを最後に追加してほしいとの依頼。

- `01_elements.qmd` の末尾に新しい level1 見出し「（おまけ）Pythonで同様の作業を行う場合」を追加（自動採番で「11」になる）。
- 本文の各節（計算と代入／ベクトル／関数／データフレーム／csv読み書き／因子(factor)型／辞書・行列）に対応するPythonコード（NumPy・pandas使用）を簡潔に掲載。
- **これらのPythonコードチャンクは実行されない**（&#96;```python&#96; の素のフェンスドコードブロックで、Rチャンクのような &#96;```{r}&#96; 形式にはしていない）。理由: このqmdのエンジンはknitrであり、Pythonを実際に実行するにはJupyterカーネルなど追加のセットアップが必要になるため、まずは「おまけ」の説明用コードとして静的に掲載する方針にした。
- 掲載前に、ローカルに一時的なvenvを作ってNumPy/pandasをインストールし、掲載したコードが実際に動作し、Rの出力（平均値 86.33/82.67、行列積の結果など）と一致することを確認済み（venv自体は作業後に削除済み）。
- 今後、実際にPythonコードをqmd内で実行・出力表示させたい場合は、Quartoの `jupyter` エンジンの導入（Python環境のセットアップ、`format`/`engine`設定の変更など）が別途必要になる。

## 2026-09-23: `docs/01_elements.html` の更新とGitHubへのpush

ウェブサイト（GitHub Pages、`docs/`配下）に反映するため、最新の `01_elements.html` を `docs/01_elements.html` にコピーし、commit・pushを実施。

### やったこと

1. `01_elements.html` を `docs/01_elements.html` に上書きコピー。`docs/index.html` は `01_elements.html` というファイル名で参照しているだけなので変更不要だった。
2. 今回のセッションで触った範囲（`01_elements.qmd`、`01_elements.html`、`docs/01_elements.html`、`R_style.css`、`WORKLOG.md`）のみをステージしてcommit。無関係な未コミット変更（`backup_2023ver/`配下、`desktop.ini`の削除、`.DS_Store`、`backup_2026spring_ver/`、`xyz_data_for_RMarkdown.xlsx`）はセッション開始前から存在していたものなので、そのまま触らずに残した。
3. `git push origin master` が **403エラー**で失敗。
   ```
   remote: Permission to michihito-ando/econome_ml_with_R.git denied to michihito-ando-private.
   ```
   原因は、このMacの`gh` CLI（`/Users/Michi/bin/gh`、PATHには入っていない）が `michihito-ando-private` アカウントでログインしており、そのアカウントには `michihito-ando/econome_ml_with_R`（`michihito-ando`名義のリポジトリ）への書き込み権限がなかったため。
4. ユーザーに、正しいアカウント（`michihito-ando`）での再ログインを依頼。
   - `gh auth login` のブラウザ認証フローは、**ブラウザの現在のログインセッションのアカウントでそのまま認証してしまう**ため、`michihito-ando-private`でログイン中のブラウザで試すと何度やっても`michihito-ando-private`のままになる、という問題が発生。
   - 最終的に、`michihito-ando`でログインしたブラウザからPersonal Access Token（classic、`repo`スコープ）を発行し、`gh auth login` → `Paste an authentication token` で認証することで解決。
5. `gh auth status` で `michihito-ando` が `Active account: true` になったことを確認し、`git push origin master` を再実行 → 成功（`6cbb6bb..5138046 master -> master`）。

### わかったこと（GitHubの複数アカウント運用について）

- `gh auth switch --user <name>` は **`gh`自身のアクティブアカウントを切り替えるだけ**で、`git push`/`git pull`が実際に使う認証情報（このMacでは`osxkeychain`が管理）は自動では切り替わらないことを実験で確認した（`gh auth switch`前後で `printf "protocol=https\nhost=github.com\n\n" | git credential fill` の結果が変わらなかった）。
- このMac上のリポジトリは `michihito-ando` 名義のもの（`econome_ml_with_R`、`github_website`、`covid19-japan-policies` など）と `michihito-ando-private` 名義のもの（`fiscal_portal`＝財政関連ニュースサイト、`shonan-compass` など）が混在している。github.com向けのHTTPS認証情報はMac全体で1枠しかないため、「どちらのアカウントの資格情報が今キャッシュされているか」と「pushしようとしているリポジトリがどちらの持ち物か」が一致していないと403になる。プロジェクトごとに自動で正しいアカウントが選ばれるわけではない。
- 実際に今回の対応後、`michihito-ando-private`名義の財政関連ニュースサイト側でGitHubにアクセスできなくなる、という逆の問題が発生することが確認された（想定通り）。
- 恒久対策として `gh auth setup-git` を一度実行することで、gitがgithub.comへの認証を `gh` に委譲するようになり、以後は `gh auth switch --hostname github.com --user <name>` だけで `gh` コマンドとgit push/pull の両方が連動して切り替わるようになる（ユーザー側で実行予定。gitのconfigを変更するコマンドのため、Claudeからは実行せずユーザーに依頼した）。

### 次にやること

- ユーザーが `gh auth setup-git` を実行後、`gh auth status` と `git credential fill` で正しく連動しているか確認する。
- 残りの `.Rmd` ファイルを同様の方針で `.qmd` へ移行。

## 2026-09-30: 02_data_wrangling.Rmd → 02_data_wrangling.qmd

第2回「データ整理」を、第1回と同じ方針でqmd化。

### やったこと

1. **[02_data_wrangling.qmd](02_data_wrangling.qmd) を新規作成**。YAMLヘッダー、`R_style.css`との連携、`link-external-newwindow`などは第1回と同じ方針。全85+チャンクがゼロからのrenderでエラーなく通ることを確認（`test_scores.xlsx`は元々リポジトリに存在していたので依存関係の問題なし）。
2. **リンク修正**: `test_scores.xlsx`へのGoogleリダイレクト経由リンクを直接URLに変更。「R Studio Cloud」の表記を第1回に合わせて「Posit Cloud」に統一。
3. **パイプ演算子を`%>%`（{magrittr}）から`|>`（base Rのネイティブパイプ、R 4.1+）に変更**。本文中の実例はすべて`|>`に統一し、「パイプ演算子には`{dplyr}`が必要」という記述を「`|>`はbase Rの機能、`{dplyr}`はこの後使うfilter/select等のために読み込む」に修正。`%>%`についても、他の資料で今も広く使われているとの理由で参考節を1つ残した。
4. **「（参考）Rのチートシート」の画像を削除**（`1549118953251.png`、Help→Cheatsheetsメニューの古いスクリーンショット）。前後の文章は画像なしでも自然に読めることを確認。
5. **`test_scores.xlsx`の列名を日本語から英語に変更**（`クラス/名前/数学/英語/国語` → `class/name/math/english/japanese`）。ユーザーからの「変数名に日本語を使うのは避けたい」という方針に基づく。
   - xlsx本体（リポジトリ直下および`docs/`の両方）をopenpyxlで書き換え。フォント・書式は変更していない。
   - `02_data_wrangling.qmd`内の`df`に対するJapaneseな列名参照（`クラス`, `名前`, `数学`, `英語`, `国語`）をすべて英語名に置き換え。新規追加列（合計点→`total_score`、数国計→`math_japanese`、数英計→`math_english`）も英語名に統一。
   - `ends_with("語")`（英語・国語の両方が「語」で終わることを利用した列選択デモ）は英語名では成立しなくなるため、`all_of(c("english","japanese"))`に変更。同様に`contains("国")`は`contains("an")`（`japanese`のみが"an"を含む）に変更し、元のデモ（1列だけがマッチする）の趣旨を維持。
   - **「列名の変更」節を拡張**: 実務では読み込んだデータの列名が日本語のままのことがよくある、という説明を追加した上で、`colnames()`のデモを実データ(`df`)ではなく、説明用に作成した日本語列名のデータフレーム(`df_ja`)を使って「日本語→英語への変換」を実演する形に変更。`rename()`のデモは引き続き実データ(`df2`)を使い、`name`→`NAME`という「翻訳ではない一般的なリネーム」の例として維持。
6. **[03_EDA.Rmd](03_EDA.Rmd)への波及対応**: このファイルは`test_scores.xlsx`読み込み直後に`dplyr::rename(class = クラス, ...)`としており、xlsx側の列名が変わったことでこのままではエラーになることが判明。まだqmd化していない章だが、放置すると壊れたソースになってしまうため、不要になった`rename()`チャンクとその説明文を削除する最小限の互換性修正のみ実施（第3章の内容自体は変更していない。本格的なqmd移行は別途行う）。
7. 各変更後、Quarto CLIでレンダリングし、ブラウザで実際の出力（`contains("an")`が`japanese`列のみにマッチすること、`all_of()`のフィルタ結果、列名変更のデモ結果など）を確認済み。

## 2026-09-30: 02_data_wrangling.qmdの仕上げ（画像削除・軽微な修正）

1. 「列名の変更」節にあった、`test_scores.xlsx`がもともと日本語列名だったという裏話の一文を削除（ユーザー指示）。
2. [02_data_wrangling.assets/view_table.PNG](02_data_wrangling.assets/view_table.PNG)（`View()`のスクリーンショット、変更前の日本語列名が写り込んだままだった）を削除。前後の文章はチートシート画像を削除したときと同様、画像なしでも自然に読めることを確認。
3. **見つけて修正した既存のバグ**: 「データフレームオブジェクトの確認」「View()」の節の本文が、実際には存在しない`dat`という変数名を参照していた（実際のコードは一貫して`df`を使用）。`dat`→`df`に修正。該当スクリーンショット（[1549111107106.png](02_data_wrangling.assets/1549111107106.png)）は2019年当時の`dat`という表示のまま残っているが、実害は小さいためそのままにしている。
4. **代入演算子を`<-`に統一**: 「新たな列を追加する」節（`df["total_score"] = ...`）と「データフレームの展開」節（`sales_wide = ...`）で使われていた`=`による代入を`<-`に変更。第1回で「`<-`が正統な記法」と説明していることとの一貫性のため。
5. 「（参考）Rのチートシート」節にあった、日本語版チートシートへの言及（更新が古い可能性があると自身でも注記されていた一文）を削除。
6. 各変更後、Quarto CLIでレンダリングしエラーがないことを確認済み。

## 2026-09-30: 「9 （おまけ）Pythonで同様の作業を行う場合」を追加

第1回と同じ方針で、末尾にPython（pandas）版の対応コードを追加。

- 本文の各節（パッケージ／エクセル読み込み／データフレームの概観／パイプ演算子／条件指定・列の取り出し／列名の変更／並べ替え／新規列追加／連結／結合／展開／文字列操作）に対応するpandasコードを掲載。
- 掲載前に、実際に`test_scores.xlsx`を読み込んですべてのコードを実行し、結果がR側の出力と整合すること（`filter(like="an")`が`japanese`列のみにマッチする、`merge(..., how="outer")`が`full_join()`と同じ欠損行を持つ、`pivot`/`melt`の往復が一致する等）を確認済み（venvは作業後に削除）。
- 第1回同様、コードは実行はせず静的な```python```フェンスドコードブロックとして掲載（qmdのエンジンがknitrのため）。
- Rの`|>`に直接対応する演算子はpandasに無いため、メソッドチェーン（`.method1().method2()`）が同様の役割を果たす旨を説明した。

## 2026-09-30: 「参考文献」を刷新

旧い参考文献（石田基広『Rによるテキストマイニング入門』、データ整理とは間接的にしか関連しない）を削除し、ウェブで調査した現行の資料に置き換えた。置き換え前にすべてのリンクが実際に生きていること、内容が本講義の範囲（select/filter/rename/arrange、パイプ、pivot、結合、文字列処理）と一致することを確認済み。

- [R for Data Science (2nd edition)](https://r4ds.hadley.nz/) の[Data transformation](https://r4ds.hadley.nz/data-transform)・[Joins](https://r4ds.hadley.nz/joins)章（旧版と異なり`|>`ベースに更新されている）
- [私たちのR](http://www.jaysong.net/RBook/)（第1回でも引用済みのサイト）の[第13章 データハンドリング[抽出]](http://www.jaysong.net/RBook/datahandling1.html)・[第17章 整然データ構造](http://www.jaysong.net/RBook/tidydata.html)・[第18章 文字列の処理](http://www.jaysong.net/RBook/string.html)
- [tidyr公式: Pivoting](https://tidyr.tidyverse.org/articles/pivot.html)（パッケージ開発元による公式解説）

## 2026-09-30: `link-external-newwindow`がfile://で無効化されるバグを修正（01・02共通）

ユーザーから「外部リンクをクリックしても同じタブで開いてしまう」との報告。原因を調査したところ、Quartoの`link-external-newwindow`機能は内部で

```js
var filterRegex = new RegExp('/' + window.location.host + '/');
```

という正規表現で「サイト内リンクかどうか」を判定しており、`file://`で直接ローカルファイルを開いた場合は`window.location.host`が空文字列になるため、この正規表現が`//`という「ほぼ全てのhttp(s)リンクにマッチしてしまう」パターンになってしまうことが判明（Pythonで`re`を使って`//`が`https://r4ds.hadley.nz/`等に必ずマッチすることを確認）。結果として、ローカルでfile://として開いたときだけ全リンクが「サイト内リンク」と誤判定され、新しいタブで開かなくなっていた（GitHub Pagesで公開後は`window.location.host`が`michihito-ando.github.io`になるため、この問題自体は起きない想定だが、ローカルでの動作確認に支障が出る）。

**対応**: `format: html:`に`link-external-filter: '^(?:http:|https:)\/\/michihito-ando\.github\.io'`を明示的に追加し、`window.location.host`に依存しない判定に変更。これにより`file://`で直接開いた場合でも、本サイト（michihito-ando.github.io）以外へのリンクは正しく新しいタブで開くようになる。01_elements.qmd・02_data_wrangling.qmdの両方に適用し、再レンダリング後、埋め込まれたスクリプトの正規表現が意図通りになっていることを確認。`docs/`配下の該当htmlにも反映済み。

## 2026-10-07: 03_EDA.Rmd → 03_EDA.qmd

第3回「データの可視化」を、第1回・第2回と同じ方針でqmd化。

### やったこと

1. **[03_EDA.qmd](03_EDA.qmd) を新規作成**。YAMLは第1・2回と同じ形（`subtitle`での日付表示、`link-external-newwindow` + `link-external-filter`など）。元のRmdの図のサイズ設定（`fig_height: 4`, `fig_width: 6`）は維持。画像ファイルの参照はなし。
2. **第2回で決めた講義全体の方針に合わせた修正**: `%>%`→`|>`（第2回で「本講義では以降`|>`に統一」と明記したため、7箇所）、「RStudio Cloud」→「Posit Cloud」。
3. **明らかな誤りの修正**: 「`packman`をインストール」→`pacman`、コメントの「plolyで表示」→「plotlyで表示」、リンク切れだった`skimr`の解説（CRANのvignette URLが404）を[rOpenSciの現行ページ](https://docs.ropensci.org/skimr/articles/using_skimr.html)に差し替え。
4. **見出しの`{-}`（番号なし見出し）**: 元のRmdでは`見出し{-}`とスペースなしで書かれていたが、確実に効くよう`見出し {.unnumbered}`に変更。
5. **日本語のグラフタイトルの文字化けを修正**: この環境（macOS）で通常の`png`デバイスで描くと、`labs(title = "クラスごとの国語の点数の分布")`などの日本語が□□□になっていた。非表示のセットアップチャンクで`knitr::opts_chunk$set(dev = "ragg_png")`を指定し、フォントの代替表示に対応した`{ragg}`で描画するようにした（学生向けに見えるコードには影響しない）。plotlyのインタラクティブなグラフは元々問題なし。
6. `pacman`パッケージがこのマシンに未インストールだったため、レンダリングのためCRANからインストールした。
7. レンダリングし、ブラウザで静的なggplot（日本語タイトル含む）、plotlyのインタラクティブグラフ、番号なし見出し、外部リンクの新規タブ化を確認済み。

## 2026-10-08: 03_EDA.qmdへの提案事項の反映

ユーザーの承認を受けて、変換時に提案した6項目をすべて反映。

1. **「（おまけ）Pythonで同様の作業を行う場合」を追加**（第14節）。pandas＋seaborn/matplotlib＋plotly.expressで、要約統計量・相関・各種グラフ（棒グラフ・ヒストグラム・散布図・回帰直線・折れ線・箱ひげ図・バイオリンプロット・層別化・バブルチャート）・グラフの保存・集計してからの描画に対応するコードを掲載。掲載前に一時的なvenvで全コードを実行し、出力（グラフ画像含む）を確認済み（venvは作業後に削除）。
   - matplotlibもRと同様、日本語フォントを指定しないと□□□になるため、`plt.rcParams["font.family"]`の設定をコードに含めた。
   - seabornのバイオリンプロットはデフォルトで最小値・最大値の外側まで曲線が伸びる（Rの`geom_violin()`は切る）ため`cut=0`を指定。クラスの並び順もRと同じA・B・Cになるよう`order`を指定。
   - Rの`longley`データはPythonでは`statsmodels`に収録されているので、それを使った。
2. `summary()`の説明で「`english`、`japanese`、`math`は整数（integer）型」となっていたのを「数値（numeric）型」に修正（`read_excel()`は`dbl`として読み込むため）。
3. ggplot2チートシートの「日本語翻訳」への参考リンクを削除（第2回で日本語チートシート情報を削除したのに合わせた）。
4. 見出し「例示用データの用意と前処理」→「例示用データの読み込み」（列名変換をなくしたため前処理をしていない）。
5. 表示されない（`eval=F, include=F`）分散の計算コードを削除。
6. **参考文献を刷新**: 2021年のブログ記事を削除し、R for Data Science 2nd edition（Data visualization / Layers / Exploratory data analysis）、私たちのR（第19〜21章 可視化）、ggplot2公式本（3rd edition）、Healy『Data Visualization』のウェブ版（日本語訳の書籍も併記）、Kabacoff『Data Visualization with R』、Plotly公式のggplot2解説、skimr公式解説に整理。全リンクの生存を確認済み。

## 2026-10-08: test_scores.xlsxの得点データを作り直し

旧データは3教科の得点間の相関がほぼゼロ（math–english 0.16、math–japanese 0.23、english–japanese 0.04）で、散布図や相関行列の例として面白みに欠けるとの指摘を受け、得点（math, english, japanese列）だけを作り直した。

- **残したもの**: 40行×5列の構成、`class`・`name`列の値と並び順、シート名（`classes`）、フォント等の書式。第2回の`str_subset("安")`・`str_which("川")`のデモが名前に依存しているため。
- **生成方法**: 「一般的な学力」の因子を3教科共通に、「語学系」の因子をenglishとjapaneseにだけ持たせ、科目固有の成分を足して得点を作った（標準偏差16前後、平均65前後）。クラスごとに小さな得意傾向（A：数学がやや高い、B：国語がやや高い、C：英語がやや高い）もつけた。四捨五入して25〜100点に収めた。
- **乱数のseedの選び方**: 第2回のデモが意味のある結果を返す条件を満たす最初のseedを使った（seed=39）。条件は、①100点がある（`if_any(... == 100)`のデモ用）、②englishとjapaneseがともに90超の生徒がいる（`if_all(...)`のデモ用）、③50<english<60の生徒が4人以上いる、④相関が狙った範囲に入る、の4つ。
- **結果**: 相関はmath–english 0.51、math–japanese 0.36、english–japanese 0.62（語学系どうしの相関が最も高い、それっぽい構造）。平均は67.8/66.0/66.1、標準偏差は13.8/17.1/14.4。100点とenglish・japaneseがともに90超の両方に該当するのは「橋本」。50<english<60は7人。english=25の生徒（鈴井）が1人いる（下限で切った値。外れ値の例にもなる）。
- リポジトリ直下と`docs/`の両方の`test_scores.xlsx`を更新し、第2回・第3回を再レンダリングしてエラーがないことを確認。第3回の散布図・回帰直線ではっきりした右上がりの関係が見えるようになった。

## 2026-10-14: 04_OLS.Rmd → 04_OLS.qmd

第4回「回帰分析」を、第1〜3回と同じ方針でqmd化。

### やったこと

1. **[04_OLS.qmd](04_OLS.qmd) を新規作成**。YAMLは第1〜3回と同じ形（`subtitle`での日付表示、`link-external-newwindow` + `link-external-filter`、非表示のセットアップチャンクで`dev = "ragg_png"`）。図のサイズは元と同じ高さ3・幅4。
2. **講義全体の方針に合わせた修正**: `%>%`→`|>`（1箇所）、`df = CPS1985 ...`→`df <- CPS1985 ...`。
3. **記法の不具合の修正**:
   - `summary(reg_logwage_r)`のチャンクが、開始は4つのバッククォート（` ```` `）で終了は3つという不一致になっていた。Quartoでは閉じられないチャンクになってしまうため、3つに揃えた。
   - チャンクのエンジン指定が大文字の`{R}`になっていた4箇所を、他と同じ`{r}`に統一。
   - 番号なし見出し`{-}`（2箇所）を`{.unnumbered}`に変更（第3回と同様）。
   - 参考文献の本文中の誤字「`lm_robst`」→「`lm_robust`」。
4. `{AER}`パッケージ（CPS1985データを収録）がこのマシンに未インストールだったため、レンダリングのためにCRANからインストールした。
5. レンダリングし、stargazer/texregの表、ヒストグラム、F検定の出力などを確認済み。stargazerにtibbleを渡すと表が空になるバグ（本文で注意書きしている例）は、現行のstargazer 5.2.3でもそのまま再現することを確認したので、注意書きは現在も正しい。

## 2026-10-14: 04_OLS.qmdへの提案事項の反映（modelsummaryへの移行など）

ユーザーの承認を受けて、変換時に提案した8項目をすべて反映。表作成は`{modelsummary}`をメインにするよう指示があった。

1. **表作成を`{stargazer}`/`{texreg}`から`{modelsummary}`に移行**:
   - 要約統計量の表は`datasummary_skim(CPS1985, type = "numeric")`（小さなヒストグラムつき）。回帰分析の表はすべて`modelsummary(list(...), stars = TRUE, gof_omit = "AIC|BIC|Log.Lik|RMSE")`。ファイル保存は`output = "xxx.docx"`（Word）/`.html`。
   - `gof_omit`でAIC・BIC・対数尤度・RMSEを省略している理由: `lm_robust()`の結果を`modelsummary()`に入れると、AIC/BIC/RMSEがおかしな値（RMSEが`lm()`の0.46に対して8.59など）で表示されるため。
   - `lm_robust()`の結果も`modelsummary()`にそのまま入るので、以前の「stargazerと相性が悪いのでtexregを使う」という説明は不要になり、`{texreg}`は使わなくなった。
   - 新しい節「modelsummaryでロバスト標準誤差を指定する」を追加。`lm()`の結果に`vcov = "HC1"`と指定するだけでロバスト標準誤差の表が作れる。**このとき表のF統計量も頑健なものに置き換わる**（90.416/77.265/53.462で、`waldtest(..., vcov = vcovHC(..., type = "HC1"))`と一致）ことを確認し、本文の説明に反映した。分散共分散行列を自分で計算して`vcov = list(...)`で渡した場合はF統計量が表示されないことも確認し、本文に明記した。
   - stargazerは「（参考）stargazerを使う場合」という節に移した（更新停止中であること、`se`引数でロバスト標準誤差に置き換える方法、tibbleを入れると表示されないバグ）。
2. 「制約なし」→「制約あり」（定数項のみに回帰するモデルは制約ありのモデル）。直前に「まず」がないのに「次に」で始まっていた文も修正。
3. 変数名・コメントの綴り`reg_lowage`/`vcov_reg_lowage`→`reg_logwage`/`vcov_reg_logwage`。
4. 使われていないコード（コメントアウトされた「ディレクトリの設定」、中身がコメントだけの非表示チャンク2つ）を削除。
5. Rコード中の全角スペース（`　#`）3箇所を半角に。
6. 「RMarkdown（このウェブ資料）ではNote以下の部分が正しく表示されていない」という古い一文を削除。
7. 節「（参考）不均一分散への対応 (lm_robustを使わない方法)」を「（参考）ロバスト標準誤差を自分で計算する方法」に改題し、表は`modelsummary(..., vcov = list(自分で計算した分散共分散行列))`に変更。
8. **参考文献を刷新**: 安藤の「計量経済学１」講義資料は残し、Hanckらの[Introduction to Econometrics with R](https://www.econometrics-with-r.org/)（Stock & Watsonの教科書のRでの実践版で、本講義と同じ`{AER}`を使う）、矢内勇生氏の[KUT 計量経済学応用](https://yukiyanai.github.io/econometrics2/)、[modelsummary公式](https://modelsummary.com/)、[estimatr公式](https://declaredesign.org/r/estimatr/articles/getting-started.html)に整理。本文中のManchester大学ECLRへの参照（httpsの証明書切れ）も、Introduction to Econometrics with Rの5.4節に差し替え。
9. **「（おまけ）Pythonで同様の作業を行う場合」を追加**（statsmodels）。データは`sm.datasets.get_rdataset("CPS1985", "AER")`で読み込む。一時的なvenvで実行し、係数・ロバスト標準誤差・均一分散のF統計量（90.006/71.214/55.229）・頑健なF統計量（90.416/77.265/53.462）がRと完全に一致することを確認した。`summary_col()`の`*`の基準が`modelsummary()`と異なることも注記した。
   - このマシンのPython（公式サイト版）では`get_rdataset()`がSSL証明書のエラーになった（公式サイト版のPythonは`Install Certificates.command`を実行するまで証明書が入っていないため）。テストは`certifi`の証明書を指定して実行し、学生も同じエラーに遭遇しうるので本文に対処法を一文入れた。
- （追記）ユーザーの指示で、`lm_robust()`の結果を入れるオブジェクト名を`reg_logwage_r`/`reg_multiple_r`/`reg_mincer_r`から`reg_logwage_robust`/`reg_multiple_robust`/`reg_mincer_robust`に変更（R本文とPython付録の両方、計12箇所）。

## 2026-10-21: 05_OLS_Matching.Rmd → 05_OLS_Matching.qmd

第5回「計量経済学１：差の検定/回帰分析/マッチング」を、第1〜4回と同じ方針でqmd化。

### やったこと

1. **[05_OLS_Matching.qmd](05_OLS_Matching.qmd) を新規作成**。YAMLは第1〜4回と同じ形（`subtitle`、`link-external-newwindow` + `link-external-filter`、非表示のセットアップチャンクで`dev = "ragg_png"`）。図のサイズは元と同じ高さ3.5・幅5。画像（`05_Test_OLS_Matching.assets/`の2枚）の参照はそのまま。
2. `%>%`→`|>`（11箇所）。
3. 明らかな誤字の修正: コメントの「`sample_fram()`」→`sample_frac()`、参考文献の「Introuction」→「Introduction」（2箇所）。
4. `{DiagrammeR}`・`{Matching}`がこのマシンに未インストールだったため、レンダリングのためにCRANからインストールした。
5. レンダリングし、DiagrammeRの因果ダイアグラム（日本語ラベル。`fontname = 'Yu Gothic'`というWindows用フォントの指定だが、Macのブラウザでも代替フォントで正しく表示される）、本文中にインラインRで埋め込まれた数値、マッチングの推定結果（502.52）などを確認済み。

## 2026-10-21: 05_OLS_Matching.qmdへの提案事項の反映

ユーザーの承認を受けて、変換時に提案した8項目をすべて反映。

1. **回帰分析の表を`{stargazer}`から`{modelsummary}`に変更**（第4回の方針に合わせた）。`modelsummary(..., stars = TRUE, gof_omit = "AIC|BIC|Log.Lik|RMSE")`。本文の「ｙ切片（`constant`)」も、modelsummaryの表記に合わせて「切片（`(Intercept)`）」に。
2. **数値の食い違いを修正**: 「1600 - 655 = 945万円」（平均値を先に丸めてから引き算）と、回帰係数の「約946万円」が、本文で「等しい」とされながら1ずれていた。丸める前の平均の差を使う形（「両者の平均の差である約946万円」）に直し、3箇所とも946で一致するようにした。
3. 本文中の数値のためだけに`OLS_missing_A`と同じ回帰をもう一度行っていた非表示チャンク（`lm_score`）を削除し、インラインRで`OLS_missing_A`の係数を使うようにした。
4. 使われていないコードを削除: 「没コード」の非表示チャンク（非推奨の`data_frame()`・`funs()`を使用）、コメントアウトされた厳密マッチングのチャンク、コメントアウトされたダイアグラム（`grViz`）、HTMLコメント2つ。
5. `sample_frac(0.5)`（現在のdplyrでは置き換えが推奨されている関数）→`slice_sample(prop = 0.5)`。同じseedで全く同じ標本が抽出され、結果の数値は変わらなかった。
6. `Matching::Match()`はデフォルト（`estimand = "ATT"`）で処置群における平均処置効果（ATT）を推定すること、今回のデータでは効果が一定なのでATT=ATEであることを本文に追記。
7. 細かい表記の修正（「これまでの学習した」→「これまでに学習した」、コメントの「ランダムに選ばれて大卒にする」→「ランダムに選んで大卒にする」）。
   - **追加で見つけて修正**: `Match()`の`Weight = 1`のコメントが「ユークリッド距離に基づくマッチング」となっていたが、ヘルプによると`Weight = 1`は「各共変量の分散の逆数で重みづけた距離」（デフォルト）。コメントを修正した（共変量が1つの今回は結果は同じ）。
8. **「（おまけ）Pythonで同様の作業を行う場合」を追加**: NumPyでのデータ生成、SciPyでの$t$検定（Rの`t.test()`のデフォルトに合わせて`equal_var=False`）、statsmodelsでの回帰分析、scikit-learnの`NearestNeighbors`による最近傍マッチング（ATT）。一時的なvenvで実行し、回帰の大卒の係数500.9、マッチングのATT 501.0とR版とほぼ同じ結果になることを確認（乱数の生成方法がRと違うため数値は完全には一致しない旨を本文に明記）。

## 2026-10-21: 第5回に「（参考）共変量が複数ある場合：回帰分析・マッチング・傾向スコア」を追加

ユーザーの依頼で、マッチング法の節の後（参考文献の前）に、共変量を3つに増やしたデータで4つの方法（重回帰・マッチング・傾向スコアマッチング・IPW）を比較する参考節（第8節）を追加。

- **新しいデータを生成した理由**: 本編のDGPは「能力80以上の人からだけ大卒が選ばれる」ため、能力80未満の人が大卒になる確率は0で、比較相手がいない（オーバーラップが成り立たず、IPWでは0で割ることになる）。そこで、大卒になる確率が共変量によってなめらかに変わるDGPを別に用意した（本文でもこの理由を説明）。
- **DGP**（`df_multi`、n=10,000、`set.seed(1)`）: 能力$A$〜U(0,100)、親の所得$P$〜U(200,1000)、都市部出身$U$〜Bernoulli(0.5)。大卒になる確率は$e=\text{logistic}(-4+0.04A+0.003P+0.6U)$（範囲0.03〜0.97でオーバーラップ良好）。所得は$Y=200+10A+0.5P+100U+500X+\varepsilon$（$\varepsilon$〜N(0,50²)）。効果は全員500で一定なのでATE=ATT=500。本文にDiagrammeRで因果ダイアグラムも追加。
- **推定結果**: 単純な平均の差835.4（大きなバイアス）、重回帰500.3、共変量マッチング502.2、傾向スコアマッチング501.5、IPW 504.2。マッチングは`Matching::Match(..., estimand = "ATE")`で、他の方法と同じくATEを推定。傾向スコアは`glm(..., family = binomial)`のロジスティック回帰で推定（係数は真の値に近い）。IPWは重み付き平均の差。
- **わかりやすさのための工夫**: 傾向スコアの分布を大卒・非大卒で重ねたヒストグラム（オーバーラップの確認）、IPWの重みをつける前と後での共変量の平均の比較表（重みなしでは大卒者の能力62.7・非大卒者36.2が、重み付きでは50.0・49.8にそろう）、4つの推定結果の比較表、各方法の前提（無交絡性・オーバーラップ・モデルの正しさ）のまとめ。
- 表示の調整: tibbleのままだと比較表の数値が「500.」のように3桁に丸められ、共変量の比較表は列が省略されてしまうため、`knitr::kable()`で表として表示。見出しにつけていた「1.」〜「4.」は自動の節番号と二重になるので外した（8.1〜8.6）。
- Python付録はこの節に対応するコードをまだ含んでいない。
- （追記）ユーザーの依頼で、傾向スコアを使った2つの方法を、より一般的に使われるパッケージに差し替えた。
  - **傾向スコアマッチング**: `Matching::Match()`→**{MatchIt}**の`matchit(..., method = "nearest", distance = "glm", estimand = "ATT", replace = TRUE)`。効果は`match.data()`で取り出したデータに対し、マッチングの重みつきで`estimatr::lm_robust(income ~ university, weights = weights, se_type = "HC1")`で推定（501.9）。MatchItの最近傍マッチングはATEに対応していないためATTを推定対象とし、今回は効果が一定でATT=ATEである旨を本文に明記。
  - **復元マッチング（`replace = TRUE`）にした理由**: 今回は大卒者（5215人）のほうが非大卒者（4785人）より多く、傾向スコアが高い非大卒者が少ないため、非復元では推定値が約882と大きく偏る（プロトタイプで確認。大卒者の割合を35%に下げたデータでも非復元では638だった）。本文でも理由を説明し、非復元の場合の値はインラインRで計算して表示している。
  - **IPW**: 手計算の重み付き平均→**{WeightIt}**の`weightit(..., method = "glm", estimand = "ATE")`と`lm_weightit()`。推定値は手計算と同じ504.2で、標準誤差（5.04）は傾向スコアの推定を考慮したものになる（以前の「`lm()`の重み付き回帰の標準誤差は正しくない」という注意書きは不要になったので削除）。
  - **バランスの確認**: 手作りの平均比較表→**{cobalt}**の`bal.tab(..., un = TRUE, disp = "means")`（重み付け・マッチング前後の平均と標準化平均差）。マッチング（ATT）では非大卒者が大卒者の平均（能力≈62.7）にそろい、IPW（ATE）では両群が全体の平均（能力≈50）にそろう、という違いを本文で説明した。
  - 「共変量そのものを使ったマッチング」（8.3節）は、本編と同じ`Matching::Match()`のまま。
  - `{MatchIt}`・`{WeightIt}`・`{cobalt}`をCRANからインストールした（`{estimatr}`は第4回で導入済み）。
- （追記）ユーザーの指示で、第5回のマッチングをすべて**{MatchIt}に統一**し、標準誤差についての解説を追加した。
  - **本編「7 マッチング法」**: `Matching::Match()`→`matchit(university ~ ability, method = "nearest", distance = "euclidean", estimand = "ATT", replace = TRUE)`。流れを「`matchit()` → `bal.tab()`でバランス確認 → `match.data()`で取り出して`lm_robust()`で重みつき回帰」に統一し、`bal.tab()`の見方（`M.0`/`M.1`、`Un`/`Adj`、標準化平均差の0.1の目安）と、最近傍マッチングがATTしか推定できない理由（大卒者一人ひとりにだけ相手を探す片方向のマッチングのため）、復元マッチングの意味を本編で説明。推定値は502.8（以前の`Match()`では502.5）。冒頭の`p_load()`は`Matching`→`MatchIt, cobalt, estimatr`に変更。「傾向スコアマッチングはここでは扱わない」という一文は「次節の参考で扱う」に変更。
  - **8.3節（共変量でのマッチング）**: `distance = "mahalanobis"`（共変量の単位の違いを調整する距離）で`matchit()`を使用、ATT推定値501.9。
  - **8.4節（傾向スコアマッチング）**: 本編と重複する説明を削り、「`distance = "glm"`にするだけ」という違いが分かる形に整理。
  - **比較表**の手法名に推定対象（ATT/ATE）を併記。
  - **標準誤差の解説**（8.6節「標準誤差について」）: マッチング後はロバスト標準誤差（MatchItの公式解説で、重みがつく復元マッチングでは推奨。非復元ではペアごとのクラスター頑健標準誤差）が近似的なものであること、ブートストラップも使われること、傾向スコアが推定値であることによる誤差を`lm_weightit()`は考慮するが傾向スコアマッチング後のロバスト標準誤差は考慮しないこと。MatchItの公式解説「Estimating Effects After Matching」の内容を確認した上で記述。本編のマッチングの節からもこの解説にリンク。
  - 参考文献にMatchIt・WeightItの公式サイトを追加。Python付録の「Rの`Matching::Match()`と同じく」という記述も`matchit()`に合わせて修正。
- （追記）**第5回の参考文献を更新**（全リンクの生存と内容を確認済み）。
  - 矢内勇生氏の講義ノートを、旧URL（`/jp/classes/econometrics2/contents/R/...`）から、2020年度版の講義資料（`https://yukiyanai.github.io/econometrics2/`の「回帰分析」「傾向スコア」の章）に更新。
  - The Effect（2021）の第13章・第14章は継続（第14章がマハラノビス距離・傾向スコア・IPWを扱っていることを確認）。
  - 新規追加: Cunningham "Causal Inference: The Mixtape"（ウェブでは改訂中の第2版 "The Remix" が公開。"Potential Outcomes and Randomization"・"Unconfoundedness"の章が回帰・最近傍マッチング・傾向スコア・IPWを扱い、Rコードつき）、Hernán & Robins (2020) "Causal Inference: What If"（PDF無料）。
  - MatchIt・WeightIt公式サイトは1項目にまとめた。DGPの出典（安藤 2015）は従来どおり。
- （追記）**Python付録に、8節（共変量が複数ある場合）に対応するコードを追加**（付録の「（参考）共変量が複数ある場合：回帰分析・マッチング・傾向スコア」）。
  - Pythonには{MatchIt}・{WeightIt}のような定番のパッケージがないため、statsmodels（重回帰、`smf.logit()`による傾向スコアの推定、`smf.wls()`によるIPW）とscikit-learnの`NearestNeighbors`（`metric="mahalanobis"`による共変量マッチング、傾向スコアによるマッチング。いずれも復元・ATT）で、仕組みが分かる形で実装。バランスの確認（マッチング前後・重み付けの前後の共変量の平均）も含めた。
  - 掲載するコードそのものを一時的なvenvで実行して確認: 単純な平均の差833.3、重回帰500.0、マッチング502.6、傾向スコアマッチング501.0、IPW 497.4。傾向スコアの係数も真の値に近い。重み付き平均では両群の能力が50.3・50.5にそろう。
  - バランス表の重み付き平均は、pandasのバージョンで挙動が変わる`groupby().apply()`を避け、「重み×値の合計 ÷ 重みの合計」で計算する形にした。
  - マッチング・IPWの標準誤差は計算しておらず、`wls`の標準誤差は傾向スコアの推定を考慮していない旨と、ブートストラップやDoWhyなどの選択肢を注記。

## 2026-10-28: 06_IV.Rmd → 06_IV.qmd

第6回「計量経済学２：操作変数法」を、第1〜5回と同じ方針でqmd化。

### やったこと

1. **[06_IV.qmd](06_IV.qmd) を新規作成**。YAMLは第1〜5回と同じ形（`subtitle`、`link-external-newwindow` + `link-external-filter`、非表示のセットアップチャンクで`dev = "ragg_png"`）。図のサイズは元と同じ高さ3.5・幅5。
2. `%>%`→`|>`（9箇所）。
3. 明らかな誤字の修正: コメントの「`sample_fram()`」→`sample_frac()`、本文の「{textreg}」→「{texreg}」、「開示しつも」→「開示しつつも」、参考文献の「Introuction」→「Introduction」。
4. `{Hmisc}`がこのマシンに未インストールだったため、初回レンダリング時に`pacman::p_load()`がCRANからインストールした（その際のメッセージがhtmlに出たので、インストール後にもう一度レンダリングした）。
5. レンダリングして結果の数値を確認: 欠落変数を無視した回帰 674.7・713.6、第一段階 0.396、誘導型 201.8、IV推定値 509.67（割り算・`ivreg()`・`iv_robust()`で一致）。

### 確認したこと（提案事項の根拠）

- データ生成のコードで、`case_when()`の最初の条件が`exemption == 1`になっているため、能力80以上で元々大卒だった人も、学費免除に当たると50%の確率で非大卒になってしまう（seed 0では312人中151人）。本文・コードのコメントの「能力80以上で大卒となった人は対象外（学費免除の有無に関わらず卒業できる）」と食い違う（IVの用語では「defier」が生じ、単調性の仮定が満たされない。ただし効果が全員500で一定なので、IV推定値には偏りが出ない）。
- `sample_frac(0.5)`→`slice_sample(prop = 0.5)`に置き換えても、同じseedで全く同じデータになることを確認。

## 2026-10-28: 06_IV.qmdへの提案事項の反映

ユーザーの承認を受けて、変換時に提案した9項目をすべて反映。

1. **表を`{stargazer}`・`{texreg}`から`{modelsummary}`に変更**（第4・5回の方針に合わせた）。`AER::ivreg()`と`estimatr::iv_robust()`の結果もそのまま表にできた。「stargazerだとなぜかエラーがでたのでtexregを使用」のコメントは削除。htmlへの出力も`texreg::htmlreg()`から`modelsummary(..., output = "06ivreg_table.html")`に変更（`eval=FALSE`のまま）。`p_load()`から`stargazer`・`texreg`・`Hmisc`を外し、`modelsummary`・`skimr`を追加。
2. **データ生成のコードを本文に合わせて修正**: `case_when()`の条件の順番を入れ替え、`university == 1 ~ 1`を先に判定するようにした（能力80以上で既に大卒の人は、学費免除に当たっても大卒のまま。defierがいなくなる）。`case_when()`は上から順に判定するので順番に注意する、というコメントも追加。これにより結果が変わった: 欠落変数を無視した回帰 699.4・756.9、第一段階 0.446（旧0.396）、誘導型 227.0、IV推定値 508.58（SE 14.38、ロバストSE 14.33）。「なぜ40%なのか」の説明を「なぜ50%ではなく約45%なのか」に書き直した（学費免除者約3,000人のうち、能力80以上で元々大卒の約300人を除いた約2,700人の50%＝約1,350人が学費免除によって大卒になる → 1350/3000=0.45。大卒率0.55と0.10の差としても説明）。`head(df)`の6行は修正前と同じ。
3. 本文の細かい修正: 第一段階・誘導型の「学歴ダミーの係数推定値」→「学費免除ダミーの係数推定値」、「誘導形」→「誘導型」、「テストの点数」への言及を削除、「手動で二段階の推定する」→「推定を行う」、「500万を正確に推定できている」→「500万円を、ほぼ推定できている」、「学費補助」→「学費免除」（2箇所）、「大卒になる確率が約40%上昇」→インラインRで「約45%ポイント上昇」。
4. コードを第5回のqmdにそろえた: `sample_frac(0.5)`→`slice_sample(prop = 0.5)`、`no_university_df["university"] = 0`→`mutate()`、乱数の種などのコメント、`iv_reg =`→`<-`、2つ目のダイアグラムのチャンクの`p_load(DiagrammeR)`を削除。
5. 記述統計を`Hmisc::describe()`から`skimr::skim()`（第3回で扱った関数）に変更し、ダミー変数の平均が割合を表すことを一言追加。
6. **「弱操作変数の確認」の小節を追加**（5.4。ロバスト標準誤差は5.5に）: `summary(iv_reg, diagnostics = TRUE)`の出力と、Weak instruments（第一段階のF検定。目安F>10、近年はより厳しい基準もある。今回は約3,013）・Wu-Hausman・Sargan（操作変数が1つなのでNA）の簡単な説明。TSLSの節の`summary(iv_reg)`は`modelsummary(iv_reg)`に置き換えた。
7. 使われていない部分を削除: {ivpack}（CRANから削除）のコメントアウトされた節、ロバスト標準誤差についてのHTMLコメント（「ロバスト標準誤差のほうが若干大きく」とあったが、実際にはわずかに小さく、内容も誤っていた）。
8. 参考文献を第5回と同じ書式で刷新: 矢内勇生「計量経済学応用」の新しい版（Topic 9 操作変数法）、The Effect 第19章、Mixtape（Remix）の「Instrumental Variables」の章を追加。リンクはすべて200を確認。
9. **「（おまけ）Pythonで同様の作業を行う場合」を追加**: NumPyでのデータ生成（修正後のDGP）、statsmodelsでのOLS・第一段階・誘導型、linearmodelsの`IV2SLS.from_formula("income ~ 1 + [university ~ exemption]")`によるTSLS、`first_stage`（Partial F）と`wu_hausman()`、`cov_type="robust", debiased=True`（HC1相当）のロバスト標準誤差と`compare()`の比較表。掲載したコードをそのまま一時的なvenvで実行し、OLS 695.0・746.7、第一段階0.433、誘導型222.5、IV推定値513.8、第一段階F 2,854を確認（venvは削除済み）。

## 2026-10-28: 06_IV.qmdのデータ生成コードを単純化し、seedを10101に変更

ユーザーの依頼で、データ生成のコードを単純化（能力の一様分布・正規分布の誤差項は元のまま）。

1. `filter()`→`slice_sample()`→`anti_join()`→`bind_rows()`→`arrange()`→`case_when()`と中間のデータフレーム4つを使っていたコード（約40行）を、`tibble()`と1つの`mutate()`の中で`rbinom()`と`if_else()`を使って変数を1つずつ作る形（約10行）に変更。能力80以上の人は「ちょうど半分」ではなく「確率50%で」大卒になるが、本文はもともと「約2,000人中から約1,000人」なので食い違いはない。「まだ大卒でない学費免除者」を`university == 0 & exemption == 1`と直接書くので、`case_when()`の順番の問題も起きなくなった。コードの前に「前回はfilter()などで抽出・結合したが、今回はrbinom()でmutate()の中で1つずつ作る」という説明を追加。
2. `set.seed(0)`→`set.seed(10101)`。結果: 欠落変数を無視した回帰 687・746、第一段階 0.46、誘導型 229、IV推定値 502.0（SE 14.1、ロバストSE 14.2）、弱操作変数のF 3,176.5。
3. 第一段階が0.46になったため、「なぜ50%ではなく約45%と推定されるのか」→「なぜ50%より小さい値が推定されるのか」に変更（理論値0.45の説明はそのまま）。
4. Pythonのおまけも同じ形（`np.where()`と`rng.binomial()`）に直し、`default_rng(10101)`に変更。掲載したコードを一時的なvenvでそのまま実行し、本文の数値を更新（OLS 690・749、第一段階0.44、誘導型216、IV推定値487（SE約15）、第一段階F 2,956）。venvは削除済み。

## 2026-10-28: 06_IV.qmdで`AER::ivreg()`を`ivreg::ivreg()`に変更し、modelsummaryでの標準誤差の書き換えを追加

ユーザーの依頼で以下を反映。

1. `p_load()`の`AER`→`ivreg`、`AER::ivreg()`→`ivreg::ivreg()`。{ivreg}（0.6-8）がこのマシンに未インストールだったため、レンダリング前にCRANからインストールした（`p_load()`のインストールメッセージがhtmlに出るのを避けるため）。推定値・標準誤差・`summary(..., diagnostics = TRUE)`の結果は{AER}版と同じ（IV推定値502.015、SE 14.102、弱操作変数のF 3,176.5）。
2. TSLSの節に、{AER}版との違いについての短い注を追加（もともと{AER}の関数で、同じ開発者が独立させて開発を続けている／書き方と推定結果は同じで、回帰診断の機能などが追加されている／古い資料の`AER::ivreg()`はそのまま読み替えてよい／両方読み込むと関数名が重なるので`ivreg::ivreg()`と明示する）。
3. ロバスト標準誤差の節に「（参考）`modelsummary()`で標準誤差を書き換える」の小見出し（番号なし）を追加。同じ`iv_reg`を2列並べて`vcov = list("iid", "HC1")`とし、通常の標準誤差（14.102）とロバスト標準誤差（14.243）を比較。2列目が`iv_robust(se_type = "HC1")`と一致することを本文で説明（{sandwich}・{fixest}を含めた3つの方法で完全一致することを事前に確認済み）。
   - メモ: `vcov = "iid"`を`iv_robust`のオブジェクトに指定すると、modelsummaryが「iv_robustのデフォルトのvcovはIIDとは限らない」という警告を出す（表示ラベルが実際と食い違う）。そのため`iv_robust`は比較表に入れず、`ivreg`の2列だけにした。

## 2026-10-28: 06_IV.qmdの参考文献のMixtapeの記述を修正

ユーザーの指摘で、参考文献の「Causal Inference: The Mixtape（現在ウェブ上では改訂中の第2版"The Remix"が公開されている）」を、書名「Causal Inference: The Remix」とし、「"Causal Inference: The Mixtape"（2021年）の第2版」という説明に変更（改訂は終了しているため「改訂中」を削除）。URLはそのまま。

## 2026-10-28: 05_OLS_Matching.qmdの参考文献のMixtapeの記述を第6回にそろえて修正

第6回と同じく、書名を「Causal Inference: The Remix」とし、「"Causal Inference: The Mixtape"（2021年）の第2版」という説明に変更（「改訂中」を削除）。章へのリンクと説明はそのまま。再レンダリング済み（`docs/05_OLS_Matching.html`は次のcommit時に更新）。

## 2026-11-03: 07_RDD.Rmd → 07_RDD.qmd

第7回「計量経済学３：回帰不連続デザイン（+モンテカルロ・シミュレーション入門）」を、第1〜6回と同じ方針でqmd化。

### やったこと

1. **[07_RDD.qmd](07_RDD.qmd) を新規作成**。YAMLは第6回と同じ形（`link-external-newwindow` + `link-external-filter`、非表示のセットアップチャンクで`dev = "ragg_png"`）。図のサイズは元と同じ高さ4・幅6。
2. **ユーザーの依頼で、冒頭の日付を「First version: 2019-05-31 / This version: (レンダリング日)」の2行に**。`subtitle: "First version: 2019-05-31<br>This version: `r Sys.Date()`"`（titleと同じく`<br>`で改行できる）。初公開日は、git履歴で`docs/07_RDD.html`が最初に追加されたコミット（1b8d595、2019-05-31）と、そのhtml内の日付（2019-05-31）から判断した。リポジトリ自体の最初のコミット（2019-04-11）にも07_RDD.Rmdはあるが、docs/（公開用）には入っていなかった。
3. `%>%`→`|>`（26箇所）。チャンクのヘッダー`{R}`→`{r}`（4箇所）。
4. 明らかな誤字の修正: 「コント―ル」→「コントロール」、「実際に施行してみる」→「実際に試してみる」、「1000回施行して」→「1000回試行して」、「180点を大卒とおなり」→「180点以上だと大卒となり」、「標準誤差が大きく傾向」→「大きくなる傾向」、「(`reg2`)だとおよび約」→「だと約」、コメントの「# バンド幅=50」→「# バンド幅=30」（実際のコードは30）、「#平均、標準誤差」→「#平均、標準偏差」、参考文献の「Introuction」→「Introduction」。
5. レンダリングして結果を確認（約10秒。1000回のモンテカルロも含む）: reg1 804.4、reg2 481.6、モンテカルロの平均464.1・SD 7.6、線形RD 527.3、多項式RD 461.0/488.3/523.1、局所線形RD（n=1万）494.3/510.8/501.2/569.3、（n=100万）469.0/495.6/498.1/502.1、局所2次RD（n=1万）519.3/510.8/527.5/556.4、（n=100万）496.5/498.7/496.6/506.0。大卒の割合は約10.7%（コメントの「10%くらい」と合う）。

## 2026-11-03: 07_RDD.qmdへの提案事項の反映

ユーザーの承認を受けて、変換時に提案した11項目をすべて反映。

1. **表を`{stargazer}`から`{modelsummary}`に変更**。係数の多い表（多項式RD・局所RD）は`fmt = 1`。列名は「一次」〜「四次」「バンド幅=30」など。交差項は表では`university × score_gap`と表示されるので、本文の説明に「（コードの`score_gap:university`）」を添えた。
2. 本文の誤りを修正: 「サンプルサイズを確保するために**閾値**を大きくすると」→「**バンド幅**を大きくすると」（2箇所）、線形RDの係数名`score`・`score:university`→`score_gap`・`university × score_gap`、「多項式の次元」→「次数」、「高次元回帰モデル」→「高次の多項式」。
3. モンテカルロの説明を数値に合わせた: 平均464.1は`reg2`の推定値481.6と離れているので、「標準偏差7.6が`reg2`の（ロバスト）標準誤差約7.5に近い」とだけ述べ、標準誤差の意味を一文で説明。`score`を入れてもバイアスが残る理由（`score`は能力を誤差つき・非線形にしか反映しない）を一文追加。本文中の標準誤差は、非表示チャンクで`sandwich::vcovHC(reg2, type = "HC1")`から計算。
4. コードの整理: シミュレーション結果の変数`coef`→`coef_sim`（関数`coef()`との重なりを避ける）、ループ内の`reg2`→`reg2_sim`（本文のreg2を上書きしないため）、`=`→`<-`、大卒ダミーの`case_when()`→`if_else(score >= 180, 1, 0)`、`p_load()`から未使用の`stargazer`・`Hmisc`・`estimatr`・`texreg`を外し、`modelsummary`・`skimr`・`rdrobust`を追加。
5. 記述統計を`Hmisc::describe()`→`skimr::skim()`。
6. **繰り返しのコードを関数とforループにまとめた**: `estimate_rd_by_bw(df, formula, bandwidths = c(30, 10, 5, 1))`（バンド幅ごとに`filter()`して`lm()`し、「バンド幅=30」などの名前でリストに保存）。推定式は`linear_formula`・`secondpoly_formula`としてオブジェクトに保存。局所線形RD・局所二次RD（それぞれn=1万・100万）の16個の`lm()`が4回の関数呼び出しになった。推定値は変更前と完全に一致。
7. **すべての表でロバスト標準誤差**（`modelsummary(..., vcov = "HC1")`、第6回で紹介した方法）。最初の表の前に説明を追加。補足の節の「標準誤差は修正しなかったが、ロバスト標準誤差に置き換えるほうが望ましい」は削除。
8. **補足に「（参考）{rdrobust}パッケージによるRD推定」を追加**: `rdrobust(y, x, c = 180)`（MSE最適バンド幅・三角カーネル・バイアス補正つき頑健信頼区間の説明つき。推定値約510、バンド幅約8.5）と`rdplot()`。{rdrobust}（4.1.1）をCRANからインストール。
9. モンテカルロのヒストグラムを`hist()`→`ggplot2`（真の値500に破線、シミュレーションの平均に赤線）。
10. **参考文献を刷新**（第5・6回と同じ書式）: 安藤(2015)（DGPの出典である旨を追記）、安藤の講義資料、矢内「計量経済学応用」Topic 8 回帰不連続デザイン（新しいURL）、The Effect第20章、The Remix「Regression Discontinuity」の章、Cattaneo, Idrobo and Titiunik (2020)（arXiv版）、RD Packages。リンクはすべて200を確認。
11. **「（おまけ）Pythonで同様の作業を行う場合」を追加**: NumPyの`generate_data(rng, n)`関数、statsmodels（`cov_type="HC1"`）と`summary_col()`での回帰・線形RD・二次RD、モンテカルロの1000回ループとヒストグラム、`estimate_rd_by_bw()`のPython版、Python版`rdrobust`。一時的なvenvで掲載コードをそのまま実行し、数値を確認（reg1 799.6、reg2 474.9、モンテカルロ平均464.3・SD 7.6、rdrobust 520.1・バンド幅6.5）。venvは削除済み。
- ブラウザでヒストグラムとRDプロットの表示を確認済み。

## 2026-11-03: 第1〜6回の冒頭にも「First version」を追加

ユーザーの依頼で、第7回と同じく`subtitle: "First version: YYYY-MM-DD<br>This version: `r Sys.Date()`"`の形に変更し、6つとも再レンダリング。

初公開日は、各回の`docs/*.html`が最初にgitに追加されたコミットの日付と、そのhtml内の日付から判断（両者はすべて一致）:

| 回 | First version | コミット |
|---|---|---|
| 01_elements | 2019-04-11 | cbfcb42 (190411docs) |
| 02_data_wrangling | 2019-04-16 | 7f3a53a |
| 03_EDA | 2019-04-23 | 3c66e33 |
| 04_OLS | 2019-04-23 | decb6c3 |
| 05_OLS_Matching | 2019-05-16 | 5fe7b4b（コミットメッセージは「180516」だが2019年の誤記） |
| 06_IV | 2019-05-24 | cae4771（当時のタイトルは「〜機械学習 5」となっていたが中身は操作変数法） |
| 07_RDD | 2019-05-31 | 1b8d595 |

再レンダリング後のhtmlの本文テキストを直前のコミットと比べ、変わったのは日付の行だけであることを確認（This versionもレンダリング日の2026-11-03に更新される）。

**今後の回も**: qmd化の際は、同じ方法（`git log -- docs/XX.html`の最初のコミット）で初公開日を調べて`First version`に入れる。

## 2026-11-03: 05_OLS_Matching.qmdのデータ生成コードを単純化（元の方法は折りたたみで残す）

ユーザーの依頼で、第6・7回と同じく、データ生成のメインのコードを単純な形に変更。

1. メインのコード: `tibble(ID, ability = runif())`のあと、1つの`mutate()`で`university = if_else(ability >= 80, rbinom(n, 1, 0.5), 0)`と`income`を作る形（`set.seed(0)`はそのまま）。第5回で初めて`rbinom()`・`if_else()`が出てくるので、`runif()`・`rbinom()`・`rnorm()`・`if_else()`の説明をコメントで追加。
2. 元のコード（`filter()`→`slice_sample()`→`anti_join()`→`bind_rows()`→`arrange()`）は、`#| eval: false` + `#| code-fold: true` + `#| code-summary: "他のデータ作成方法（…）"`のチャンクとして、メインのコードの直後に残した（クリックで展開、実行はしない）。前に「能力が80以上の人からちょうど半分を抽出して…という手順で作る方法」という説明と、各関数の一言説明を追加（`slice_sample()`・`anti_join()`は第2回で扱っていないため）。
   - メモ: Quartoの`code-fold`は`eval: false`のチャンクにも効く（`<details class="code-fold">`になる）。
3. 数値の変化（本文の数値はすべてインラインRなので自動で更新）: 平均所得の差・単回帰 945.7→946.6、真のモデルの大卒の係数 501.9→502.1、大卒の人数 1032→1051、最近傍マッチングのATT 502.8→498.0。第8節（共変量が複数ある場合）は`set.seed(1)`で別に生成しているので変化なし（テキストの差分で確認）。
4. Pythonのおまけのデータ生成も`np.where(df["ability"] >= 80, rng.binomial(1, 0.5, n), 0)`に変更。一時的なvenvで実行し、平均の差942.5、真のモデル501.2、マッチングのATT 499.7を確認（本文にPythonの数値の記載はなし。第8節のPythonは変化なし）。venvは削除済み。
5. **第6回の本文も修正**: 「前回は`filter()`と`slice_sample()`で抽出し…結合する方法で生成した。今回は`rbinom()`を用いて…」→「前回と同じく`rbinom()`と`if_else()`を用いて…。前回のコードに、学費免除ダミーの作成と大卒ダミーの修正（2行）を加えればよい」。06_IV.htmlも再レンダリング（数値は変化なし）。

## 2026-11-03: 08_Fixed_Effects.Rmd → 08_Fixed_Effects.qmd

第8回「計量経済学４：固定効果モデル」を、第1〜7回と同じ方針でqmd化。

### やったこと

1. **[08_Fixed_Effects.qmd](08_Fixed_Effects.qmd) を新規作成**。YAMLは第7回と同じ形（First version / This version、`link-external-newwindow` + `link-external-filter`、`dev = "ragg_png"`）。First versionは2019-06-07（`docs/08_Fixed_Effects.html`が最初に追加されたコミット2b39f39、当時のhtml内の日付も2019-06-07）。図のサイズは元と同じ高さ4・幅6。
2. `%>%`→`|>`（10箇所）、`{-}`→`{.unnumbered}`（3箇所）。
3. 明らかな誤字の修正: 「`{plm}`パッケージ含まれている」→「に含まれている」、「`fixest`の`feols'」（バッククォートの対応ミス）→「`feols()`」、「Pacakge」→「Package」、「Introuction」→「Introduction」。
4. 初回レンダリング時に`pacman::p_load()`が不足パッケージをインストールし、そのメッセージがhtmlに出たので、もう一度レンダリングした。
5. 結果を確認（元のhtmlと同じ）: Pooled value 0.116・capital 0.231、one-way FE 0.110・0.310、two-way FE 0.118・0.358（クラスターSEはlm_robustでcapital 0.049、fixestで0.048と小さく異なる）。

### 確認したこと（提案事項の根拠）

- LSDVの式で`\\`による改行がMathJaxで効かず、「where D2 = …」が同じ行に続いて表示される。
- 参考文献のMixtapeのリンク（`panel-data.html?panelset=r-code`）は404。The Remixでは`https://mixtape.scunning.com/08-panel_data`（第8章 Causal Panel Designs）。
- 矢内「計量経済学応用」にはパネルデータ・固定効果の独立した章はない（差の差法の章のみ）。

## 2026-11-03: 08_Fixed_Effects.qmdへの提案事項の反映

ユーザーの承認を受けて、変換時に提案した9項目をすべて反映（9はpyfixestとlinearmodelsの両方を採用し、どちらが多く使われているかの解説つき、というユーザーの指示）。

1. **表を`texreg::screenreg()`から`{modelsummary}`に変更**。個体ダミー・年ダミーの係数は`coef_omit = "factor"`で省略し、`add_rows`（`tribble()`）で「個体固定効果」「年固定効果」の行（X）を追加。fixestとの比較表では、modelsummaryの`FE: firm`・`FE: year`・`R2 Within`の行を説明（lm_robustの列は空欄になるが同じ固定効果を含む旨も記載）。
2. 本文・数式の修正: 「時間固定効果モデル（グループ間推定：between）」の「（グループ間推定：between）」を削除（between推定は個体平均を使う別の推定方法）。LSDVの式と平均差分法の式を`aligned`環境に（LSDVの`\\`改行がMathJaxで効いていなかった）。「plmを用いた推定も参考に残している」（実際にはなかった）を削除。
3. パネルデータの例の表: 日本語への`rename()`をやめ、`knitr::kable(col.names = c("企業ID", ...))`で見出しだけ日本語に。
4. パッケージ: `stargazer`・`texreg`・`lmtest`を外し、`modelsummary`を追加。`plm`はデータのためだけに使うとコメント。`data("Grunfeld", package = "plm")`と明示。
5. **{fixest}の節を拡充**: one-wayとtwo-wayの両方を`feols()`で推定し、lm_robustと並べて比較。`{fixest}`が実証研究で広く使われていること（第6回のIV、第9回のDIDにも使える）を追記。クラスタロバストSEのわずかな違い（two-wayのcapitalで0.0491と0.0478）の理由（固定効果がクラスタに入れ子になっている場合、fixestはその固定効果の数を小標本補正に含めない）を説明し、`ssc = ssc(fixef.K = "full")`でlm_robustと完全に一致することをコードで示した。
6. クラスタ数が少ない（10）ことへの注意を「パッケージとデータ」の節に追加（クラスタロバストSEは小さめに出がち、実際の研究ではワイルド・クラスタ・ブートストラップなど）。
7. **「（参考）一階階差モデル」を追加**（one-wayの後）: `group_by(firm)`と`dplyr::lag()`で差分をとり、定数項なし（`- 1`）で`lm_robust()`。`coef_rename`で変数名をそろえてone-way FEと比較（FD: value 0.089・capital 0.279、FE: 0.110・0.310）。2期なら一致、3期以上では一般に不一致である旨を説明。
   - **ハマりどころ**: `{plm}`を`{tidyverse}`より後に読み込むと、`plm::lag()`が`dplyr::lag()`を上書きし、差分がすべて0になって係数がNAになった。`p_load()`で`plm`を最初に読み込み、さらに`dplyr::lag()`と明示し、本文でもその理由を説明した。
8. 参考文献を刷新（第5〜7回と同じ書式）: 安藤の講義資料、The Effect第16章、The Remix「Causal Panel Designs」（`https://mixtape.scunning.com/08-panel_data`。旧リンクは404）、estimatrの「Getting started」、fixest公式サイト（estimatrのPDFマニュアルは削除）。
9. **「（おまけ）Pythonで同様の作業を行う場合」を追加**: データはRdatasetsのCSV（`plm/Grunfeld.csv`）から読み込み（SSL証明書エラーの注記は第4回と同じ文面）。statsmodelsのPooled OLS（HC1）、pyfixestの`pf.feols("inv ~ value + capital | firm + year", vcov={"CRV1": "firm"})`と`pf.summary()`、linearmodelsの`PanelOLS.from_formula("... + EntityEffects + TimeEffects")`と`fit(cov_type="clustered", cluster_entity=True, group_debias=True)`。
   - pyfixestのSEはRのfixestと一致（capital 0.048）。linearmodelsは`group_debias=True`でlm_robust（Stata）と一致（0.049）、指定しないと0.047。
   - pyfixest 0.60.0の`pf.etable()`は固定効果の行の表示が誤っていた（two-wayのモデルでfirm・yearとも「-」）ので使わず、`pf.summary()`にした。
   - どちらが多く使われているかの解説: PyPIの直近1か月のダウンロード数（2026年11月時点、pypistats.orgのAPIで確認）はlinearmodels約35万回、pyfixest約12万回。linearmodelsは歴史が長く解説も多い、pyfixestは経済学の実証研究者の間で急速に普及、ダウンロード数は依存関係によるものも含むので目安、と記載。
   - 掲載したコードを一時的なvenvでそのまま実行して確認し、venvは削除済み。

## 2026-11-03: 08_Fixed_Effects.qmdを{fixest}中心の構成に変更

ユーザーの同意を受けて、推定の節を`fixest::feols()`をメインに、`lm_robust()`を参考扱いに組み替えた（第9回のqmd化でも同じ方針を提案予定）。

- 「# lm_robustによる推定」と「# fixestによる推定」の2節を、「# fixestによる推定」1節にまとめた: Pooled OLS（`vcov = "iid"`と`"hetero"`。後者はlm_robustのHC1と一致）→ One-way（`factor(firm)`のLSDVと`| firm`の比較）→（参考）一階階差モデル（`feols(d_inv ~ d_value + d_capital - 1, cluster = ~firm)`）→ Two-way（LSDVと`| firm + year`）→ **標準誤差の小標本補正**（`{#ssc}`。LSDV・Stata・lm_robustは固定効果の数を補正に含める、`| `で指定したfeolsは入れ子の固定効果を含めない、`ssc(fixef.K = "full")`で一致）→（参考）lm_robustによる推定（one-way・two-wayをfixestと並べた表）。
- 表では個体ダミー・年ダミーの係数を`coef_omit = "factor"`で省略し、`add_rows`で「個体ダミー」「年ダミー」の行を追加（`|`で指定した固定効果は`FE: firm`などの行に自動で出る）。
- 「パッケージとデータ」の説明と`p_load()`のコメントもfixest中心に書き換え。
- 確認した数値: LSDVのクラスタSE（two-wayのcapital 0.0491）＝lm_robust（stata）＝`fixef.K = "full"`、`| firm + year`は0.0478。one-wayではLSDV 0.054、FE 0.053。Pooledの`vcov = "hetero"`はlm_robust HC1と完全一致。
- Pythonのlinearmodelsの説明（`group_debias=True`で一致する相手）を「LSDV・`fixef.K = "full"`のfeols・lm_robust」に更新。

## 2026-11-03: 09_DID.Rmd → 09_DID.qmd

第9回「計量経済学5：差分の差分(DID)法」を、第1〜8回と同じ方針でqmd化。

### やったこと

1. **[09_DID.qmd](09_DID.qmd) を新規作成**。YAMLは第8回と同じ形。タイトルは現在のRmdのもの（「差分の差分(DID)法」。初公開時は「差の差(DID)法」だった）。First versionは2019-06-14（`docs/09_DID.html`が最初に追加されたコミット5eac414の日付。当時のhtml内の日付は前日の2019-06-13で、レンダリングした日とpushした日がずれていたと思われる。他の回と同じく、公開＝コミットの日付を採用）。図のサイズは元と同じ高さ4・幅6。
2. `%>%`→`|>`（22箇所）。
3. 明らかな誤字の修正: 「適正試験」→「適性試験」（3箇所）、「うまくいかなない」→「うまくいかない」、「能力が1~100まで均等に分布」→「0~100」（コードは`runif(n, 0, 100)`）、「`fixest`関数を用いた推定も可能」→「`{fixest}`パッケージの`feols()`を用いた推定も可能」、「Introuction」→「Introduction」。
4. **ユーザーの指示で、第8回と同じく`feols()`をメイン、`lm_robust()`を参考扱いに組み替え**（表は第4〜8回と同じく`{modelsummary}`に。`stargazer`・`texreg`を外した）。
   - 「lmを用いた推定」→「fixestを用いた推定」: (1)式のpooledと(2)式のFDを`feols(..., vcov = "iid")`で推定（lmと同じ結果）。続けて個体FE・two-way FEを`feols(..., vcov = ~ ID)`で推定（元のfixestの節を移動）。本文の「DID推定値」が(1)式では`treated × year`、(2)式では`treated`の係数であることを明記。
   - 「（参考）lm_robustを用いた推定」: 元のlm_robustの3モデル。**個体FEを含むモデルのクラスタSEがlm_robust（stata）3.443、feols 2.435と√2倍違う**ことを説明（T=2で個体FEが1万個＝サンプル2万の半分あり、固定効果の数を補正に含める方式だとSEが約√2倍に膨らむ。feolsは入れ子のFEを補正に含めないので、FD推定（2.419）とほぼ同じ。Stataでも`xtreg, fe`や`reghdfe`はfeolsと同じ方式）。
5. 本講義の目的の「`lm_robust()`を用いた…」→「`feols()`を用いた…」。
6. **第8回の記述も修正**: 小標本補正の節の「Stataと同じ計算方法」を「`lm_robust()`（stata）や、Stataでダミー変数を入れて回帰した場合（`reg`や`areg`）と同じ」に（Stataの`xtreg, fe`や`reghdfe`はfeolsと同じ方式なので、「Stataは含める」は不正確だった）。「実用上の違いは小さい」→「今回のデータでは違いは小さいが、個体が多く期間が短いデータでは大きくなることがある（次回の差の差法で例を見る）」。Pythonのおまけの該当箇所も同様に修正。08_Fixed_Effects.htmlを再レンダリング。

### 確認したこと（提案事項の根拠）

- 参考文献: 矢内の講義ノートの新URLは`https://yukiyanai.github.io/econometrics2/difference-in-differences.html`（Topic 6 差分の差分法）。Mixtapeの旧リンクは404、The Remixでは`https://mixtape.scunning.com/09-difference_in_differences`（第9章 Difference-in-Differences Fundamentals）。
- 第8回の「差の差法」（3箇所）を、第9回の表記に合わせて「差分の差分法」に統一。

## 2026-11-03: 09_DID.qmdに追加の修正（提案1〜8をすべて反映）

1. **データ生成を簡潔に**（第5〜7回と同じ方針）: `tibble(ID, ability = runif()) |> mutate(score = ..., treated = if_else(score >= 180, 1, 0))`で個体ごとの変数を先に作り、1年目・2年目は`mutate(year, training, income)`の1回ずつ（2年目は`training = treated`）、`bind_rows()`で`df_panel`に。処置群の割合は10.8%。元のコード（`left_join()`と`replace()`による処置群ダミー作成まで）は、`eval: false`・`code-fold: true`の「他のデータ作成方法」として残した。乱数の使われ方が変わったので、推定値は変化（DID 503.117→501.917、個体FEのクラスタSE: lm_robust 3.400・feols 2.404・FD 2.407）。
   - `training`（処置ダミー）と`treated`（処置群ダミー）の違いの説明を、データ生成の直後に移した。
2. 不要な部分を削除: `mutate_at()`・`funs()`のコメントアウトのコード、HTMLコメント2つ（`pacman::p_load(lmtest)`、`summarise_each`に関するMEMO）。Posit Cloudに関するコメントは、前回の組み替えですでに削除済みだった。
3. **「## 平行トレンドの仮定」を追加**: 仮定の内容、図の破線（反実仮想）との対応（$Y^{A'} = Y^B + (Y^C - Y^D)$なので$\hat\beta = Y^A - Y^{A'}$）、仮定が崩れる例、水準の違いは問題ないこと、データから直接確かめられずプレトレンドを確認することが多いこと。本講義の目的にも1項目追加。
4. **図に反実仮想の破線と点A'を追加**: `df_counterfactual`（点Bから対照群と同じだけ伸ばす）を`geom_line(linetype = "dashed")`・白抜きの`geom_point(shape = 1)`・`geom_text()`で描画。凡例に破線や文字「a」が重なって表示されたので、文字と反実仮想の層は`show.legend = FALSE`にした。
5. **4つの平均値からDID推定値を計算**: `y_A`〜`y_D`を`filter() |> pull()`で取り出し、`DID_mean <- (y_A - y_B) - (y_C - y_D)`。回帰の節の「概ね500近傍」は、インラインのRコードで推定値（501.917）を埋め込み、4つの平均値から計算した値と一致すると書いた。あわせて、`treated:year`は`training`と同じなので`DID_fe3`は`income ~ training | ID + year`と同じであることを追記。
6. **「## （参考）処置の時期が個体によって異なる場合のDID」を追加**: staggered DIDでtwo-way FEの推定値が処置効果の適切な平均にならない（符号が逆になることもある）こと、その理由、Callaway and Sant'Anna (2021)・Sun and Abraham (2021)・de Chaisemartin and D'Haultfœuille (2020)、`{did}`と`fixest::sunab()`（コードは載せていない）。
7. **参考文献を刷新**（第5〜8回と同じ書式）: 安藤の講義資料、矢内「計量経済学応用」の「Topic 6 差分の差分法」、The Effect第18章、The Remix「Difference-in-Differences Fundamentals」（`09-difference_in_differences`）と「Complex Diff-in-Diff Designs」（`10-Complex_Diff_in_Diff`）、fixest公式サイト。リンクはすべて200を確認。
8. **「（おまけ）Pythonで同様の作業を行う場合」を追加**: NumPyによるデータ生成、`groupby()`による4つの平均値とDID、pyfixest（pooledと`| ID + year`、`vcov={"CRV1": "ID"}`）、linearmodels `PanelOLS`（`training + EntityEffects + TimeEffects`）。
   - **linearmodelsのハマりどころ**: 既定では、個体と時間の2つの固定効果があると固定効果の数を補正に含める（`auto_df`は、入れ子の固定効果が1つだけのときしか補正から外さない）ため、SEが約3.46とlm_robustと同じく膨らむ。`count_effects=False`だけでは変わらず、`auto_df=False, count_effects=False`の両方を指定すると約2.44となり、pyfixest（2.444）やRのfeolsとほぼ一致（linearmodels 7.1、pyfixest 0.60.0）。本文でその旨を説明。
   - Python側の結果: DID 496.961、pooledのSE 12.691。掲載したコードを一時的なvenvで実行して確認し、venvは削除済み。

## 2026-11-11: 課題（`kadai/`）の作成

これまでの課題1（自分で選んだデータでデータ整理・可視化・回帰分析）と課題2（TitanicSurvival/HousePricesの予測）を、一つの課題にまとめた。qmd移行とは別の作業だが、経緯を残しておく。

### ファイル

| ファイル | 内容 | git |
|---|---|---|
| `kadai/data_science_kadai.qmd`/`.html` | 課題文（学生向け） | 管理する |
| `kadai/kadai_template.qmd`/`.html` | 学生が使うレポートの雛形（見出しとYAMLのみ） | 管理する |
| `kadai/model_answer.qmd`/`.html` | 模範解答例（教員用・非公開） | `.gitignore`で除外 |
| `kadai/ボツ/` | 没になった旧版一式 | `.gitignore`で除外 |

### 課題の構成（最終版）

- **課題A**: `{causaldata}`の`nsw_mixtape`のうち処置群（185人）と`cps_mixtape`（15,992人）を結合した観察データで、A1 データ可視化、A2 回帰分析、A3 マッチング法または傾向スコア法、A4 機械学習による予測（train/test 7:3、3モデル以上、テストRMSE、変数重要度と因果効果の違いの考察）。実験データ（NSWの対照群）は使わない。
- **課題B**: 旧課題1と同じ内容（X・Y・Z、手順1〜5、時系列データ禁止・1人当たりにする等の注意点）。データの候補にSSDSEを追加し、レポート調で書くことが望ましい旨を追記。
- 共通: 生成AIの利用は禁止せず、レポート末尾の「生成AI利用申告」を必須に（申告した利用は減点しない、申告がなければ減点）。提出は課題A・Bをまとめたhtml 1つ＋課題Bのデータ。採点基準は旧課題のS/A/B/Cの文言に、「判断の質を重視」を追加。

### 没になった案（`kadai/ボツ/`）

最初の版は「パートA（NSWの実験データをベンチマークにした観察データの分析）＋パートB（生成AIが書いた、という設定の誤りを含むコードの検証）＋パートC（自分のデータ、任意・分析計画書の中間提出つき）」だった。ユーザーの判断で、パートBと分析計画書は不採用、実験データは使わない構成に変更。パートBのコード（`ai_generated_analysis.R`）には、NSW対照群の混入、処置後変数`u78`のコントロール（bad control）、`u78`による予測のリーケージ、学習データでの精度評価、変数重要度の因果的な解釈などを仕込んでいた。

### 模範解答の参照値（R 4.5.2）

| 推定 | treatの係数 | SE |
|---|--:|--:|
| 単回帰 | −8,498 | 582 |
| 重回帰（属性のみ） | −3,437 | 612 |
| 重回帰（属性＋訓練前所得） | 1,137 | 628 |
| 共変量マッチング（マハラノビス、復元、ATT） | 1,495 | 854 |
| 傾向スコアマッチング（glm、復元、ATT、seed 1） | 2,117 | 878 |
| IPW（ATT、`lm_weightit()`） | 1,503 | 727 |
| （参考）実験データ | 1,794 | 671 |

- A4（seed 2026）: テストRMSEはOLS 6,932、OLS（特徴量追加）6,933、ラッソ 6,931、RF 6,958。RFの学習データでのRMSEは5,487。`treat`の変数重要度は低い（処置群は全体の約1.1%）。
- 共通サポートが狭い: マッチングで選ばれるCPSは111〜117人、IPWの対照群の有効サンプルサイズは約144人。

### わかったこと・ハマりどころ

- **IPWの重みのトリミング**: `WeightIt::trim(w, at = 0.99)`で上位1%を切り詰めると、推定値が約150ドルまで落ちる。処置群（全体の約1%、重みはすべて1）が99パーセンタイルにかかり、対照群の重みが一律に切り詰められるため。学生が同じことをして「効果なし」と書く可能性があるので、採点時に注意。
- **日本語のグラフ**: 第3回以降と同じく、`dev = "ragg_png"`を指定しないと模範解答のグラフの日本語が□になった。雛形には、文字化けした場合に外すコメントアウトの行として入れた（`{ragg}`が入っていない学生の環境でエラーにならないように）。
- 模範解答は講義の規約に合わせた: 列名は英語にして表示だけ`kable(col.names = ...)`で日本語、`|>`と`<-`、表は`{modelsummary}`、回帰は`feols()`、IPWは第5回と同じ`lm_weightit()`（傾向スコアの推定を考慮した標準誤差）。3つのqmdとも`link-external-filter`を指定。
- Mixtapeの参考文献は第5・9回と同じ書式（The Remix＝Mixtape（2021年）の第2版）。初版のウェブ版は`https://mixtape-1ed.netlify.app/`に移っている。
- 検証のため、このマシンに`{causaldata}`・`{glmnet}`・`{randomForest}`をCRANからインストールした。

## 2026-12-01: 10_OLS_logistic.Rmd → 10_OLS_logistic.qmd

第10回「機械学習１：線形回帰・ロジスティック回帰」を、第1〜9回と同じ方針でqmd化。

### やったこと

1. **[10_OLS_logistic.qmd](10_OLS_logistic.qmd) を新規作成**。YAMLは第9回と同じ形。ただし目次の深さは元のRmdと同じ3（`toc-depth: 3`。第10回は「####」「#####」の小見出しが多い）、図のサイズは元と同じくsetupチャンクの`fig.height = 2.5, fig.width = 3`。First versionは2019-06-14（`docs/10_OLS_logistic.html`が最初に追加されたコミット5eac414。第9回と同じコミットで、当時のhtml内の日付も2019-06-14）。`latex_engine`・`classoption`などPDF用の設定は削除。
2. `%>%`→`|>`、代入の`=`→`<-`（関数の引数の`=`はそのまま）、`{-}`→`{.unnumbered}`。
3. **最初の図の`theme_set()`を修正**: 元は`ggplot() + ... + theme_set(theme_gray(base_size = 9, base_family = "HiraginoSans-W3"))`と、ggplotの式の中に`theme_set()`を足していた。`theme_set()`は「それまでのテーマ」を返すので、その図には意図しないテーマが足される。`theme_set(theme_gray(base_size = 9))`を図の前に独立した文として実行する形に（日本語は`ragg_png`で表示できるので`base_family`は不要）。
4. 明らかな誤りの修正:
   - 最小二乗推定量の式: $\hat\beta_0 = \bar y - \beta_1 \bar x$ → $\hat\beta_1$、$\bar{y_i}$ → $\bar y$。`align`→`aligned`（コイン投げの尤度の式も）。
   - FPRの式: $FP/(FN + TN)$ → $FP/(FP + TN)$。分子の説明「Positiveを外したもの」→「Positiveと誤って予測したもの」（TPRは「Positiveと正しく予測したもの」）。2本の式を`aligned`でそろえた。
   - `predict()`の既定の出力「オッズ比$\log(p/(1-p))$」→「対数オッズ」。$x_{ip}$→$x_{im}$（他の式と記号をそろえた）。
   - 「ニュートン法と呼ばれるという方法」→「と呼ばれる方法」。
   - `head(TitanicSurvival)`の出力が2回表示されていた（`echo=F`の同じチャンクが重複）ので、重複を削除。

### 確認したこと（提案事項の根拠）

- **`{MLmetrics}`の`Precision()`・`Recall()`・`Sensitivity()`・`Specificity()`は、`positive`を指定しないと因子の最初の水準（`"no"`＝死亡）をPositiveとして扱う**。そのため、本文の適合率0.764・再現率0.843、閾値を変えた例、Precision-Recall曲線は、いずれも「死亡（no）」をPositiveとした値になっている。一方、`PRAUC()`・`AUC()`は`"yes"`（生存）の確率`p_pred`で計算しているので、PR曲線の図とPR-AUCの値がかみ合っていない。
- **`R2_Score()`の引数の順序が逆**: `R2_Score(y_pred, y_true)`の順だが、本文は`R2_Score(y_test, y_pred)`（0.513）。順序で値が変わることを確認（`MSE`・`RMSE`・`MAE`・`Accuracy`は対称なので順序の影響なし）。
- `{MLmetrics}`はこのマシンに入っていなかったのでCRANからインストールした（1.1.3、2024-04-13公開、依存の`ROCR`・`gplots`も）。CRANには現存。
- `docs/10_OLS_logisticのコピー.html`という古いコピーがgitで管理されている（コミット23eed0e「12 updated」で追加）。

## 2026-12-01: 10_OLS_logistic.qmdに追加の修正（提案1〜12をすべて反映）

1. **Positiveのクラスを「生存（yes）」に統一**: `Precision()`・`Recall()`・`Sensitivity()`・`Specificity()`に`positive = "yes"`を指定（PR曲線・ROC曲線のループも）。混同行列の前に「生存をPositive、死亡をNegativeとする」と明記し、`table()`は行が実測値・列が予測値で、`no`が先に並ぶため図と並び順が逆であることを説明。`{MLmetrics}`が既定では最初の水準をPositiveとすることも本文に注記。「いずれの指標も7~8割程度」は、インラインのRコードで正解率0.77・適合率0.78・再現率0.68を埋め込む文に変更。閾値0.7（Precision 0.94・Recall 0.48）と0.05（0.46・1）の結果の読み方を一文追加。PR曲線もyes基準になり、PR-AUC（0.836）と整合した。
2. `R2_Score(y_test, y_pred)`→`R2_Score(y_pred, y_test)`（0.513→正しい値0.611）。`MAE()`も`(y_pred, y_test)`の順にそろえた。$R^2$の式の$\hat y$→$\hat y_i$。
3. `stargazer`→`{modelsummary}`（`lm`・`glm`とも`stars = TRUE, gof_omit = "AIC|BIC|Log.Lik|RMSE"`）。`p_load()`も2箇所とも変更。
4. `sample_frac(size = 0.8)`→`slice_sample(prop = 0.8)`（2箇所）。分割が変わり、テストRMSE 15036→14998、混同行列は97・18・30・65（元は97・18・30・64）。
5. `ifelse()`→`if_else()`（すべて）。
6. HTMLコメント2つ（ニュートン法の検算コード、オッズ比のコード）を削除。
7. **「（参考）オッズ比による係数の解釈」を追加**: 係数は対数オッズの変化、`exp(coef(clf))`がオッズ比。`sexmale`のオッズ比0.08、`age`は0.969（1歳ごとに約3.1%低下）をインラインで埋め込み。
8. **ニュートン法の説明を整理**: 日本語混じりの更新式を、勾配降下法$\hat\theta_{t+1} = \hat\theta_t - \eta\,\mathcal{L}'(\hat\theta_t)$（学習率$\eta$）に。ニュートン法は2次の導関数も使い、$\eta$の代わりに$1/\mathcal{L}''$を使っていると見なせることを追記。`glm()`の推定方法を「IRLS（ロジスティック回帰ではニュートン法と同じ計算）」に。
9. 細かい修正: HousePricesのデータの説明（1987年7〜9月、カナダ・ウィンザー市、546件）、`price`は「（カナダドル）」、RMSEの「約1.5万の誤差」→「約1.5万カナダドル」。**変数の説明の誤り**も修正: `prefer`「都市の近くに立地」→「市内の人気のある地区に立地」（AERのヘルプ: preferred neighborhood of the city）、`fullbase`「地下室があるか」→「内装が仕上げられた地下室があるか」（full finished basement）。訓練誤差の説明を「真の誤差よりも小さめになりやすい（楽観的）」に。最後の`arrange(desc(p_pred))`に、ROC-AUCの解釈（ランダムに選んだ生存者と死亡者の予測確率の大小）とあわせて説明を追加。
10. 参考文献: ISLR（第2版、2021年、Rのコード、PDF無料。第3章・第4章が対応。Python版（2023年）と第1版の日本語訳『Rによる統計的学習入門』にも言及）を追加し、Katagiri (2020)を第5〜9回と同じ書式に。
11. **「（おまけ）Pythonで同様の作業を行う場合」を追加**: scikit-learn。データはRdatasetsのCSV（`AER/HousePrices.csv`、`carData/TitanicSurvival.csv`）、`pd.get_dummies(drop_first=True)`、`train_test_split(train_size=0.8, random_state=0)`、`LinearRegression`、`LogisticRegression(C=np.inf, max_iter=1000)`、評価指標の関数。scikit-learnの評価指標は(実測値, 予測値)の順でMLmetricsと逆であること、`average_precision_score()`はAPの式でMLmetricsの`PRAUC()`（ROCRの台形近似）と値が異なること、係数の標準誤差が欲しければstatsmodelsの`smf.logit()`を注記。
    - **ハマりどころ**: scikit-learn 1.8以降、`LogisticRegression(penalty=None)`は非推奨の警告（1.10で削除予定）。正則化なしは`C=np.inf`で指定する（係数は`penalty=None`と同一を確認）。
    - Python側の結果（scikit-learn 1.9.1）: 線形回帰のテストRMSE 15651、R² 0.609。ロジスティック回帰の正解率0.767、適合率0.671、再現率0.714、AP 0.756、ROC-AUC 0.832。掲載したコードを一時的なvenvで実行して確認し、venvは削除済み。
12. `docs/10_OLS_logisticのコピー.html`（2019年ごろの古いコピー。コミット23eed0eで追加）を`git rm`で削除（index.htmlなどからのリンクはないことを確認）。

## 2026-12-02: 作業の決まりごとをCLAUDE.mdにまとめた

リモートで操作しているこのMacにアクセスできなくなっても、別のPCで作業を続けられるように、Claude Codeの「メモリ」（このMacの`~/.claude`にあり、同期されない）に入っていた作業の決まりごとを、リポジトリ直下の[CLAUDE.md](CLAUDE.md)にまとめた。CLAUDE.mdはClaude Codeがどのパソコンでも会話の最初に自動で読み込み、Dropboxで同期される。

- 内容: プロジェクトの概要、qmd移行の手順と残りの回、追加の修正は番号つきで提案すること、講義の表記の規約、Pythonのおまけの作り方、レンダリング後のリンクの貼り方（リモートのときはDropboxのウェブ版のリンク）、commitに含めないファイル、pushの手順（GitHubアカウントの切り替え）、課題のメモ、Opusが向く作業では提案すること。
- 公開リポジトリなので（GitHubのアカウント名などを含むため）、CLAUDE.mdは`.gitignore`に追加してgitの管理から外した（Dropboxでのみ共有）。
- 新しい決まりごとはCLAUDE.mdに追記する、とCLAUDE.md自体に明記した。メモリには、このMacだけの事情（GitHubの認証の経緯）と、CLAUDE.mdを参照する旨だけを残した。

## 2026-12-09: 11_Ridge_LassoをQuarto(qmd)に移行

`11_Ridge_Lasso.Rmd`は残し、`11_Ridge_Lasso.qmd`を新規作成（未commit）。

- YAML: 第10回の`.qmd`をコピーし、`toc-depth: 2`（元のRmdに合わせる）。図のサイズは元のRmdの`fig_height: 4`・`fig_width: 6`をsetupチャンクの`opts_chunk`で指定。日本語の図があるので`dev = "ragg_png"`。
- First version: 2019-06-21（`docs/11_Ridge_Lasso.html`の最初のコミット089d54f、当時のhtml内の日付も2019-06-21）。
- 表記の統一: `%>%`→`|>`、`sample_frac(size = 0.5)`→`slice_sample(prop = 0.5)`（同じseedで分割は元と同じになり、数値は元のhtmlと一致: OLS 9次のテストRMSE 0.596、リッジ 0.117、lasso 0.120）、`gather()`→`pivot_longer()`、`geom_line(size = )`→`linewidth`。インラインの数値は`sprintf("%.3f", ...)`に（`round()`では0.120が0.12と表示されるため）。
- 本文の「テストデータの誤差は次数が5以上になると増加」を、インラインのRコードで「次数が5のときに最小となり、それより次数が高くなると増加」に（実際には3→4でも少し増えている）。
- 6つの多項式回帰を並べた図は、元はデータ生成のチャンクに付いていた`fig.width=8`が効いておらず6インチ幅で窮屈だったので、図のチャンクに`fig.width=8`を移した。
- `<center><img ... width = 60%></center>`→`![](...){width=60% fig-align="center"}`。
- 誤字: 「スパ―ス」（全角ダッシュ）→「スパース」、「誤差（RMSE)」の括弧、「（$\hat{y}$は予測値）」→`$\hat{y}_i$`、「誤差二乗和が等しい点」→「残差二乗和が等しい点」など。
- 参考文献を第5〜10回の書式に: ISLR（第2版、第5章・第6章）、ESL（第2版、3.4節・7.10節、日本語訳にも言及）、Hastie, Tibshirani and Wainwright (2015) *Statistical Learning with Sparsity*（PDF無料）を追加、川野ほか（2018）、岩波データサイエンスVol.5。リンクはすべて200を確認。
- **「（おまけ）Pythonで同様の作業を行う場合」を追加**: scikit-learn。データはNumPyで生成（`default_rng(11111)`、Rとは値が異なる）、`train_test_split(train_size=0.5, random_state=0)`、`make_pipeline(StandardScaler(), ...)`で標準化（scikit-learnは自動で標準化しない）、`Ridge`・`RidgeCV`（初期設定でLOOCV）・`LassoCV(cv=LeaveOneOut())`・`ElasticNetCV(l1_ratio=0.35, cv=10)`。scikit-learnの`alpha`がglmnetの`lambda`、`l1_ratio`がglmnetの`alpha`にあたることを注記。
    - **ハマりどころ**: `LassoCV`の候補に`exp(-20)`のような極端に小さいλを入れると`ConvergenceWarning`が大量に出る。自動の候補（`eps=1e-3`）にすると警告は出ない。
    - Python側の結果（scikit-learn 1.9.1）: テストRMSEはOLS 0.138、Ridge 0.133、Lasso 0.135、Elastic Net 0.146（この分割ではOLSの過学習は小さい）。掲載したコードを一時的なvenvで実行して確認し、venvは削除済み。

## 2026-12-09: 11_Ridge_Lasso.qmdに追加の修正（提案1〜11をすべて反映）

1. エラスティックネットの式を`{glmnet}`の実際の誤差関数（$\frac{1}{2n}$RSS $+\lambda\sum(\alpha|\beta_j| + \frac{1-\alpha}{2}\beta_j^2)$）に修正。$\alpha=1$でlasso、$\alpha=0$でリッジ回帰であること、本文のリッジ・lassoの式とは$\lambda$の尺度が異なる（交差検証で選ぶ限り気にしなくてよい）ことを注記。
2. HTMLコメント3つ（p1〜p9の図のコード（knitrでは実行されていた）、「正則化」の旧文、L2ノルムのコード）を削除。
3. 次数ごとの誤差の計算を`for`＋`if(p == 1) ... rbind()`から`map(1:9, \(p) {...}) |> list_rbind()`に。結果の表（`result`）も表示。数値は不変。
4. ハイパーパラメータの定義の重複（リッジ回帰の節と交差検証の節）を、交差検証の節では「前節で述べたように」とまとめた。
5. 標準化と中心化の説明を修正（中心化＝平均を引く、標準化＝中心化して標準偏差で割る）。
6. `gridExtra`をやめて`patchwork::wrap_plots(plots, ncol = 3)`に統一。途中の重複した`p_load(patchwork)`も削除。
7. 最小二乗推定量の記号を$\hat\beta^{LS}$に統一（図の記号に合わせた）。
8. lassoの節の`str_c("train_error: ", ...) |> print()`（0.09と表示されていた）を、リッジ回帰と同じ`round(3)`の形に。本文も学習用・テスト用の両方の誤差を示す文に。
9. エラスティックネットの結果（テストRMSE 0.120）をインラインで示し、リッジ回帰（0.117）・lasso（0.120）・OLS（0.596）と比較する一文を追加。`lambda`と`nfolds`を指定していないので自動の候補と10分割交差検証であることも注記。
10. 「（参考）解のパス」を追加: `glmnet()`を`lambda`なしで推定し、リッジ回帰とlassoの`plot(..., xvar = "lambda")`を左右に並べた図。
    - **ハマりどころ**: このMacの`{glmnet}` 5.2では、`xvar = "lambda"`の横軸は$-\log(\lambda)$（左ほどλが大きい）。古いバージョンでは$\log(\lambda)$で左右が逆になるので、本文に注記した。`label = TRUE`の番号は図の端で読めなかったので外した。
11. `docs/11_Ridge_Lassoのコピー.html`（コミット23eed0eで追加された古いコピー。リンク元なし）を`git rm`。

## 2026-12-09: 11_Ridge_Lasso.qmdのリッジ回帰・lassoの図をRで描いた図に差し替え

元の画像（`11_Lasso_Ridge.assets/1552139531142.png`・`1552139547841.png`、手描きの「3Dの放物面・最小二乗法・制約領域」の3枚組）を、Rで実際に計算して描いた図に差し替えた（ユーザーの選択: 案1＋案3）。交差検証の画像（`1552223371123.png`）はそのまま。

- データ: 説明変数2つ（`x1`、`x2 = 0.5*x1 + 誤差`、`y = 0.5*x1 + 1.2*x2 + 誤差`、n = 100、xは標準化・yは中心化）。**`withr::with_seed(2019, ...)`で作るので、後のチャンクの乱数の状態は変わらない**（本文の数値はすべて変更前と同じことを確認）。最小二乗推定量は(0.56, 1.27)。
- 制約付きの解は、円周・ひし形の辺の上の点を細かく（10万点・各辺2.5万点）調べて残差二乗和が最小の点を採用（最小二乗推定量が領域内ならそれが解）。等高線は、一番外側が解を通るように値を決めた。関数`plot_constraint()`をリッジ回帰の節で定義し、lassoの節でも使う。コードは`code-fold: true`（「図を描くコード」）。
- 案1: リッジ回帰の節に「最小二乗法｜リッジ回帰」、lassoの節に「最小二乗法｜lasso」の2枚組（どちらも半径・頂点0.6。lassoは角(0, 0.6)で接する）。左の3Dの放物面の図は省き、本文で「お椀の形を真上から見た等高線」と説明。本文の「左図・中央図・右図」の参照を書き換え、円の半径が$\sqrt{R}$であること、λが大きいことはRが小さいことに対応することを追記。
- 案3: 制約の強さを3通り（半径・頂点1.6、0.9、0.4）に変えた3枚組をリッジ回帰とlassoのそれぞれに追加。リッジ回帰では1.6のとき最小二乗推定量が円の中にあり同じ推定値になること、lassoでは1.6・0.9では辺で接して$\hat\beta_1$ = 0.45・0.10（インライン）、0.4では角で接して0になることを説明。lassoで角解になるのは頂点0.7以下。
- **ハマりどころ**: plotmathの`hat(beta)^{LS}`はraggで帽子記号がずれて表示されたので、点のラベルは日本語（「最小二乗推定量」など）の`annotate("label", fill = "white", linewidth = 0)`にした（等高線と重なっても読めるように白背景）。

## 2026-12-09: 11_Ridge_Lasso.qmdの交差検証の図の説明を修正し、ラベルつきの図を追加

- **誤りの修正**: `plot(ridge_cv)`の説明が「左側の破線＝MSEが最小のλ、右側の破線＝1標準誤差ルールのλ」となっていたが、`{glmnet}` 5.2では横軸が$-\log(\lambda)$（左ほどλが大きい）なので、実際は`lambda.1se`が左、`lambda.min`が右で逆だった（解のパスの図と同じハマりどころ）。説明を`lambda.min`・`lambda.1se`の名前で書き、横軸が$-\log(\lambda)$であること・古いバージョンでは左右が逆になることを注記。赤い点・灰色のひげの意味も追記。
- **図の追加**: `cv.glmnet()`の結果（`lambda`、`cvm`、`cvlo`・`cvup`、`lambda.min`・`lambda.1se`）から、横軸$\log(\lambda)$（右ほどλが大きい）で描き直す関数`plot_cv()`をリッジ回帰の節で定義（`code-fold: true`、「図を描くコード」）。2本の破線に「lambda.min（MSEが最小）」「lambda.1se（1標準誤差ルール）」のラベル、「最小のMSE＋その標準誤差」の点線を描く。lassoの節でも`plot_cv(lasso_cv)`を追加。元の`plot()`の図はそのまま残した（学生が手元で使う標準の方法なので）。
- ラベルの位置: 右端に近い線（リッジ回帰の`lambda.1se`）のラベルは図の外にはみ出したので、線の左側に1段下げて置くようにした。
- 使わなくなった`11_Lasso_Ridge.assets/`のリッジ回帰・lassoの画像は、元のRmdが使っているので残す（ユーザー確認済み）。
- 追加の修正（提案1・2）:
  1. リッジ回帰の`cv.glmnet()`のλの候補を`seq(0.000001, 0.001, length.out = 200)`（λで等間隔。対数軸では右端に密集）から`seq(-14, -7, 0.1) |> exp()`（対数で等間隔、ほぼ同じ範囲）に変更。`lambda.min`はほぼ同じ（log λ ≈ -11.1）で、係数の推定値が少し変わり、テストRMSEは0.117→0.116（本文はインラインなので自動で更新。エラスティックネットの節の比較の文も同様）。
  2. `plot()`の図の上の数字（0でない係数の数）の説明を追加（リッジ回帰ではすべて9、lassoではλが大きくなるにつれて減る）。

## 2026-12-09: 11_Ridge_Lasso.qmdの図の解像度と表示サイズを上げた

- ユーザーの要望（図の解像度が低い、もう少し大きく）により、隠しのsetupチャンクに`knitr::opts_chunk$set(dpi = 120, fig.retina = 2)`を追加。
- 仕組み: `fig.retina = 2`で画像は2倍の解像度（dpi 240相当）で作られ、`<img width="...">`で表示の幅は`fig.width × dpi`ピクセルになる（Quartoのknitrでも有効なことを確認）。dpiを96（既定）→120にしたので、どの図も文字を含めて1.25倍の大きさで表示される（例: 6×4インチの図は576px→720px、画像は1440×960px）。幅の広い図（9インチ）は本文の幅（1440pxの画面で808px）に合わせて縮小される。
- htmlのサイズは約2.2MB→3.5MB。

## 2026-12-09: 11_Ridge_Lasso.qmdの参考文献に追加

- ISLRの項のPython版（ISLP）にSpringerのページへのリンクと、演習用のPythonパッケージISLP（https://intro-stat-learning.github.io/ISLP/）へのリンクを追加。
- `{glmnet}`の公式の解説「An Introduction to `glmnet`」（Hastie, Qian and Tay、https://glmnet.stanford.edu/articles/glmnet.html）を追加。
- 既存のリンク7本はすべて有効なことを確認（朝倉書店は新しいURLへ転送される）。

## 2026-12-09: 11_Ridge_Lasso.qmdの参考文献の入れ替え

- 岩波データサイエンス Vol.5（2017年、ムック）を外し、鈴木讓（2020）『スパース推定100問 with R』（共立出版、https://www.kyoritsu-pub.co.jp/book/b10003282.html）に入れ替え（ユーザーの選択）。Python版（2021年、https://www.kyoritsu-pub.co.jp/book/b10003298.html）にも言及。川野ほか（2018）は日本語の定番書として残した。

## 2026-12-10: lassoの表記を小文字にそろえた

- ユーザーの判断: 英語の定番の文献（Tibshirani 1996、ISLR、ESL、glmnetの解説）に合わせて「lasso」は小文字のまま（「Lasso」にはしない）。CLAUDE.mdの表記の規約に追記。
- `docs/index.html`の第11回のリンクの文字「機械学習２：リッジ回帰・Lasso」→「機械学習２：リッジ回帰・lasso」（ほかの回と同じ全角数字・「・」の書き方は保った）。
- 11_Ridge_Lasso.qmdの本文には大文字の「Lasso」は残っていなかった。残っているのは英語の書名、Pythonの`Lasso`・`LassoCV`、表の列名・凡例のラベル（`OLS`・`Ridge`・`Lasso`）で、これらはそのまま。
- 第12回のRmdの「LASSO」（761行目）は、qmdに移行するときに小文字にする。
