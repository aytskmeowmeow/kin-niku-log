# ADR の運用の導入 — impl.md

- design.md: `docs/adr-management/design.md`
- ルート: 運用ルート(acceptance.md なし。メインが直接実装する)

## 実装状況

| # | 項目 | 状態 |
|---|---|---|
| 1 | `docs/adr/README.md`(運用ルールの概要とテンプレート) | 未着手 |
| 2 | さかのぼった ADR(active 36 件・archive 1 件)と 2 つの索引 | 未着手 |
| 3 | 外部の設定の確認手順の運用文書 | 未着手 |
| 4 | kn-task-docs に ADR の運用の詳細を足す | 未着手 |
| 5 | kn-dev-workflow・kn-code-review・エージェント定義・kn-sandbox.sh・CLAUDE.md への反映 | 未着手 |
| 6 | 恒久的な文書・コードのコメントの参照を ADR の ID に置き換える | 未着手 |
| 7 | 検証・レビュー・コミット・理解度チェック・PR | 未着手 |

## 構成

### 新しく作るもの

| パス | 役割 |
|---|---|
| `docs/adr/README.md` | 運用ルールの概要(何を ADR にするか・置き場所・番号と参照・無効にするとき・テスト)と ADR のテンプレート。**テンプレートの元はここだけ**(kn-task-docs はここを示す)。詳細は kn-task-docs を示す(D6) |
| `docs/adr/active/README.md` | 有効な ADR の索引。`| ID | タイトル | 出典 |` の表で、ID の列からファイルへリンクする。テストの状態は ADR の本文だけに書く(索引に持つと、テストを作ったときに索引だけ古くなる) |
| `docs/adr/active/<4 桁>-<slug>.md` | 有効な ADR(36 件) |
| `docs/adr/archive/README.md` | 無効になった ADR の索引。`| ID | タイトル | 状態(置き換え先・日付) |` の表 |
| `docs/adr/archive/0024-<slug>.md` | #24 D7(手でのロールバックだけ)。ADR-0030 に置き換え済み |
| `docs/operations/external-settings.md` | 設定がリポジトリの外にある ADR(D8)の確認手順(D16 (3))。ADR は ID で示す(パスでリンクしない。D10)。既存の運用文書に手順があるものはその節を示し、手順の無いもの(Workers Free と Neon Free のプラン、Access を使っていないこと)はここに書く |

### さかのぼる ADR の番号の割り当て

design.md の「さかのぼる範囲」の表の順(issue の番号順、その中は D の番号順)に通し番号を振る。テスト欄の書き方は技術的判断の「テスト欄の書き方」のとおり。

| ID | 出典 | 内容 | テスト欄 | 置き場所 |
|---|---|---|---|---|
| 0001 | #20 D3 | Workers Free + Neon Free | なし(外部) | active |
| 0002 | #20 D4 | クロール対策をしない | 未作成 | active |
| 0003 | #20 D5 | Access を使わず、認証認可はアプリ側 | なし(外部) | active |
| 0004 | #20 D6 | 本番の Worker は DB につながない | 未作成 | active |
| 0005 | #20 D7 | Worker の構成(web は静的アセットだけ / api) | 未作成 | active |
| 0006 | #20 D8 | api は本番で `GET /health` だけを公開 | 未作成(一部)。既存: `/health` の 200(Smoke test api)。未作成: `/users` などを出さないこと | active |
| 0007 | #20 D9 | `/doc`・`/openapi.yaml` を本番に出さない | 既存(Check the api bundle has no dev-only code / Smoke test api) | active |
| 0008 | #20 D10・D20・D23 | CORS の許可オリジンとローカルのポート | 未作成(一部)。既存: 本番の許可オリジン(Smoke test api / Check the api bundle has no dev-only code の `localhost:3000`)。未作成: ローカルのポートの固定 | active |
| 0009 | #20 D15 | プレビュー URL を無効にする | 未作成 | active |
| 0010 | #20 D16・D17 | `@cloudflare/vite-plugin` の beta を固定 | 未作成 | active |
| 0011 | #23 D1・D2、#24 D19、#32 D12 | CD 用トークンの種類と権限 | なし(外部) | active |
| 0012 | #23 D3 | トークンの有効期限 90 日・IP 制限なし | なし(外部) | active |
| 0013 | #23 D4 | ローカルはふだん `cf` からログアウト | なし(外部) | active |
| 0014 | #23 D5 | トークンの入れ替えの時期 | なし(外部) | active |
| 0015 | #23 D7 | Environment `production` とシークレット | 未作成(一部)。未作成: ジョブの `environment`。なし: Deployment branches(外部) | active |
| 0016 | #23 D8・D9・D11 | 期限のリマインド | 未作成(一部)。未作成: hook とワークフロー。なし: カレンダー(外部) | active |
| 0017 | #23 D10 | 運用 issue のタイトルとラベル | 未作成 | active |
| 0018 | #24 D1 | CD の起動条件 | 未作成 | active |
| 0019 | #24 D2 | 毎回両方をデプロイ | 未作成 | active |
| 0020 | #24 D3・D14 | api → web の順 | 未作成 | active |
| 0021 | #24 D4 | 1 回だけビルドして `--prebuilt` | 未作成 | active |
| 0022 | #24 D5・D21 | デプロイ前の確認 | 既存(Lint / Check types / Dry-run deploy api・web / Check the api bundle has no dev-only code) | active |
| 0023 | #24 D6・D14・D20 | デプロイ後の確認 | 既存(Smoke test api / Smoke test web) | active |
| 0024 | #24 D7 | 確認の失敗は通知だけ、手でロールバック | — | **archive**(置き換え済み(ADR-0030、2026-11-23)) |
| 0025 | #24 D8 | アプリのデプロイに人間の承認を挟まない | なし(外部) | active |
| 0026 | #24 D9 | PR ごとのプレビュー環境を作らない | 未作成 | active |
| 0027 | #24 D10・D15 | デプロイの順番待ち | 未作成 | active |
| 0028 | #24 D12 | main 以外からの実行はデプロイ前の確認まで | 未作成 | active |
| 0029 | #24 D18 | 何も上げずに終わった `cf deploy` は失敗 | 未作成 | active |
| 0030 | #32 D1 | 失敗した Worker だけ自動で戻す(置き換え元: ADR-0024) | 未作成 | active |
| 0031 | #32 D2・D18 | 戻すきっかけと、判断できないとき | 未作成 | active |
| 0032 | #32 D3・D16 | 戻したことの確かめ方と時間の上限 | 未作成 | active |
| 0033 | #32 D4 | 止められたら強制しない | 未作成 | active |
| 0034 | #32 D5・D7・D8・D9・D17 | 通知と運用 issue | 未作成 | active |
| 0035 | #32 D6・D15 | 確認を失敗扱いにする入力 | 未作成 | active |
| 0036 | #32 D11 | 戻し先を取れなければデプロイしない | 未作成 | active |
| 0037 | #32 D13 | `issues: write` は issue を作るジョブだけ | 未作成 | active |

### 変更するもの

| パス | 変更 |
|---|---|
| `.claude/skills/kn-task-docs/references/rules.md` | 「ADR」の節を足す(D6 の詳細): 何を ADR にするか(D1)、書く時点と誰が見るか(D14)、書式は `docs/adr/README.md` のテンプレートを示す(D11)、番号・参照・archive(D10。無効にするときは `docs/operations/external-settings.md` の該当行も同じコミットで直す)、粒度(D12)、テスト欄の書き方(D4・D7・D8・D14)、design.md との関係(D9)。「配置」に `docs/adr/` を足す。「未決事項 → 決定事項の移動」から ADR の節を示す。「design.md ↔ impl.md レビューの観点」に「design.md の前提の表が active の ADR と食い違っていないか」を足す(D14) |
| `.claude/skills/kn-task-docs/SKILL.md` | description と本文の要約に ADR を足す(トリガーに「ADR」を含める) |
| `.claude/skills/kn-dev-workflow/references/rules.md` | 「ADR を書く」段階を足す。通常のフローは 5. 検証の後・6. レビューの前、運用ルートは検証の後・レビューの前(D14。下の技術的判断)。0. 開始に「関連する active の ADR を読み、design.md の前提に ID で書く」を足す(D9)。4. の collect が拒むパスに `docs/adr/` を足す(D16 (1)) |
| `.claude/skills/kn-code-review/references/rules.md` | 「読むもの」に `docs/adr/active/README.md` と関連する ADR を足す。観点 1(外部仕様遵守)に「active の ADR に反していないか」「差分に ADR があれば、その決定が design.md の決定事項と一致しているか」を足す(D14) |
| `.claude/agents/kn-doc-reviewer.md` | 最初に読むものに `docs/adr/active/README.md` を足す(観点そのものは kn-task-docs 側で足す) |
| `.claude/agents/kn-code-reviewer.md` | 変えない。読むものは kn-code-review の rules.md に従う、と書いてあるので、rules.md の「読むもの」に足せば届く |
| `.claude/agents/kn-implementer.md` | 「仕様は design.md が正」を、「仕様は今のタスクの design.md と、関連する active の ADR。食い違ったら今のタスクの design.md が優先(ADR を覆す決定は design.md にある)」に直す。「やらないこと」に「`docs/adr/` を書き換えない」を足す(D9・D14・D16 (1)) |
| `.claude/scripts/kn-sandbox.sh` | `is_forbidden_path` に `docs/adr/` の下を足し、collect が拒んだときのメッセージの列挙にも「ADR」を足す。冒頭の説明コメントに同じ旨があれば合わせる(D16 (1)) |
| `CLAUDE.md` | 「文書の置き場所」に `docs/adr/`(仕様の正。運用は `docs/adr/README.md`)を 1 行足す(D16 (2)。要件 5 の概要・詳細の場所を示す入口) |
| 恒久的なファイルの参照(D15) | 下の一覧。コードはコメントの行だけを変える |

### D15 の置き換えの対象(design.md の一覧を、実装前の grep で補ったもの)

| パス | 箇所 |
|---|---|
| `.github/workflows/deploy.yml` | 3 行目(仕様の参照)、30 行目 `(D5)`・`(D4)`、98 行目 `(D3・D14)`、159・180・201・263・295・311 行目の `#24 D18`・`#32 D1` など |
| `.github/workflows/cf-token-expiry-reminder.yml` | 3 行目 |
| `scripts/cd/check-api-bundle.sh` | 2 行目 `(D5 の (3)・D21)` |
| `scripts/cd/smoke.sh` | 2 行目 `(D6・D14)` |
| `scripts/cd/current-deployment.sh` | 2 行目 |
| `scripts/cd/rollback.sh` | 2 行目、128 行目 `D15` |
| `scripts/cf-token-expiry.sh` | 6 行目 |
| `.claude/hooks/cf-token-expiry-reminder.sh` | 7 行目 |
| `docs/operations/deploy.md` | 4 行目(経緯の参照)、54 行目 `D20`、62 行目、131 行目(手順の出どころ) |
| `docs/operations/cloudflare-api-token.md` | 4 行目、「トークンの仕様」の表の出典の列(`D1`〜`D7`)、39 行目 `#24 の D8`、41 行目 `D11`、80 行目 `D8・D9・D11` |
| `docs/sample-users-crud.md` | 144 行目 |

置き換えない: 過去の事実として issue 番号を書いた箇所(「2026-11-23 に #24 の CD で確認」など)。design.md の決定への参照ではなく、GitHub の issue は残る。

## 技術的判断

- **ADR の本文は design.md と別に書き直す。** design.md の決定事項の行をそのまま写さない。ADR は design.md を読まずに分かるように書く(D9)ので、「U5=B」「推奨どおり」のような design.md の中でしか意味の無い語や、他の D への参照(`D14`)は、内容に置き換えるか ADR の ID にする。理由の欄の経緯の語(「ユーザーの補足」など)も落とし、理由の中身だけを書く
- **テスト欄の書き方。** 1 行目は次のどれかで始める: `既存` / `未作成` / `なし` / それらの組み合わせのときは、未作成を含めば `未作成(一部)`、含まなければ `既存(一部)`。そのあとに内訳(既存の確認の場所、未作成の部分、なしの理由)を書く。こうすると、後続の申し送りの `git grep -l "テスト: 未作成"` で、一部だけ未作成の ADR も拾える。「既存」はワークフローのファイルと step の名前で書く(行番号は書かない)。「なし」は「設定が <場所> にある」と書き、確認手順は `docs/operations/external-settings.md` にあると書く
- **「既存」とした CD の step の側にも ADR の ID を書く(D14)。** D15 の置き換えで、step やスクリプトのコメントを ADR の ID にする。そのとき、テスト欄で「既存」として挙げた step(Smoke test api など)とそのスクリプト(`smoke.sh`・`check-api-bundle.sh`)のコメントにも、守っている ADR の ID を書く。`git grep ADR-0007` で守っている箇所が見つかるようにする
- **外部の設定の確認手順は 1 つの運用文書にまとめる(D8・D16 (3))。** 既存の運用文書(`docs/operations/cloudflare-api-token.md` の「トークンの仕様」「初回の発行」「ローカルの認証情報」など)に手順があるものはその節を示し、手順の無いもの(Workers Free と Neon Free のプラン、Access を使っていないこと)だけをここに書く。ADR は ID で示す。ADR を無効にするときは、この文書の該当行も同じコミットで直す(kn-task-docs の手順に入れる)
- **collect が `docs/adr/` の下の変更を拒むようにする(D16 (1))。** ADR は仕様の正(D9)なので、実装エージェントが書き換えて取り込まれると、仕様の決定者(ユーザー)を経ずに仕様が変わる。拒んだときのメッセージの列挙にも足す
- **kn-implementer が従う仕様の優先順位。** 今のタスクの design.md と active の ADR が食い違うのは、そのタスクで ADR を覆す決定をしたとき(D9 の「決まるまでの議論と経緯は design.md」)。なので今のタスクの design.md を優先する。`.claude/hooks/acceptance-guard.sh` のメッセージ「仕様は design.md を読んでください」は、今のタスクの design.md を指していて誤りではないので直さない
- **ADR を書く段階は、検証の後・レビューの前に置く。** D14 は「コミットの前」とだけ決めている。レビューの後に置くと、ADR(メインが design.md から書き写したもの)を誰も見ずにコミットすることになり、reviewer != author に反する。レビューの前に置けば、ADR は差分の一部として kn-code-reviewer が見る。レビューで仕様が変わって ADR を直したときは、運用ルートの小さな修正と同じく次のレビューで見る
- **0. 開始で関連する active の ADR を読む。** D9 で、後のタスクの design.md の「前提」は ADR の ID で参照すると決めた。その前提を書くために、開始時に active の索引から関連する ADR を読む
- **`CLAUDE.md` の「文書の置き場所」に `docs/adr/` を足す(D16 (2))。** 要件 5(概要・詳細の場所を示す)の入口として、すべてのセッションが読む場所に置く。CLAUDE.md は入口だけを置く方針なので、1 行で `docs/adr/README.md` を示すだけにする
- **D15 の置き換えの範囲。** design.md の一覧は `#24 D18` 形式の参照の検索結果。実装前に issue 番号の無い `D[0-9]` も検索し、上の「D15 の置き換えの対象」の表に補った。置き換え方:
  - ADR にした決定への参照 → ADR の ID にする。複数の D が 1 つの ADR にまとまったもの(D12)は 1 つの ID になる
  - ADR にしない決定(タスクの中で閉じるもの)への参照 → 参照を消し、文の中身だけ残す
  - 決定ではなく経緯・手順の出どころへの参照(`docs/operations/deploy.md` の 131 行目「#20 の impl.md の『デプロイ手順』を直したもの」)→ 出どころの文を消す。手順の正は今の文書そのもので、経緯は git の履歴で辿れる
  - 文書の冒頭の「決定の経緯は design.md を参照」→「仕様は ADR-xxxx」に置き換える

## 検証方法

運用ルートなので、対象に合わせて次で確かめる:

1. 索引とファイルの一致: `docs/adr/active/` と `docs/adr/archive/` のファイル一覧と、それぞれの README の表の ID が過不足なく一致する。ID に重複が無い
2. 書式: 各 ADR に、テンプレートの項目(状態・決定日・出典・置き換え元・テスト、決定・理由・影響・制約)がそろっている。active の状態はすべて「有効」、archive はすべて「置き換え済み」か「廃止」。テスト欄が技術的判断の書き方で始まっている
3. 自己完結: ADR の本文に、design.md の中でしか意味の無い語(`U[0-9]`、「推奨どおり」、出典の欄以外の `D[0-9]`)が残っていない(`git grep` の結果を目で確かめる)
4. パスのリンク: ADR の個々のファイル(`docs/adr/active/0` / `docs/adr/archive/0` で始まるパス)へのパスの参照が、2 つの索引の中にしか無い。索引(`docs/adr/active/README.md` など)や `docs/adr/README.md` への参照はどこからでもよい。`docs/adr-management/` の文書は対象外
5. D15: 恒久的なファイル(`docs/issues/`・`docs/agent-workflow/`・`docs/adr-management/` の外)について、`docs/issues/`、`#[0-9]+ D[0-9]`、issue 番号の無い `D[0-9]+` を `git grep` で探し、結果を目で確かめる。残ってよいのは、タスク文書の置き場所の説明と、ADR の本文の出典の欄だけ
6. コードがコメントの行だけ変わっている: `.github/workflows/`・`scripts/`・`.claude/hooks/` の差分(`git diff -U0`)の変更行が、すべてコメントの行である
7. kn-sandbox.sh: `is_forbidden_path` と collect が拒んだときのメッセージの差分を読んで確かめる(`docs/adr/` の下のパスで 0 を返し、それ以外の判定は変わらない)。VM を使った実行はしない(この変更のために VM を作らない)
8. 書き写しの正確さ: kn-code-reviewer への委譲で、さかのぼった 37 件の ADR の決定・理由が、出典の issue の design.md の D と一致しているか(足りない・足しすぎ・取り違え)を照合させる
9. `bun run lint` / `bun run check-types`: 運用ルートの規約上は必須ではない(リポジトリの設定・テストコードに触れない)が、ワークフローとスクリプトのファイルに触れるので念のため実行する

## 既知の制約・未解決の疑問

- 「テスト」欄が「未作成」で始まる ADR が 25 件前後残る(D7)。テスト基盤を入れる issue で作る(design.md の「後続への申し送り」)
- 既存の issue の design.md は書き換えない(D9)ので、古い design.md の決定から ADR へは辿れない(ADR の出典から design.md へは辿れる)

## レビュー指摘と対応

### レビュー第 1 回(2026-12-13、ドキュメント)

指摘 17 件と補足 3 件。すべて記述の修正で閉じた(仕様に関わる #1 は、レビューの起動後にユーザーが承認した D16 (1) で決まっている)。

| # | 指摘の要約 | 対応 |
|---|---|---|
| 1 | collect が `docs/adr/` を拒むのは design.md に無い仕様 | D16 (1) で決定済み。design.md のルートの行にも反映した |
| 2 | collect が拒んだときのメッセージの更新が無い | 構成と検証 7 に足した |
| 3 | 外部の設定の確認手順に Neon Free が無い | 足した |
| 4 | 外部の設定の文書の参照の仕方と、無効にするときの更新が無い | ID で示すこと、無効にするときに同じコミットで直すことを書いた |
| 5・6・7 | テスト欄の書き方で「一部未作成」が申し送りの検索に漏れる。ADR-0006 の既存の範囲が広すぎる。ADR-0008 に check-api-bundle が無い | 「テスト欄の書き方」を技術的判断に足し、0006・0008 を直した |
| 8・9 | issue 番号の無い参照が構成と検証に無い | 「D15 の置き換えの対象」の表を足し、検証 5 に `D[0-9]+` の検索を足した |
| 10 | 経緯・手順の出どころへの参照の扱いが無い | 置き換え方に足した |
| 11 | 検証 4 の期待する結果が構成と合わない | ADR の個々のファイルへのパスだけを見る判定に直した |
| 12 | ADR を書く段階をレビューの後に置くと、誰も ADR を見ない | 検証の後・レビューの前に置くことにし、理由を技術的判断に書いた |
| 13 | 書き写しの正確さを確かめる手段が無い | 検証 8 に、kn-code-reviewer による出典との照合を足した |
| 14 | kn-implementer の「仕様は design.md が正」と ADR の関係が無い | 優先順位を技術的判断に書き、構成の kn-implementer.md の行を直した。hook のメッセージは直さない理由を書いた |
| 15 | kn-code-reviewer.md の「必要なら」が曖昧。kn-code-review の「読むもの」に ADR が無い | kn-code-reviewer.md は変えず、kn-code-review の「読むもの」に足すと決めた |
| 16 | CLAUDE.md の 1 行の出所 | 要件 5 の入口であることを書き添えた |
| 17 | 0. 開始で ADR を読むことの出所 | D9 の「前提」を書くためと技術的判断に書いた |
| 補足 | テンプレートの元が 2 か所 / 索引のテスト列が古くなりうる / 既存の step の側に ADR の ID を書くか | テンプレートは `docs/adr/README.md` だけにした。索引からテスト列を外した。既存の step のコメントにも ADR の ID を書くことにした |
