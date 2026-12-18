# 開発フローの playbook 化とバグ修正の再現 — impl.md

- design.md: `docs/workflow-playbooks/design.md`
- ルート: 運用ルート(acceptance.md なし。メインが直接実装する)

## 実装状況

| # | 項目 | 状態 |
|---|---|---|
| 1 | kn-dev-workflow の `references/rules.md` を、SKILL.md・common.md・routes/・steps/ に分ける | 完了 |
| 2 | バグ修正の再現の手順を足す(verify.md・light.md・ops-small.md) | 完了 |
| 3 | kn-task-docs を直す(参照の書き換えと D5) | 完了 |
| 4 | 検証・レビュー・コミット・理解度チェック(1〜3 の分) | 完了(コードレビューは 3 回で指摘 0 件。理解度チェックの後、ユーザーが改善を提案し、D8〜D10 で 5 を足した) |
| 5 | 見出しの ID(D8〜D17): 規約を書き、見出しに ID を付け、ファイルをまたぐ参照を ID に置き換える | 完了 |
| 6 | 5 の検証・レビュー・コミット・理解度チェック | 完了(コードレビューは第 10〜12 回。理解度チェックの後、ユーザーが改善を提案し、D20 で 7 を足した)。5a の ADR は、開発の運用の決定でプロジェクトの仕様ではないので作らない |
| 7 | ID の自動チェックの hook(D20〜D22) | 完了 |
| 8 | 7 の検証・レビュー・コミット・理解度チェック・PR | 検証(手動の実行と、実際のセッションで PreToolUse が動くこと)とコードレビュー(第 17〜19 回)まで完了。PostToolUse は手動の実行で確かめた(実際のセッションでは壊れた編集をしていないので、出力の有無では確かめられない)。コミット・理解度チェック(2026-12-18)まで完了。後続の #50 を作った。PR が残り |

## 構成

### 節の移し先(今の `references/rules.md` → 分けた後)

| 今の節(rules.md) | 移し先 |
|---|---|
| 表題「開発フロー — ルール本体」 | 消す。新しい各ファイルに、そのファイルの中身を表す表題を付ける |
| 冒頭の「関連スキルとの分担」 | `references/common.md` |
| 原則(1〜3) | `references/common.md` |
| フロー(段階の並び・「4〜6 は 4 に戻る」) | `references/routes/normal.md` |
| 0. 開始 / 1. 受け入れ要件 / 2. 受け入れテスト / 3. 方針 | `references/steps/prepare.md` |
| 4. 実装 / 実装エージェントへの戻し方 | `references/steps/implement.md` |
| 5. 検証 / 5a. ADR | `references/steps/verify.md` |
| 6. レビュー | `references/steps/review.md` |
| 7. コミット / 8. 動作確認 / 9. 理解度チェック / 10. PR | `references/steps/finish.md` |
| 軽量ルート | `references/routes/light.md` |
| 運用ルートの「対象」の 1 文目(新しく始めるタスクのうち…で扱う) | `references/routes/ops.md` |
| 運用ルートの「対象」の 2 文目以降(判断の基準は…)と、その下の箇条書き | `SKILL.md` の新しい節「ルートの判断の基準」 |
| 運用ルート(対象より後の手順) | `references/routes/ops.md` |
| 運用ルートの小さな修正のうち、「仕様の変更として扱うもの」の 2 箇条(design.md の修正の線引き、受け入れテストだけの修正の扱い) | `SKILL.md` の「ルートの判断の基準」(D6) |
| 運用ルートの小さな修正(上の 2 箇条を除く) | `references/routes/ops-small.md` |
| 周回の上限 / エスカレーション / 進行報告 | `references/common.md` |

`references/rules.md` は消す。

### 変更するもの

| パス | 変更 |
|---|---|
| `.claude/skills/kn-dev-workflow/SKILL.md` | (1)「参照」を読む順(SKILL.md → common.md → playbook → playbook が示す段階のファイル)に書き換える。「関連スキルとの分担も rules.md に書いてある」は「common.md に書いてある」に直す。(5) ルートごとに読むファイルの表を置く(通常のフロー → routes/normal.md、軽量ルート → routes/light.md、運用ルート → routes/ops.md、運用ルートの小さな修正 → routes/ops-small.md)。(2)「段階とファイルの対応」の表を置く(0〜3 → prepare.md、4 と戻し方 → implement.md、5・5a・バグ修正の再現 → verify.md、6 → review.md、7〜10 → finish.md)。他のスキルが段階の名前・番号で参照しているので、ここから 1 回で引けるようにする。(3)「実行手順」: 元の手順 1(rules.md を読む)を消して番号を 1〜4 に詰める。手順 2(元の 3)は、ルートを判断してから `references/common.md` とそのルートの playbook を読み、段階を順に進める形にし、前置きの判断の基準の参照先と「仕様の変更を伴う」の基準の参照先を、同じ SKILL.md の「ルートの判断の基準」に直す。手順 3(元の 4)の「エスカレーション」の参照先を common.md に直す。(4)「ルートの判断の基準」の節を足す。description はフローの中身を書いているので変えない |
| `references/routes/*.md` | 冒頭に「読むファイル」として、そのルートで使う段階を `段階の名前 → ファイル` で並べる。段階の並びと、省くもの・ルート固有の扱いは今の rules.md の文面のまま |
| `references/routes/ops-small.md` | 「検証(運用ルートと同じ)」などの運用ルートへの参照を、`routes/ops.md` の該当の箇条への参照にする。冒頭の「読むファイル」に `routes/ops.md` の検証の箇条も入れる |
| `references/steps/verify.md` | 「バグ修正の再現」の節を足す。design.md の「バグ修正の再現(D4)」の対象の定義・手順 1〜3・通常のフローには足さないこと、をすべて入れる。手順 2 は `steps/implement.md` の「実装エージェントへの戻し方」を参照する |
| `references/routes/light.md`・`ops-small.md` | 段階の並びに、バグ修正なら再現を先に行うことを足し、`steps/verify.md` の「バグ修正の再現」を示す |
| `.claude/skills/kn-task-docs/references/rules.md` | 「作る順番」の「判断の基準はそちらの対象の定義」を、kn-dev-workflow の「ルートの判断の基準」に直す。impl.md の「含める内容」に「再現の手順」を足す(D5) |

変えないもの(項目 1〜3 の時点。項目 5 で ID に置き換える): 次のファイルは kn-dev-workflow を段階・ルートの名前や番号(「4. 実装」「5a. ADR」「6. レビュー」「10. PR」「2・3・7・9」「軽量ルート」など)だけで参照し、`rules.md` のパスを指していない。名前と番号は変えず、SKILL.md の「段階とファイルの対応」から移し先を引けるので、変えない。

- `.claude/agents/kn-code-reviewer.md`・`.claude/agents/kn-implementer.md`
- `.claude/skills/kn-code-review/SKILL.md`・`.claude/skills/kn-code-review/references/rules.md`
- `.claude/skills/kn-commit-workflow/references/rules.md`
- `.claude/skills/kn-task-docs/SKILL.md`(「5a. ADR」)
- `CLAUDE.md`・`.claude/scripts/kn-sandbox.sh`

### 見出しの ID(D8〜D17)

**規約の置き場所:** `kn-dev-workflow/references/common.md` に節「見出しの ID と参照」を足す。スキル・hook・設定を変えるタスクはすべて kn-dev-workflow を通り、common.md はどのルートでも読むので、ここに置けば書く人が必ず目にする。

**規約の中身:**

- ID の形は `[kn-<スキル>-<名前>]`。`<スキル>` は `dev`(kn-dev-workflow)・`docs`(kn-task-docs)・`review`(kn-code-review)・`commit`(kn-commit-workflow)。`<名前>` は英小文字・数字・ハイフン
- 見出しの行末に ID を置く(例: `## 6. レビュー [kn-dev-step-review]`)。リポジトリの中で一意にする
- ファイルをまたいで見出しを参照するときは、ID だけを書く(例: `[kn-dev-step-review] に従う`)。見出しの名前は添えない。参照される見出しには、小見出しも含めて ID を付ける(D14)。見出しではない箇条・語句を指すときは、それを含むいちばん近い見出しの ID の後に「」で添える(例: `[kn-dev-route-ops-flow] の「検証:」の箇条`。D16)。全ファイルに共通の見出しを一般的に指す言及(「playbook の『読むファイル』」など)は概念として扱い、ID にしない(D17)。読む先をパスで示し、その中身を紹介するために見出しの名前を並べる列挙も同じ(D18)。番号付きの箇条は「」を付けずに番号で書く(例: `[kn-dev-step-verify] の 1`)(D11・D15)
- ID にするのは読む先を示す参照(〜に従う・〜の手順・〜に戻す・〜で委譲される・〜で使う、など。列挙は例示。D15)だけ。ルート名・段階名を概念として使うだけの文はそのまま(D12)。例: 「[kn-dev-route-light] で委譲される」は参照、「軽量ルートでバグを直すとき」は概念
- 同じファイルの中の参照(「4 に戻す」など)はそのまま。別のファイルの段階を番号で指すとき(common.md の「4 に戻った」など)は参照なので ID にする
- 見出しの文言は変えてよい。ID は変えない(D13)。見出しを消すときは、その ID を `git grep` で探して参照を直す
- (項目 5 の時点。D20 で、定義の一意と参照先の実在は hook に移す。構成「ID の自動チェック(D20〜D22)」)参照している ID が定義されているかは、自動チェック(D9。別タスク)ができるまで、`git grep` で確かめる。common.md の規約に、定義の一意・参照先の実在・置き換え漏れを確かめる `git grep` のコマンドそのものを書く(範囲は `.claude CLAUDE.md docs ':!docs/issues'` に、タスクの文書(終わったものも進行中のものも)の除外を足したもの)。本タスクの検証方法 4 は、その範囲で流す(本タスクの文書 `docs/workflow-playbooks` も除く)
- ファイルの地図(SKILL.md の「ルートごとに読むファイル」「段階とファイルの対応」、各 playbook の「読むファイル」)は、ID とファイルのパスを並べる。ID からファイルを引く索引になる

**ID を付ける見出し:** ファイルをまたいで参照される見出し。

| スキル | 見出し → ID |
|---|---|
| kn-dev-workflow(SKILL.md) | 実行手順 → `kn-dev-procedure`、ルートの判断の基準 → `kn-dev-route-criteria`、仕様の変更として扱うもの → `kn-dev-spec-change`(ops-small.md の対象が指す) |
| kn-dev-workflow(common.md) | 周回の上限 → `kn-dev-loop-limit`、エスカレーション → `kn-dev-escalation`、進行報告 → `kn-dev-progress`、見出しの ID と参照 → `kn-dev-heading-ids`(実装時に、SKILL.md の「参照」から規約を指す参照を足したので付けた。D19) |
| kn-dev-workflow(routes/ の各ファイルの表題) | `kn-dev-route-normal`・`kn-dev-route-light`・`kn-dev-route-ops`・`kn-dev-route-ops-small`。ops.md の「フロー」→ `kn-dev-route-ops-flow`(ops-small.md が指す)。各 playbook の「読むファイル」は、SKILL.md が全 playbook に共通の見出しとして一般的に言及しているだけなので付けない(D17) |
| kn-dev-workflow(steps/) | 0 → `kn-dev-step-start`、1 → `kn-dev-step-ac-doc`、2 → `kn-dev-step-ac-test`、3 → `kn-dev-step-plan`、4 → `kn-dev-step-implement`、実装エージェントへの戻し方 → `kn-dev-step-return`、5 → `kn-dev-step-verify`、5a → `kn-dev-step-adr`、バグ修正の再現 → `kn-dev-step-repro`、6 → `kn-dev-step-review`、7 → `kn-dev-step-commit`、8 → `kn-dev-step-manual-check`、9 → `kn-dev-step-quiz`、10 → `kn-dev-step-pr` |
| kn-task-docs(rules.md) | 配置 → `kn-docs-layout`、3 文書の役割 → `kn-docs-roles`、acceptance.md → `kn-docs-ac`、ADR → `kn-docs-adr`、番号・参照 → `kn-docs-adr-numbering`、既存の ADR に影響・制約を足すとき → `kn-docs-adr-amend`、後続への申し送り → `kn-docs-handoff`、ドキュメントレビューの契機 → `kn-docs-review-triggers`、design.md ↔ impl.md レビューの観点 → `kn-docs-impl-review-points` |
| kn-code-review(rules.md) | 読むもの → `kn-review-inputs`、6 つの観点 → `kn-review-points`、指摘しないもの → `kn-review-exclusions`、出力形式 → `kn-review-output`(出力形式の中のテンプレートの見出しには付けない) |
| kn-commit-workflow(rules.md) | ルールから外れる必要がある場合 → `kn-commit-exceptions` |

ID の `ac` は acceptance の略。acceptance ガード hook は、パスと Bash のコマンドに `acceptance` を含むと止める。ID に入れると、実装エージェントがその ID を `git grep` で探せなくなるので入れない。

**ID に置き換える参照(ファイルをまたぐもの):**

| ファイル | 置き換える参照 |
|---|---|
| `.claude/agents/kn-code-reviewer.md` | description の「6. レビュー」・軽量ルート・運用ルート・運用ルートの小さな修正、12 行目の「観点・指摘しないもの・出力形式」、18 行目の「6 観点」「出力形式」 |
| `.claude/agents/kn-doc-reviewer.md` | 「ドキュメントレビューの契機」(description)、12 行目の「3 文書の役割」「acceptance.md」「design.md ↔ impl.md レビューの観点」、25 行目の「design.md ↔ impl.md レビューの観点」 |
| `.claude/agents/kn-implementer.md` | description の「4. 実装」と軽量ルート |
| `.claude/hooks/acceptance-guard.sh` | コメントの「acceptance.md」節 |
| `.claude/scripts/kn-sandbox.sh` | コメントの「4. 実装」 |
| `.claude/skills/kn-code-review/SKILL.md` | TRIGGER の段階とルート、rules.md の「読むもの」「6 観点」(25 行目)「出力形式」 |
| `.claude/skills/kn-code-review/references/rules.md` | 5 行目の段階とルート、32 行目の「ADR」(括弧の中は ADR の節の複数の小見出しにまたがるので `[kn-docs-adr]` で指す)・5a・4 |
| `.claude/skills/kn-commit-workflow/SKILL.md` | 27 行目の「ルールから外れる必要がある場合」 |
| `.claude/skills/kn-commit-workflow/references/rules.md` | 97 行目の段階の番号とルート、140 行目の PR 作成時 |
| `.claude/skills/kn-task-docs/SKILL.md` | rules.md の「配置」「ドキュメントレビューの契機」「ADR」、kn-dev-workflow の「5a. ADR」 |
| `.claude/skills/kn-task-docs/references/rules.md` | 35・116・133・167・197・204・219・220・236 行目の kn-dev-workflow への参照 |
| `.claude/skills/kn-dev-workflow/` の各ファイル | ファイルをまたぐ参照すべて: `steps/…` の「…」、`SKILL.md` の「…」、`routes/ops.md` の箇条、kn-task-docs の「…」と SKILL.md 49 行目の「kn-task-docs の配置」、common.md の周回の上限・進行報告の段階の番号(「4 に戻った」「検証(5)」「レビュー(6)」「4〜6 の周回」)、steps/ の「4 に戻す」「7 に進まない」など別ファイルの段階を指す番号、ops-small.md・ops.md の「周回の上限」「進行報告」、各 playbook の他のルートへの「〜に戻す・移す」 |
| `docs/adr/README.md`・`docs/operations/external-settings.md` | kn-task-docs の「ADR」の節 |

置き換えないもの: 終わったタスクの文書(`docs/issues/`・`docs/adr-management/`・`docs/agent-workflow/`)は経緯の記録なので直さない。スキル名だけの参照(「kn-task-docs に従う」など)はスキルの名前が識別子なのでそのまま。

### ID の自動チェック(D20〜D22)

**変更するもの:**

| パス | 変更 |
|---|---|
| `.claude/hooks/heading-id-check.sh`(新規) | 下の「調べること」を行う bash のスクリプト。PostToolUse と PreToolUse の両方から呼ばれ、stdin の JSON の `hook_event_name` で分岐する。引数 `--check` を付けて実行すると、stdin を読まずに今のディレクトリのリポジトリの作業ツリー(未追跡を含む)を調べ、結果を出す(壊れていれば exit 1、無ければ「問題なし」と exit 0。リポジトリの外や、kn-dev-workflow のスキルが無いリポジトリでは「調べなかった」旨と理由を出して exit 1。D22 (c)) |
| `.claude/settings.json` | `PostToolUse`(matcher `Edit\|MultiEdit\|Write`)と `PreToolUse`(matcher `Bash`)に、上のスクリプトを足す。既存の `SessionStart` はそのまま |
| `.claude/skills/kn-dev-workflow/references/common.md` | [kn-dev-heading-ids] の「確かめ方」: 冒頭の「自動のチェックができるまで、変更のたびに」を書き換え、定義の一意と参照先の実在(ファイルの地図の表の ID を含む)は hook(`.claude/hooks/heading-id-check.sh`)が Claude の編集の直後とコミットの前に調べること、ユーザーが自分で変えた分は `bash .claude/hooks/heading-id-check.sh --check` で確かめることを書く。`git commit` を単独で実行すること(D22 (a))と、スキルや規約の例には実在する ID を使うこと(技術的判断のコードフェンスの扱い)の箇条を足す。その 2 つの grep の箇条を消す。置き換え漏れの grep は残す。目で確かめる箇条は「」の無い参照だけにし、ファイルの地図の表の ID は外す(hook が調べる)。`<範囲>` の説明は hook と同じ定義(下)に合わせる |

**調べるもの(D21):**

- 編集の直後: 編集したファイルのあるリポジトリの作業ツリー(未追跡のファイルを含む。`git grep --untracked`)
- コミットの前: コミット先のリポジトリの、ステージした内容(`git grep --cached`)。`git commit` の行の語(空白で分けたもの)のうち、値を取るオプション(`-m`・`-F`・`-C`・`-c`・`--message`・`--file` など)の直後の 1 語を除いたすべてに、`--all`、または `-a` を含む短いオプションの連結(`-am` など。連結の中で値を取る文字 `m`・`F`・`C`・`c` より前にある `a`)があれば、追跡中のファイルの作業ツリー(`git grep`)。`git commit -m x -a` のように後ろにある `-a` も拾う。HEREDOC の本文は別の行なので、判定に入らない
- リポジトリは `git -C <ディレクトリ> rev-parse --show-toplevel` で求める。ディレクトリは、編集の直後は `file_path` のディレクトリ、コミットの前は `git -C <パス>` のパス(相対パスは入力の `cwd` 基準)か、無ければ入力の `cwd`。rev-parse が失敗したら(リポジトリの外のファイル。scratchpad や memory など)、調べずに exit 0。そのリポジトリに `.claude/skills/kn-dev-workflow/SKILL.md` が無いときも、調べずに exit 0
- 範囲の判定は、`file_path` からリポジトリのパスを除いた相対パスで行う

**調べること(どちらの時点でも同じ):**

- 定義: `.claude/**/*.md` の、`#` で始まり行末が `[kn-…]` の行の、行末の ID
- 定義の一意: 同じ ID の定義が 2 つ以上あれば壊れている
- 参照: 範囲のファイルに出る `[kn-<英小文字・数字・ハイフン>]`。加えて、範囲の表の行(`|` で始まる行)にある `` `kn-(dev|docs|review|commit)-…` ``(ファイルの地図の ID 列。スキル名の `kn-dev-workflow`・`kn-commit-workflow` は除く)
- 参照先の実在: 参照の ID が定義に無ければ壊れている
- 範囲: `.claude`・`CLAUDE.md`・`docs`。ただし `docs/issues/` と、`docs/` の直下で `design.md` を持つディレクトリ(タスクの文書。終わったものも進行中のものも)を除く

**調べる時点:**

- PostToolUse(編集の直後): `tool_input.file_path` が範囲のファイルのときだけ調べる。壊れていたら exit 2 で stderr を Claude に返す(編集は残る)
- PreToolUse(コミットの前): Bash のコマンドを 1 文字ずつ読み、引用符と HEREDOC の本文の外にある `;`・`&&`・`||`・`|`・`&`・改行で単位に分ける(`>&`・`&>` はリダイレクトなので区切らない)。引用符の中は、空白を含まなければ中身(引用符は外す。`-C "/path"` のため)、含めば `Q` に置き換える。HEREDOC は `<<` の後の語(先頭の `-`・`\`・引用符を外し、空白・引用符・`;&|<>()` の前まで)を終わりの語とし、次の行からその語の行までを読み飛ばす。`<<<`(here-string)は HEREDOC としない。ダブルクォートの中では、コマンド置換 `$(` の後の `<<` だけを HEREDOC とする(`"$(cat <<'EOF'` は当たり、`"a <<b"`・`$((1<<2))` は当たらない)。引用符の外で、語の始まり(行頭・空白・`;&|(` の後)の `#` から行末まではコメントとして読み飛ばす。単位の先頭が `git`(先頭の環境変数の代入と、グローバルオプション `-C`・`-c` などを飛ばす。acceptance-guard.sh と同じ)のサブコマンド `commit` なら、コミットとする(`commit-tree` や `log --grep commit`、`grep "git commit"`、引用符・HEREDOC・コメントの中の `git commit` は当たらない)
  - コマンドに `commit` の語が無ければ、分けずに exit 0(文字単位の処理は bash 3.2 で長い 1 行に遅いため。日本語 15000 字の 1 行で 4.7 秒かかった。コードレビュー第 18 回)
  - 最初のコミットより前の単位に `cd`・`pushd` が無ければ、先に行き先のリポジトリを求め、kn-dev-workflow のスキルが無ければ exit 0(D21 (c))
  - 最初のコミットより前に他の単位があるか、コミットの単位が 2 つ以上あれば、調べる前に exit 2 で止め、`git commit` を単独で実行するよう伝える(D22 (a))。後ろの他の単位は問わない
  - 単独なら調べ、壊れていたら exit 2 でコマンドを止める
  - `merge`・`rebase`・`cherry-pick`・`revert`・`pull` とその `--continue` は調べない(D22 (b))
- jq が無いときは、stdout に `{"systemMessage": "…"}` を出して exit 0(ユーザーへの警告で、止めない。D21 (d))
- kn-sandbox.sh は `.claude/` を VM の作業場所に書き出すので、VM の中の kn-implementer にも hook が効く(acceptance ガードが jq を要るので、VM には jq がある)。範囲のうち `docs/` の恒久的な文書は、VM で編集されると hook が調べる。取り込みでは `.claude/` は除かれる

**メッセージ(ai-friendly-lint-rules の 4 要素):** 壊れている箇所ごとに `ファイル:行` と何が壊れているか、なぜ困るか(参照の先が無いと従う手順を読めない)、直し方(定義が無い: 打ち間違いなら参照を直す / 見出しを消した・ID を変えたなら参照を直すか見出しに ID を戻す。重複: 片方の ID を変え、その見出しへの参照を直す)、規約(kn-dev-workflow の [kn-dev-heading-ids])。例外の抜け道は作らない(壊れた参照を残してよい場面が無い)。PostToolUse のメッセージには「複数のファイルにまたがる変更(ID を変えて参照を順に直すなど)の途中なら、そのまま残りを直せばよい」を添える。

## 技術的判断

- **ファイルをまたぐ参照の書き方(項目 1〜3 の時点。項目 5 で ID に置き換える。D11)**: `` `steps/implement.md` の「4. 実装」 `` のように、ファイルと見出しを両方書く。同じファイルの中の参照は今の書き方のまま。今の文面で別ファイルへの参照になる主な箇所:
  - 「判断の基準と例は『運用ルート』の対象の定義」(light.md・ops-small.md など)→ `SKILL.md` の「ルートの判断の基準」
  - 「検証(運用ルートと同じ)」「運用ルート・軽量ルートと同じ扱い」(ops-small.md)→ `routes/ops.md` の該当の箇条
  - SKILL.md に移す箇条の「受け入れテストだけの修正…もここで扱う」→「『運用ルートの小さな修正』で扱う」(移した結果、指示語の指す先が変わるため)
  - 「2 の『テストを変えずに通した』」(verify.md)、「4 の『実装エージェントがテスト・仕様の誤りを指摘してきたら』」(prepare.md)、「『実装エージェントへの戻し方』」(review.md・ops.md)、「10 の集計」(review.md)、「手順は 4」(common.md)、「5 の 1」(ops.md)→ それぞれのファイルと見出し
- **ID の自動チェック(D20〜D22)**:
  - Claude Code の hook にする(git の hook にしない): 止めるのは Claude のコミットだけでよく(D21 (b))、クローンごとの導入が要らない
  - 1 本のスクリプトを `hook_event_name` で分ける: 調べる中身が同じで、違うのは対象(作業ツリー / ステージ)と入力の読み方だけ
  - タスクの文書を「`docs/` の直下で `design.md` を持つディレクトリ」と判定する: kn-task-docs の配置で、タスクのディレクトリには必ず design.md がある。タスクを足しても hook を直さずに済む
  - 地図の表の ID は、表の行の `` `kn-(dev|docs|review|commit)-…` `` で拾い、スキル名の `kn-dev-workflow`・`kn-commit-workflow` を除く: エージェント名(`kn-implementer` など)は接頭辞が違うので当たらない。今の表で誤検知が無いことは、検証方法 6 の「今のリポジトリ: exit 0」で確かめる
  - 例外の抜け道を作らない: 壊れた参照を残してよい場面が無い
  - jq が無いときは `systemMessage` で exit 0(D21 (d)): exit 1 の stderr は、Claude Code の表示では詳細表示にしないと見えないことがあり、警告がユーザーに届かない。`systemMessage` はユーザーに見せる警告の欄で、jq が無くても `printf` で書き出せる
  - `--check` は stdin を読まない: 手で流すときに JSON を用意しなくて済む(D22 (c))。調べられなかったときに exit 1 にするのは、「問題なし」と読み違えないため
  - コマンドの分け方は、引用符と HEREDOC の本文だけを解す(コードレビュー第 17 回 #1 で、行単位の分け方では引用符・HEREDOC の中の「区切り + git commit」でコミットでないコマンドまで止まると分かったため)。`$( … )` の入れ子やエスケープの細部までは解さない。bash の完全な構文解析は hook の役目に対して重い
  - `git grep` には `-c grep.column=false -c color.grep=never -c grep.fullName=false` を付ける: ユーザーの git の設定で出力の形(`path:line:col:…` や色の制御文字)が変わると、全部の参照を誤検知するため(コードレビュー第 17 回 #3)
  - 定義はコードフェンスの中の見出しも数える(フェンスを解さない)。スキルや規約の例に書く ID は、実在するものを使う
  - `git grep --untracked` は `.gitignore` に従う。`.claude/worktrees/`(Claude Code の worktree の置き場所)は `.gitignore` で除かれているので、その中の複製を重複の定義として拾わない。`--no-exclude-standard` には変えない
  - bash 3.2(macOS の /bin/bash)で動くように、連想配列を使わない
- **バグ修正の再現を verify.md に置く**: 軽量ルートと運用ルートの小さな修正の両方が使い、どちらも verify.md を読むので、1 か所に置ける(二重管理しない)。再現は直す前の確認と直した後の確認の対なので、検証の段階のファイルに置く
- **ルートの判断の基準を SKILL.md に置く**: どのルートでも、最初にルートを選ぶときに要る。routes/ に置くと、ルートを選ぶためにすべての playbook を読むことになる(D6)
- **文面は変えない**: 移すときに文面を書き直さない(要件 2)。変えるのは次だけ: 表題と見出しの階層、ファイルをまたぐ参照になった箇所と指す先が変わった指示語、各 playbook の「対象」と「読むファイル」、SKILL.md の「参照」「実行手順」「ルートごとに読むファイル」「段階とファイルの対応」「ルートの判断の基準」、D4(バグ修正の再現)、D5(kn-task-docs)。項目 5 では、これに加えて D8〜D17 の変更(見出しへの ID の追加(小見出しを含む。D14)、common.md の「見出しの ID と参照」、ファイルの地図への ID の追加、参照の ID への置き換え)を行う。検証方法 1 は項目 1〜3 の時点(コミット 29e55f2)の確認で、項目 5 は検証方法 4 で確かめる

## 検証方法

awk / sed などで節を切り出さない(グローバルの CLAUDE.md の禁止事項)。

1. 移し漏れ・書き換えの確認: main の SKILL.md と rules.md を `git show` で連結したものと、分けた後のファイル(SKILL.md・common.md・routes/*.md・steps/*.md)を `cat` で連結したものを `diff` で比べる。移動として出る塊を目で照らし合わせ、差分が技術的判断の「文面は変えない」に挙げたものだけであることを確かめる
2. 参照切れの確認: `git grep -n "kn-dev-workflow/references/rules.md"` と、`.claude/skills/kn-dev-workflow` の下での `git grep -n "rules.md"` がどちらも 0 件であること
3. 「変えないもの」が名前・番号で参照している段階とルート(「4. 実装」「5a. ADR」「6. レビュー」「10. PR」「軽量ルート」など)が、SKILL.md の「段階とファイルの対応」と「ルートごとに読むファイル」から引けること。各 playbook の「読むファイル」と、ファイルをまたぐ参照の見出しが実在することを `grep -n` で確かめる
4. 見出しの ID(D8〜D17)。範囲は `.claude CLAUDE.md docs ':!docs/issues' ':!docs/adr-management' ':!docs/agent-workflow' ':!docs/workflow-playbooks'`(以下「範囲」)。どれも `git grep` を単独で実行し、パイプでつながない(並べ替えなどの加工はせず、出力を目で照らし合わせる):
   - 定義の一意: `git grep -n -E "^#+ .*\[kn-[a-z0-9-]+\]$" -- '.claude/**/*.md'` で ID 付きの見出しを一覧し、同じ ID が 2 回出ないこと
   - 参照先の実在: `git grep -n -o -E "\[kn-[a-z0-9-]+\]" -- <範囲>` で使われている ID を一覧し、それぞれが定義の一覧にあること
   - 置き換え漏れ(「」の形): `git grep -n -E "(kn-dev-workflow|kn-task-docs|kn-code-review|kn-commit-workflow|rules\.md|SKILL\.md|steps/|routes/)[^。]*の「" -- <範囲>` のヒットが、ファイルの地図とスキル名だけの参照を除いて 0 件であること
   - 置き換え漏れ(「」の無い形): `git grep -n -E "周回の上限|エスカレーション|進行報告|実装エージェントへの戻し方|バグ修正の再現|ルートの判断の基準|[0-9]+a?\. (開始|受け入れ|方針|実装|検証|ADR|レビュー|コミット|動作確認|理解度|PR)|軽量ルート|運用ルート|通常のフロー|[0-9]・[0-9]|の [0-9]+a? |に戻|該当節|観点|出力形式|指摘しないもの" -- <範囲>` の各ヒットを、同じファイルの中の参照・概念としての使用(D12・D17・D18)・ID の付いた見出しそのもの、のどれかとして説明できること。あわせて `git grep -n -E "kn-(dev-workflow|task-docs|code-review|commit-workflow)( スキル)?の" -- <範囲>` で、スキル名の後の参照を一覧して確かめる
5. コードに触れないので、lint / check-types / build は流さない
6. ID の自動チェック(D20〜D22)。scratchpad に置いた hook の入力の JSON(`hook_event_name`・`cwd`・`tool_name`・`tool_input`)を `bash /Users/konoreiji/kin-niku-log/.claude/hooks/heading-id-check.sh < <JSON の絶対パス>` で渡し、exit code と stderr を確かめる。壊れた状態は、範囲の中に一時ファイルを置いて作り(ステージの確認では `git add` し、確かめた後に `git rm --cached`)、確かめた後に消す。追跡中のファイルを壊すときは、確かめた後に `git restore` で戻す:
   - 今のリポジトリ: PostToolUse(範囲のファイル)・PreToolUse(`git commit`)・`--check` とも exit 0(地図の表の ID に誤検知が無いことも、これで確かめる)
   - PostToolUse: 未追跡の一時ファイルの、定義の無い ID の参照・ファイルの地図の表の定義の無い ID・同じ ID の 2 つの定義が、どれも exit 2 で、`ファイル:行` と直し方が出る。`--check` も同じ状態で exit 1 と同じ内容を出す
   - 走査の除外: `docs/issues/` の下と、タスクの文書のディレクトリ(`docs/workflow-playbooks/`)の下に、定義の無い ID を書いた一時ファイルを置いても、PostToolUse(範囲のファイル)・PreToolUse(`git add` した後の `git commit`)とも exit 0
   - PreToolUse: 一時ファイルが未追跡のままなら exit 0。`git add` した後は exit 2
   - `-a`: 追跡中の範囲のファイルを、ステージせずに作業ツリーだけで壊す。`git commit -m x` は exit 0、`git commit -am x`・`git commit -m x -a`・`git commit --all -m x` は exit 2。HEREDOC の本文に `-a` を含む `git commit -m "$(cat <<'EOF' …)"` は exit 0(ステージを調べる)
   - HEREDOC の本文の行頭に `git mv x y` を含み、閉じの行が `)" && git push` の `git commit -m "$(cat <<'EOF' …)"`: 単独のコミットとして扱う(ステージがきれいなら exit 0)。本文の行頭が `git commit` でも exit 0。2 行目に `git push` を置いた単独のコミットも exit 0
   - コミットでないコマンドの中の文字列: `cat > f <<'EOF'` の本文の `git add x && git -C … commit`、`echo 'a; git commit -m b'`、`rg "x && git commit -m y" docs/`: exit 0
   - `cd /private/tmp && git commit`: exit 2(行き先が分からない)。kn スキルの無いリポジトリへの `git -C <空のリポジトリ> add x && git -C <空のリポジトリ> commit`: exit 0
   - `git -C "/Users/konoreiji/kin-niku-log" commit`(引用符つきのパス): ステージが壊れた状態で exit 2。`git commit -m "fix -a thing; really"`: 作業ツリーだけが壊れた状態で exit 0(引用符の中の `-a`・`;` を拾わない)
   - `grep.column=true`・`color.grep=always` の設定(`GIT_CONFIG_COUNT` で与える)で `--check`: exit 0
   - リダイレクト: `git commit -m x 2>&1` は単独として扱う(ステージがきれいなら exit 0)
   - `--check` をリポジトリの外(scratchpad)で実行: 「調べなかった」旨を出して exit 1
   - 範囲外のファイル(`apps/` の下、`docs/issues/` の下、タスクの文書、リポジトリの外の scratchpad のファイル)の編集、`git commit` を含まない Bash(`git commit-tree`・`git log --grep commit`・`grep "git commit"` を含む)、`git merge`(`rebase`・`cherry-pick`・`revert`・`pull` はこれで代表する): 壊れた状態でも exit 0
   - `git -C /Users/konoreiji/kin-niku-log commit`・`git -c k=v commit`・`GIT_X=1 git commit`: ステージが壊れた状態で exit 2。`git -C <kn スキルの無いリポジトリ> commit`(scratchpad の空のリポジトリ): exit 0
   - worktree: scratchpad に `git worktree add` したこのリポジトリの worktree で、ステージを壊して `git -C <worktree> commit` が exit 2(確かめた後に worktree を消す)
   - 単独でないコミット: `git add x && git commit -m y`・`git status; git commit -m y`・`echo x | git commit -F -`・1 行目が `git add x` で 2 行目が `git commit -m y`: ステージが壊れていなくても exit 2 で、単独で実行するよう伝える
   - jq が無いとき: PATH から jq を外すのは環境を変えるので確かめない。コードを読んで、`systemMessage` を出して exit 0 になることを確かめる
   - 実際のセッション: settings.json の変更は今のセッションに反映されないことがあるので、`/hooks` で登録を確かめてもらうか、新しいセッションで、範囲のファイルの Edit で hook が動くこと(壊れていなければ何も出ない)を確かめる。コミットを止める確認は上の手動の実行で足り、実際のセッションでは行わない

## 検証の結果(2026-12-14)

1. diff: 差分は、移動した塊(同じ文面)と、表題・見出しの階層、ファイルをまたぐ参照の書き換え、指示語の書き換え(「もここで扱う」、common.md の「このファイルは」→「kn-dev-workflow は」、ops.md の「対象の定義で」→「`SKILL.md` の『ルートの判断の基準』で」)、SKILL.md の「仕様の変更として扱うもの」の導入文、各 playbook の「対象」と「読むファイル」、SKILL.md の「参照」「実行手順」「ルートごとに読むファイル」「段階とファイルの対応」「ルートの判断の基準」、D4 の追加だけだった
2. 参照切れ: `kn-dev-workflow/references/rules.md` のヒットは、終わったタスクの文書(`docs/adr-management/impl.md`)と本タスクの impl.md だけ。どちらも経緯の記録なので直さない。`.claude/skills/kn-dev-workflow` の下の `rules.md` は 0 件
3. 見出し: playbook と SKILL.md が示す見出し(段階 0〜10・5a・実装エージェントへの戻し方・バグ修正の再現・ルートの判断の基準・仕様の変更として扱うもの)と、ops.md の「検証:」の箇条がすべて実在する
4. 見出しの ID(項目 5、検証方法 4):
   - 定義の一意: 40 個(kn-dev 26・kn-docs 9・kn-review 4・kn-commit 1)で、同じ ID は無い
   - 参照先の実在: 範囲の参照の ID は、すべて定義にある
   - 「」の形の残り: 0 件
   - 「」の無い形: ヒットはすべて、同じファイルの中の参照(SKILL.md の「実行手順」「ルートの判断の基準」、common.md の「エスカレーション」、implement.md の「実装エージェントへの戻し方」、normal.md の「4 に戻る」)、概念としての使用(D12・D17・D18。フロー図・description・SKILL.md の common.md の紹介・common.md の「軽量ルート・運用ルート」)、ID の付いた見出しそのもの、ファイルの地図の表、本タスクと関係のない文書(docs/operations・docs/project-overview.md の数字)のどれかだった
   - 実装時の判断(D19): verify.md の「6 から 4 に戻って」も、段階の番号が変わると意味が変わるので ID にした。SKILL.md の「参照」に規約への参照を足したので、規約の節に `kn-dev-heading-ids` を付けた

## 検証の結果(2026-12-18、項目 7)

検証方法 6 の手動の実行。どれも期待どおりだった。入力の JSON は scratchpad に置き、一時ファイル・worktree・空のリポジトリは確かめた後に消した。

- 今のリポジトリ: `--check` は「問題なし」で exit 0(common.md の書き換えの後にも流した)
- 範囲の中の未追跡の一時ファイル(ID の重複・見出しの無い参照・地図の表の見出しの無い ID): PostToolUse は exit 2 で 3 件を `ファイル:行` つきで出した。`--check` は exit 1。`kn-dev-workflow` の表の語は拾わなかった。CLAUDE.md の編集でも exit 2(作業ツリー全体を調べる)
- 同じ状態での exit 0: `git commit`(未追跡なのでステージには無い)、範囲外の編集(apps/・docs/issues/・タスクの文書・scratchpad)、`git commit-tree`・`git log --grep commit`・`grep "git commit"`・`git merge`、`git commit -m x 2>&1`、閉じの行に `&& git push` のある HEREDOC のコミット(本文に `-a` と行頭の `git mv`)
- 単独でないコミットの exit 2: `git add x && git commit`・`git status; git commit`・`echo x | git commit -F -`・2 行目の `git commit`(1 回目。本文の行頭が `git commit` の HEREDOC も exit 2 だった)
- コードレビュー第 17 回の後、コマンドの分け方を引用符・HEREDOC を解す形に直して流し直した。上の結果はすべて同じで、次が変わった・増えた:
  - 本文の行頭が `git commit` の HEREDOC のコミット: exit 0(誤検知が無くなった)。2 行目の `git push`: exit 0
  - コミットでないコマンドの中の文字列(`cat > f <<'EOF'` の本文の `git add x && git -C … commit`・`echo 'a; git commit -m b'`・`rg "x && git commit -m y" docs/`): exit 0
  - `cd /private/tmp && git commit`: exit 2。kn スキルの無いリポジトリへの `add && commit`: exit 0
  - 引用符つきの `-C` のパス: ステージが壊れた状態で exit 2。引用符の中に `-a` と `;` を含むメッセージ: 作業ツリーだけが壊れた状態で exit 0
  - `grep.column=true`・`color.grep=always` の設定での `--check`: exit 0
  - `bash -n` で構文エラーなし
- コードレビュー第 18 回の後、もう一度直して流し直した。上の結果はすべて同じで、次が増えた(どれも、下の行に `git add . && git commit -m y` を置いたもの。期待は exit 2):
  - `cat <<< "x"`・`# Don't forget to stage`・`echo "a <<b"`・`echo "$((1<<2))"`・`cat > f <<END-X` と本文と `END-X`: どれも exit 2(here-string・コメント・ダブルクォートの中の `<<`・算術式・記号を含む終わりの語で、後ろの行を読み飛ばさない)
  - `git commit -m a && git add docs/x.md && git commit -m b`: exit 2(2 つ目のコミット)
  - `cat > f <<\EOF` と本文の `run a; git commit later` と `EOF`: exit 0(`\EOF` の本文を読み飛ばす)
  - `git commit -m issue#12`: exit 0(語の途中の `#` はコメントではない)
  - `-a` の 4 件・ステージが壊れた状態の 3 件(`-m`・HEREDOC・`-C`)を流し直し、同じ結果
- 一時ファイルを `git add` した後の exit 2: `git commit -m x`(ステージを調べた旨を出す)・`git -C <リポジトリ> commit`(cwd は /private/tmp)・`git -c k=v commit`・`GIT_X=1 git commit`
- 走査の除外: `docs/issues/` とタスクの文書の下の一時ファイルを `git add` しても、コミット・CLAUDE.md の編集・`--check` とも exit 0
- `-a`: 追跡中のファイルを作業ツリーだけで壊すと、`git commit -m x` は exit 0、`-am x`・`-m x -a`・`--all -m x` は exit 2(作業ツリーを調べた旨を出す)。本文に `-a` を含む HEREDOC のコミットは exit 0
- worktree: scratchpad の detached の worktree でステージを壊すと `git -C <worktree> commit` は exit 2。メインのリポジトリのコミットは exit 0 のまま
- kn スキルの無いリポジトリ(scratchpad で `git init`)への `git -C … commit`: exit 0
- リポジトリの外の `--check`(`GIT_DIR` を存在しないパスにして再現): 「調べなかった」旨を出して exit 1
- jq が無いとき: コードを読んで、`systemMessage` を stdout に出して exit 0 になることを確かめた
- 実際のセッション: settings.json に入れた後、コードレビュー第 17 回のレビュアーの Bash(本文に「区切り + git commit」を含む HEREDOC)が、この hook に止められた。PreToolUse が今のセッションで動いていることが分かった(止められたのは #1 の誤検知で、直した)

## 既知の制約・未解決の疑問

- ID の自動チェックは、Edit・MultiEdit・Write の直後と、Claude の `git commit` の前にだけ動く。Bash での変更(`git mv`・`rm` など)は、コミットの前まで分からない。ユーザーの編集・コミットと、`git merge`・`rebase`・`cherry-pick`・`revert`・`pull` のコミットは調べない(D21 (b)・D22 (b))。ユーザーの変更は `--check` で確かめる。`git commit <パス>` のようにパスを渡すコミット(`--only`・`-i` も)は、作業ツリーではなくステージした内容を調べる(パスの解釈はしない。D22 (d))。同じコマンドでつないだ `cd x && git commit` は D22 (a) で止まる。コミットとして拾うのは単位の先頭が `git` のものだけで、`env git`・`command git`・`/usr/bin/git`・サブシェル `(git commit)`・`~` を含む `-C` のパス(シェルの展開の前の文字列のまま扱う)・空白を含む引用符つきの `-C` のパス(中身を `Q` に置き換えるので行き先が分からない)はすり抜ける(グローバルの CLAUDE.md の作法どおり git を前置きなしで書き、パスをリテラルの絶対パスで書けば起きない)。コマンドの分け方が解すのは、引用符・エスケープの 1 文字・HEREDOC(`<<`・`<<-`)・here-string・コメントだけで、`$( … )` の入れ子の中の区切りは外と同じに区切り、ダブルクォートの中に `$(` と `$((` が混ざると HEREDOC を見ない。引用符の外の算術式の `<<`(`echo $((1<<2))`)と、ダブルクォートの中で `$( … )` が閉じた後の `<<`(`echo "$(date) <<x"`)は HEREDOC の始まりと取り違え、後ろの行を読み飛ばす(後ろの行のコミットを見落とす)。行末の `\`(行の継続)は解さず、そこで単位を区切る(`git commit \` の次の行の `-a` を拾わない。`FOO=1 \` の次の行の `git commit` を、前に他のコマンドがあるとして止める)。どれも、kn-commit-workflow の形(1 行の `git commit -m "$(cat <<'EOF'` と HEREDOC)では起きない(コードレビュー第 19 回)
- ops-small.md に移る「(D9・D28)」は、過去のタスク(`docs/agent-workflow`)の design.md の D を番号だけで参照しており、どの文書の D か分からない。文面を変えない方針(要件 2)なので、本タスクでは直さない

## レビュー指摘と対応

### レビュー第 1 回(2026-12-14、ドキュメント)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | SKILL.md の実行手順 3 は 1 か所の置き換えでは直せない | 「変更するもの」の SKILL.md の行に、手順ごとの直し方を書いた | 対応済み |
| 2 | 段階の名前 → ファイルの対応が無いと、他のスキルの参照を辿れない | SKILL.md に「段階とファイルの対応」を置くことにし、「変えないもの」の根拠にした | 対応済み |
| 3 | playbook から別の playbook・SKILL.md への参照の扱いが無い | 技術的判断に書き換え先を挙げ、ops-small.md の「読むファイル」に ops.md の検証の箇条を入れることにした | 対応済み |
| 4 | 運用ルートの「対象」の段落の移し先が曖昧 | 1 文目は ops.md、2 文目以降と箇条書きは SKILL.md と書き分けた | 対応済み |
| 5 | 検証方法 1 が書かれたとおりには実行できない | ファイル単位で連結して diff し、移動の塊を目で照らし合わせる方法に書き直した。awk / sed を使わないことを明記した | 対応済み |
| 6 | 検証方法 2 の grep が広すぎる | 2 本の絞った grep にし、名前の参照の照合を検証方法 3 に足した | 対応済み |
| 7 | 「変えないもの」に kn-task-docs/SKILL.md と kn-code-review/references/rules.md が無い | 足して、参照しているファイルをすべて挙げた | 対応済み |
| 8 | 表題の扱いが無い | 節の移し先の表に足した | 対応済み |
| 9 | verify.md の「バグ修正の再現」に何を入れるかが無い | 「変更するもの」に、D4 の対象・手順 1〜3・通常のフローの除外と、implement.md への参照を書いた | 対応済み |
| 10 | 「(D9・D28)」がどの文書の D か分からない | 文面を変えない方針なので、既知の制約に残した | 対応見送り(要件 2) |
| 11 | kn-task-docs に「再現の手順」を足すのは design.md に無い | 未決事項としてユーザーに確認し、D5 で足すことに決まった | 対応済み |
| 12 | ルートを選ぶのに ops-small.md の「仕様の変更として扱うもの」が要る | 未決事項としてユーザーに確認し、D6 で SKILL.md に移すことに決まった | 対応済み |
| 13 | design.md に「前提」が無い | design.md の冒頭に「前提: なし」を足した | 対応済み |

### レビュー第 2 回(2026-12-14、ドキュメント。D5・D6 の反映後)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | SKILL.md の変更に、ルートごとに読むファイルの表が無い | SKILL.md の変更に (5) として足し、検証方法 3 の名前を合わせた | 対応済み |
| 2 | 実行手順 3 の前置きと「参照」の分担の書き換えが漏れている | (1)・(3) に足した | 対応済み |
| 3 | SKILL.md に移す箇条の「ここで扱う」の指す先が無くなる | 参照の書き換え先に足し、「文面は変えない」の例外に指示語を含めた | 対応済み |
| 4 | 「文面は変えない」の例外が「変更するもの」・検証方法 1 と食い違う | 例外の列挙をそろえた | 対応済み |
| 5 | 検証方法 1 で SKILL.md の既存の部分が追加として出る | 比べる元を main の SKILL.md と rules.md の連結にした | 対応済み |

### レビュー第 3 回(2026-12-14、コード)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | 再現の手順を impl.md に書くと、受け入れテストのコマンドや出力が kn-implementer に渡りうる | ユーザーに確認し、D7 で決定。verify.md の「バグ修正の再現」に、受け入れ要件を引用しない断りと「受け入れテストで失敗を確認」とだけ書くことを足した | 対応済み |
| 2 | ops-small.md の「読むファイル」が ops.md の「検証:」の箇条だけに絞られ、フローの検証とユーザーへの確認依頼が外れる | 表の行に、ops.md のフローの「検証」と「ユーザーの環境でしか確かめられない確認」の箇条を足した | 対応済み |
| 3 | normal.md の対象が「新しく始めるタスク」に限られ、既存タスクの仕様の変更や他のルートから戻したタスクが外れる | 対象に両方を足し、SKILL.md の「実行手順」も示した | 対応済み |
| 4 | SKILL.md の「参照」と「実行手順」で、common.md とルートの判断の順が逆 | 実行手順を design.md の読む順(ルートを決める → common.md → playbook)に合わせた | 対応済み |
| 5 | 検証の結果 1 に、common.md の指示語と SKILL.md の導入文の変更が漏れている | 検証の結果 1 に足した | 対応済み |
| 6 | ファイルをまたぐパスの基点が説明されていない | SKILL.md の「参照」に、references/ の下のパスは references/ からの相対と 1 行足した | 対応済み |

- lint 化の候補: なし

### レビュー第 4 回(2026-12-14、コード)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | ops.md の「対象の定義で『通常のフロー』に当たる」の指す先が分割で無くなった | SKILL.md の「ルートの判断の基準」を示す形に直し、検証の結果 1 に足した | 対応済み |
| 2 | impl.md の SKILL.md の実行手順の記述が、番号を詰めた実物とずれている | 実物に合わせて書き直した | 対応済み |
| 3 | ops.md の対象に、既存の運用ルートのタスクで仕様の変更を伴う修正が無い | normal.md に合わせて足した | 対応済み |
| 4 | SKILL.md の「参照」の手順 1 が、判断木のある「実行手順」の 2 を示していない | 両方を示す形にした | 対応済み |
| 5 | kn-task-docs の「再現の手順」に D7 の制約が無い | 項目に足した | 対応済み |

- lint 化の候補: なし

### レビュー第 5 回(2026-12-14、コード)

- 指摘なし。第 4 回の 5 件の対応が正しく、新しい食い違いが無いことを確かめた(main との diff、参照切れの grep、見出しの実在)

- lint 化の候補: なし

### レビュー第 6 回(2026-12-14、ドキュメント。D8〜D10 の反映後)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | design.md の「段階とルートの名前は変えない」が D8 と矛盾する | ユーザーに確認し、D13 で「ID を付けた後は変えてよい」に改めた。旧内容は変更履歴に残した | 対応済み |
| 2 | 要件 2 の例外と common.md の注記に、要件 5 の変更が無い | design.md の要件 2 と構成の注記に足した | 対応済み |
| 3 | 規約の「名前は添えない」「概念としての使用はそのまま」が D に無い | ユーザーに確認し、D11・D12 で決めた。判定の例を規約に足した | 対応済み |
| 4 | 「変えないもの」が ID の置き換えの対象と矛盾する | 「項目 1〜3 の時点。項目 5 で ID に置き換える」と範囲を限った | 対応済み |
| 5 | 技術的判断の参照の書き方が新しい規約と矛盾する | 同じく項目 1〜3 の時点の書き方と明記した | 対応済み |
| 6 | 「文面は変えない」の例外と検証方法 1 に D8〜D10 の変更が無い | 項目 5 の変更を足し、検証方法 1 は項目 1〜3 の時点(29e55f2)の確認だと限定した | 対応済み |
| 7 | kn-commit-workflow の SKILL.md → rules.md の参照が漏れている | 「ルールから外れる必要がある場合」に ID を付け、置き換える参照に足した | 対応済み |
| 8 | kn-doc-reviewer.md 12 行目の参照と「3 文書の役割」が漏れている | ID と置き換える参照に足した | 対応済み |
| 9 | kn-code-reviewer.md 12・18 行目の参照と「6 つの観点」「指摘しないもの」が漏れている | ID と置き換える参照に足した | 対応済み |
| 10 | ops-small.md の ops.md の「フロー」と箇条への参照の書き方が無い | D11 の「ID の後に「」で添える」で `[kn-dev-route-ops] の「…」` と書く(第 7 回の #1 で、「フロー」は小見出しの ID `kn-dev-route-ops-flow` で指す形に改めた) | 対応済み |
| 11 | 節の中の箇条・語句を指す参照の書き方が無い | D11 で決め、規約に例を足した | 対応済み |
| 12 | SKILL.md 49 行目の「kn-task-docs の配置」が漏れている | kn-dev-workflow の行に足した | 対応済み |
| 13 | 置き換え漏れの grep が「」の形しか拾わない | 「」の無い形とスキル名の後の参照を拾う grep を足した | 対応済み |
| 14 | `kn-dev-spec-change`・`kn-dev-heading-ids` の参照元が無い | `kn-dev-spec-change` は ops-small.md の対象から指すことにした。`kn-dev-heading-ids` は外した | 対応済み |
| 15 | `ac` の理由がパスの判定に限られていて不正確 | hook がコマンドの `acceptance` でも止め、ID を探せなくなるためと直した | 対応済み |
| 16 | 検証の範囲に docs/ の恒久的な文書が入っていない | 終わったタスクの文書を除外する形で docs/ 全体を範囲にした | 対応済み |
| 17 | `sort -u` とパイプの扱いが不明 | パイプでつながず、git grep の出力を目で照らし合わせると明記した | 対応済み |

### レビュー第 7 回(2026-12-14、ドキュメント。D11〜D13 の反映後)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | design.md の例(親の ID +「番号・参照」)が、小見出しに ID を付ける計画と食い違う。ID の無い小見出し(ops.md の「フロー」、kn-task-docs の「書き方」)が参照されている | ユーザーに確認し、D14 で小見出しにも ID を付けることにした。design.md の例を、見出しではない箇条を指すものに差し替えた。`kn-dev-route-ops-flow`・`kn-docs-adr-writing` を足した。playbook の「読むファイル」は一般的な言及なので付けない | 対応済み |
| 2 | 規約が本タスクの検証方法 4 を指していて、grep のコマンドが規約に残らない | common.md の規約に grep のコマンドそのものを書くと明記し、検証方法 4 はそれに本タスクの除外を足すものとした | 対応済み |
| 3 | kn-code-review/SKILL.md 25 行目と kn-code-reviewer.md の description の「6 観点」が漏れている | 置き換える参照に足した | 対応済み |
| 4 | 番号を「」無しで書く例が D11 に無い | ユーザーに確認し、D15 で番号は「」無しと決めた | 対応済み |
| 5 | 「〜で使う」が design.md の列挙に無い | D15 で列挙は例示とし、design.md にも「〜で使う、など」と書いた | 対応済み |
| 6 | 「レビュー第 6 回」が「理解度チェック」の子になっている | 理解度チェックの節を末尾に移した | 対応済み |
| 7 | 項目 5 と構成の見出しが D8〜D10 のまま。design.md のレビューの回の数え方が impl.md と違う | D8〜D15 に直した。design.md の決定事項の前文に impl.md の回の番号を添えた | 対応済み |

### レビュー第 8 回(2026-12-14、ドキュメント。D14・D15 の反映後)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | 検証方法 4 と技術的判断の D の範囲が D8〜D13 のまま | D8〜D17 に直し、小見出しへの ID の追加(D14)を明記した | 対応済み |
| 2 | kn-code-review 32 行目の「書き方」は一般名詞で、小見出しの「書き方」を指していない | `kn-docs-adr-writing` を外し、32 行目は `[kn-docs-adr]` で指すと明記した | 対応済み |
| 3 | 箇条を、どの見出しの ID で指すかが決まっていない | ユーザーに確認し、D16 でいちばん近い見出しの ID と決めた。例を `[kn-dev-route-ops-flow]` に直した | 対応済み |
| 4 | playbook の「読むファイル」に ID を付けない扱いが D に無い | ユーザーに確認し、D17 で概念として扱うと決めた | 対応済み |

### レビュー第 9 回(2026-12-14、ドキュメント。D16・D17 の反映後)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | SKILL.md の「common.md(…周回の上限・エスカレーション・進行報告)」のような中身の紹介が、検証方法 4 の分類のどれにも入らない | ユーザーに確認し、D18 で概念として扱うと決めた。規約と検証方法 4 の分類に足した。この追記と D19 の後のドキュメントレビューは、ユーザーの判断で省いた(コードレビューで実物と照合する) | 対応済み |

### レビュー第 10 回(2026-12-14、コード。項目 5)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | SKILL.md の「references/ の下のパスは相対」の 1 文が消えた(要件 2) | 元の文を戻し、ID の説明は別の段落にした | 対応済み |
| 2 | kn-task-docs rules.md 197・204・219 の「5a で」「4 で直した」が ID になっていない | `[kn-dev-step-adr]`・`[kn-dev-step-implement]` にした | 対応済み |
| 3 | 規約に、別ファイルの段階を番号で指す参照の扱いが無く、grep でも拾えない | 規約の「参照の書き方」に足し、確かめ方に「grep で拾えないものは目で確かめる」を足した。番号の参照を広く探す grep で、ほかに漏れが無いことを確かめた | 対応済み |
| 4 | SKILL.md の実行手順 2 の同じファイルの中の参照を書き換えていた | 元の文面に戻した | 対応済み |
| 5 | SKILL.md の実行手順 4 に参照を足していた(D12) | 外した | 対応済み |
| 6 | kn-code-reviewer.md の description の「6 観点」は説明で、読む先の指示ではない。12 行目は D18 に近い | description は「6 観点」に戻した。12 行目は「ここに従う」という指示なので ID のままにする(D19) | 対応済み |
| 7 | SKILL.md の見出しを探す grep が参照の行も返す | `^#+ .*\[…\]` の形にした | 対応済み |
| 8 | 定義の一意の grep が hook・スクリプトのコメントも拾いうる。範囲の除外の例が無い | pathspec を `'.claude/**/*.md'` にし、除外の例を添えた | 対応済み |
| 9 | ファイルの地図の ID は `[ ]` が無く、grep で確かめられない | 確かめ方に、地図の ID は目で確かめると足した。地図は ID とパスの対応表なので、本文の参照と区別するためにバッククォートのままにする(D19) | 対応済み |

- lint 化の候補: なし

### レビュー第 11 回(2026-12-14、コード。項目 5)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | kn-task-docs rules.md 197 の出典から 5a が消えた | `([kn-dev-step-ac-test]・[kn-dev-step-adr])` に戻した | 対応済み |
| 2 | ops-small.md のフロー図の「検証(運用ルートと同じ)」は読む先を示す参照 | `[kn-dev-route-ops-flow]` にした | 対応済み |
| 3 | normal.md の「4〜6 は…4 に戻る」は別ファイルの段階を指すか迷う | 同じファイルのフロー図の番号を指すので、そのままにする(D19) | 対応済み |
| 4 | kn-commit-workflow rules.md 97 でルート名まで ID にしている | ルート名は分類としての概念(D12)なので元の文字に戻し、段階の番号だけ ID にした | 対応済み |
| 5 | 計画表の kn-code-reviewer.md の行に description の「6 観点」が残る | 外した | 対応済み |
| 6 | 検証方法 4 の pathspec が規約と違う。規約の範囲に進行中のタスクの文書が入る | pathspec を `'.claude/**/*.md'` にそろえた。規約の範囲は、タスクの文書を終わったものも進行中のものも除くと書いた | 対応済み |

- lint 化の候補: なし

### レビュー第 12 回(2026-12-14、コード。項目 5)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | impl.md の規約の範囲の記述が、第 11 回 #6 で変えた common.md と食い違う | common.md に合わせた | 対応済み |
| 2 | 計画表の kn-task-docs rules.md の行に 204・219 行目が無い | 足した | 対応済み |

- lint 化の候補: なし
- スキル・エージェント定義・hook・docs の実物への指摘は 0 件。残りの 2 件は impl.md の記述だけで、実物と照らして直したので、これでレビューを閉じる

### レビュー第 13 回(2026-12-18、ドキュメント。D20 の反映後)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| A-1 | コミットの前に何を調べるか(作業ツリー / ステージ)が design.md に無い | ユーザーに確認し、D21 (a) で「コミットされる内容」に決まった。構成の「調べるもの」に書いた | 対応済み |
| A-2 | 止まるのは Claude のコミットだけで、「壊れたまま残らない」が言い過ぎ | ユーザーに確認し、D21 (b) で Claude のコミットだけに決まった。design.md の仕様に明記した | 対応済み |
| A-3 | jq が無いと、matcher が Bash なのですべての Bash が止まる | ユーザーに確認し、D21 (d) で警告して通すに決まった(手段は第 14 回 S4 で `systemMessage`・exit 0 にした) | 対応済み |
| A-4 | `git -C <パス> commit` でもプロジェクトのディレクトリを調べてしまう | ユーザーに確認し、D21 (c) でコミット先を調べ、kn のスキルが無いリポジトリは調べないに決まった | 対応済み |
| B-1 | 構成「見出しの ID」に「自動チェック(D9。別タスク)」が残っている | 「項目 5 の時点」と断り、D20 の節を示した | 対応済み |
| B-2 | common.md の地図の表の ID の目視と「自動のチェックができるまで」の扱いが無い | common.md の行に、両方の書き換えを明記した | 対応済み |
| B-3 | D20 の選択の理由が技術的判断に無い | 技術的判断に「ID の自動チェック」の項目を足した | 対応済み |
| B-4 | 範囲の判定の基準と、編集の直後に調べるリポジトリが無い | 「調べるもの」に、リポジトリの求め方と相対パスでの判定を書いた | 対応済み |
| B-5 | 検証方法 6 に jq・ステージ・誤検知しないことの確認などが無い | 足した。jq はコードを読んで確かめる | 対応済み |
| B-6 | settings.json の変更が今のセッションに反映されないことがある | 検証方法 6 に、`/hooks` か新しいセッションで確かめることを書いた | 対応済み |
| B-7 | Bash での変更は編集の直後には分からない | 既知の制約に書いた | 対応済み |
| B-8 | D9 の行の決定日と、grep で確かめる範囲 | 改定日を足し、範囲を hook で拾えないものに限った | 対応済み |
| B-9 | 要件 6 の「止める」が編集の直後の仕様と合わない | 「知らせ、壊れたままのコミットを止める」に直した | 対応済み |
| B-10 | 理解度チェックの見出しが書式の外 | 書式どおりにし、補足を表の前の 1 行にした | 対応済み |

### レビュー第 14 回(2026-12-18、ドキュメント。D21 の反映後)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| S1 | 1 つのコマンドで add と commit をつなぐと、add の前のステージを調べてしまう | ユーザーに確認し、D22 (a) で止めて別々に実行するよう伝えることに決まった | 対応済み |
| S2 | merge・rebase などのコミットの扱いが無い | ユーザーに確認し、D22 (b) で対象外に決まった。既知の制約に書いた | 対応済み |
| S3 | grep を消すと、ユーザーの変更を確かめる手段が規約に残らない | ユーザーに確認し、D22 (c) で hook を `--check` で手で流せるようにすることに決まった | 対応済み |
| S4 | exit 1 の stderr はユーザーに見えないことがある | 警告の宛先は D21 (d) でユーザーと決めてあるので、`systemMessage` で exit 0 にした(技術的判断) | 対応済み |
| 5 | `-a` の分岐を確かめられない | 追跡中のファイルを作業ツリーだけで壊し、`-m` と `-am` の結果が分かれることを検証方法 6 に足した | 対応済み |
| 6 | 走査の除外が試されていない | `docs/issues/` とタスクの文書の下に一時ファイルを置く確認を足した | 対応済み |
| 7 | `-a` の判定の対象が曖昧で、HEREDOC の本文で誤って当たりうる | `commit` の区切りの、メッセージの引数より前のオプションに限ると書き、HEREDOC の確認を足した | 対応済み |
| 8 | リポジトリの外のファイルの編集の扱いが無い | rev-parse が失敗したら exit 0 と書き、確認を足した | 対応済み |
| 9 | 技術的判断の「ドキュメントレビュー第 7 回」が impl.md の数え方と違い、記録も無い | 検証方法 6 で確かめると直した | 対応済み |
| 10 | D20 の理由の「壊れたまま残らない」が言い過ぎのまま | 「Claude のコミットに限る」と添えた | 対応済み |
| 11 | D9 の改定の出典が前文に無い | 前文に足した | 対応済み |
| 12 | VM の中での振る舞いが無い | 構成の「調べる時点」に書いた | 対応済み |
| 13 | 先頭の環境変数の代入を飛ばすかが無い | 飛ばすと書き、確認を足した | 対応済み |
| 14 | 項目 7 に D21 が無い | 「D20〜D22」にした | 対応済み |

### レビュー第 15 回(2026-12-18、ドキュメント。D22 の反映後)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| B1 | パスを渡すコミットは、コミットされる内容と違うものを調べる | ユーザーに確認し、D22 (d) で制限として受け入れ、design.md の仕様に明記した | 対応済み |
| B2 | D22 (b) の理由の前提が一部正しくない(`--continue`、ユーザーや GitHub のマージ) | 理由を「`git commit` を通らないコミットは調べない。マージの結果は次の編集・コミットか手で流す確かめで気づく」に直し、`--continue` を対象外に足した | 対応済み |
| B3 | add・rm・mv のほかにもステージを変えるコマンドがある | ユーザーに確認し、D22 (a) を「他のコマンドとつないだら種類を問わず止める」に広げた | 対応済み |
| A1 | メッセージより後の `-a` を見落とす | 値を取るオプションの直後の 1 語だけを除き、行のすべての語から探すことにした。確認を足した | 対応済み |
| A2 | HEREDOC の本文の行頭の git を誤って拾う | D22 (a) の広げ方で、コミットは 1 行目だけ、2 行目以降は本文として扱うことにした。確認を足した | 対応済み |
| A3 | 「構成『ID の自動チェック(D20)』」の名前が古い | 「(D20〜D22)」にした | 対応済み |
| A4 | 要件 6 の出典に D22 が無い | 「D20〜D22」にし、手で流すことを足した | 対応済み |
| A5 | `--check` で調べられなかったときの出力が無い | 「調べなかった」旨を出して exit 1 にした | 対応済み |
| A6 | 第 13 回 A-3 の「exit 1」はユーザーの決定ではない | 第 14 回 S4 で変えた旨を添えた | 対応済み |
| A7 | VM の段落が不正確 | jq は acceptance ガードのために VM にあること、`docs/` の恒久的な文書は VM でも調べることに直した | 対応済み |
| A8 | rm・mv・`;`・worktree の確認が無い | 単独でないコミットの確認と、worktree の確認を足した。rebase などは merge で代表すると書いた | 対応済み |
| A9 | コードフェンスの中の見出しも定義として数える | 技術的判断に書いた | 対応済み |
| A10 | `.gitignore` に従う前提が無い | 技術的判断に書いた | 対応済み |
| A11 | 複数ファイルにまたがる変更の途中で exit 2 が続く | PostToolUse のメッセージに、途中ならそのまま残りを直せばよいことを添えることにした | 対応済み |
| A12 | 前提に ADR-0016 の SessionStart の hook | 変えないので前提に挙げない(レビュアーも「このままでよい」) | 対応見送り |

### レビュー第 16 回(2026-12-18、ドキュメント。第 15 回の反映の確認)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | 行の先頭だけを見ると、`git add x && git commit` などのコミットを見つけられない | 各行を区切った単位ごとに見つけ、1 行目の最初の単位でなければ止める形に直した | 対応済み |
| 2 | コミットの後ろにつないだコマンドは、HEREDOC の閉じの後だと止まらず、design.md の「種類を問わず」と合わない | 1 行目の他の単位は前後を問わず止める。HEREDOC の閉じの後ろだけは見分けられないので、design.md の仕様と既知の制約に例外として書いた(コミットの後に動くので、D22 (a) の理由に当たらない。ユーザーの決定の範囲の中での実装上の例外として Claude が判断) | 対応済み |
| 3 | 既知の制約の `cd` の文が広げる前の前提のまま | 「つないだ `cd` は D22 (a) で止まる」に直した | 対応済み |
| 4 | HEREDOC の確認が「本文として扱う」ことを確かめていない | 閉じの行の後ろの `git push` と、本文の行頭の `git commit`(誤検知)の確認にした | 対応済み |
| 5 | `2>&1` などのリダイレクトまで止める | `>&`・`&>` は区切らないことにし、確認を足した | 対応済み |
| 6 | D22 (a) の理由の「先頭かどうかだけで済む」が直した後の判定と合わない | 「先頭以外にあるか他と並んでいれば止めるだけで済む」に直した | 対応済み |

### レビュー第 17 回(2026-12-18、コード。項目 7)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | 区切りが引用符・HEREDOC の本文を区別せず、コミットでないコマンドまで止まる(レビュアーの Bash が実際に止められた) | コマンドを 1 文字ずつ読み、引用符と HEREDOC の本文の外だけで区切るようにした。D22 (a) を「前のコマンドだけ止める」に絞った(design.md の変更履歴) | 対応済み |
| 2 | 単独かどうかの判定が kn スキルの有無の判定より前で、無関係なリポジトリでも止まる | 前に `cd` が無ければ、先に行き先のリポジトリを求めて kn スキルの有無を見るようにした(D21 (c) に合わせた。Claude の判断) | 対応済み |
| 3 | `grep.column`・`color.grep` の設定で `git grep` の出力が変わり、全部が誤検知になる | `-c` で設定を固定した | 対応済み |
| 4 | `env git`・`command git`・サブシェル・`~` を含む `-C` がすり抜ける | 既知の制約とスクリプトの冒頭の「限界」に書いた | 対応済み |
| 5 | common.md の 2 つの箇条が impl.md の構成に無い | 構成の common.md の行に足した | 対応済み |
| 6 | 2 行目の普通のコマンドは止まらず、design.md の例外と合わない | #1 で「後ろのコマンドは問わない」にしたので、design.md と合った | 対応済み |

- lint 化の候補: なし

### レビュー第 18 回(2026-12-18、コード。項目 7)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | `<<<` を除く判定が 2 文字目の `<` で効かず、後ろの行を読み飛ばして見落とす | `<<<` を見つけたら 3 文字まとめて進めるようにした | 対応済み |
| 2 | コメントのアポストロフィで引用符が始まり、後ろを見落とす | 引用符の外の、語の始まりの `#` から行末を読み飛ばすようにした | 対応済み |
| 3 | ダブルクォートの中の `<<` を、`$(` が無くても HEREDOC とみなす | `$(` の後(`$((` は除く)に限った | 対応済み |
| 4 | 終わりの語の読み方が狭く(`END-X`)、`\EOF` を解さない | 先頭の `\` を外し、空白・引用符・記号の前まで読むようにした | 対応済み |
| 5 | 後ろの 2 つ目の `git commit` を調べない | コミットの単位が 2 つ以上なら止めるようにした(design.md の D22 (a) と変更履歴。Claude の判断) | 対応済み |
| 6 | 空白を含む引用符つきの `-C` のパスは調べずに通る | 既知の制約とスクリプトの「限界」に書いた | 対応済み |
| 7 | 長い 1 行で文字単位の処理が遅い | `commit` の語が無ければ分けずに抜けるようにした | 対応済み |
| 8 | 項目 8 の状態と検証の結果が食い違う | 状態の欄に、確かめたことと残りを書き分けた | 対応済み |
| 9 | 解さない形が既知の制約に無い | 既知の制約に、解す形と解さない形を書いた | 対応済み |

- lint 化の候補: なし
- 実装の戻りは第 17・18 回の 2 回([kn-dev-loop-limit] の上限は 3 回)

### レビュー第 19 回(2026-12-18、コード。項目 7)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | 引用符の外の算術式の `<<` と、ダブルクォートの中で `$( … )` が閉じた後の `<<` を HEREDOC と取り違え、後ろの行を見落とす | ふつうのコマンドでは出にくく(レビュアーも確度 低)、kn-commit-workflow の形では起きないので、既知の制約とスクリプトの「限界」に書いた | 対応見送り(制約として記録) |
| 2 | 行末の `\`(行の継続)を解さない | 同上 | 対応見送り(制約として記録) |
| 3 | スクリプト冒頭の「呼ばれ方」「限界」が実物より狭い | 2 つ目の `git commit`・コメントと、#1・#2 の制約を足した | 対応済み |
| 4 | common.md に 2 つ目の `git commit` で止まることが無い | 足した | 対応済み |

- lint 化の候補: なし
- 前回の指摘はすべて閉じていた。今回の対応はコメントと文書だけで、実装の戻りには数えない。スクリプトの処理への指摘は、制約として記録した 2 件(確度 低)だけなので、これでレビューを閉じる

## 理解度チェック(2026-12-14)

| # | 質問 | 観点 | 回答の要点 | 解説した点 |
|---|---|---|---|---|
| 1 | ルートごとだけでなく段階ごとにもファイルを分けたのはなぜか | なぜこの設計か | 他のルートは通常のフローからの差分なので、ルートごとだけだと通常のフローを常に読むことになる(合格) | — |
| 2 | 軽量ルートで受け入れテストで再現したとき、impl.md に何をどう書くか | 異常系 | 「受け入れテストで失敗」とだけ書く。詳しく書くと受け入れ要件が実装エージェントに渡る(合格) | — |
| 3 | 他のスキルの参照を直さなくてよかったのはなぜか | 影響範囲 | SKILL.md から辿れる(一部) | 前提は、参照が段階・ルートの名前と番号で書かれ、その名前と番号を変えていないこと |
| 3 再 | 「6. レビュー」を「6. コードレビュー」に変えたら参照はどうなるか | 影響範囲 | 完全一致では見つからなくなる。参照している側も直す必要がある(合格) | — |
| 4 | PR レビュー対応で hook のバグを直すとき、どのルートでどのファイルを読むか | どこを見れば挙動が分かるか | ルートの根拠は SKILL.md。ルートは通常のフロー(不合格) | 既存タスクの修正で、仕様が変わらず、hook はアプリのコードではないので「運用ルートの小さな修正」。読むのは common.md → ops-small.md → 再現 → ops.md の検証 → review → commit |
| 4 再 | 既存タスクの PR レビュー対応で apps/ の API のバグを直すとき | どこを見れば挙動が分かるか | 軽量ルート。メインが再現を確かめ、実装エージェントに伝える(合格) | 伝え方は「受け入れ要件違反の旨」ではなく、design.md の言葉と観測された振る舞い |

- ユーザーの判断: 改善を提案(ファイルをまたぐ見出しの参照を、名前と番号ではなく識別子にする)。D8〜D17 として決定し、本タスクの続きで対応する

## 理解度チェック(2026-12-18)

項目 5(見出しの ID)についてのチェック。

| # | 質問 | 観点 | 回答の要点 | 解説した点 |
|---|---|---|---|---|
| 1 | 参照に見出しの名前を添えないのはなぜか | なぜこの設計か | ID は不変だが名前は変わりうる(合格) | — |
| 2 | 見出しを消す・ID を打ち間違えると何が起き、どう気づくか | 異常系 | わからない(不合格) | 参照の先が無くなる。自動では止まらない(D9)。common.md の `git grep` を変更のたびに流して気づく |
| 2 再 | 見出しの ID を打ち間違えたら何が起き、いつ・何で気づくか | 異常系 | 参照が壊れる。止める手段はなく、git grep で自力で気づく(合格) | — |
| 3 | 「6. レビュー」を「6. コードレビュー」に変えたら何を直すか | 影響範囲 | 何も直さなくてよい(合格) | ファイルの地図の段階名は揃えてもよいが、揃えなくても参照は切れない |
| 4 | `[kn-docs-adr-amend]` の読む先をどう見つけるか | どこを見れば挙動が分かるか | その ID で grep する(一部) | ID だけの grep は参照の行も出す。定義は行頭が `#` の見出しの行 |
| 4 再 | ID で grep して十数件出たとき、どれが読む先か | どこを見れば挙動が分かるか | 行頭が `#` で、ID が行末にある行に絞る(合格) | — |

- ユーザーの判断: 改善を提案(ID に触る変更をしたら hook で検知して止める)。D20 として決定し、本タスクの続きで対応する(項目 7)

項目 7(ID チェックの hook)についてのチェック。

| # | 質問 | 観点 | 回答の要点 | 解説した点 |
|---|---|---|---|---|
| 1 | `git add x && git commit` を、壊れていなくても止めるのはなぜか | なぜこの設計か | コミット対象を確実に調べるため(一部) | hook はコマンド全体の実行の前に 1 回だけ動くので、add の後のステージを見られない |
| 1 再 | add を先に別の Bash で実行すると、なぜ正しく調べられるか | なぜこの設計か | hook が動く時点で、ステージに変更が入っている(合格) | — |
| 2 | ID を変えて参照を 1 つずつ直すとき、途中で何が起きるか | 異常系 | 未変更のものはコミット対象でないので通る(不合格) | 編集の直後は作業ツリーの参照切れを知らせる。ステージには追跡中のすべてのファイルが入っているので、直していない参照でコミットが止まる |
| 2 再 | 2 つ直して add したコミットを、hook は止めるか | 異常系 | 直した箇所は全部直したので止めない(不合格) | ステージは「変えたファイルの一覧」ではなく次のコミットの全体の姿。表で示した |
| 2 再 2 | さらに参照 3 を直して add したら | 異常系 | 止まる。2 件、参照 4・5。それも直せばよい(合格) | — |
| 3 | ユーザーが自分で直してコミットしたら、hook は止めるか | 影響範囲 | 止めない。手で流して確かめる(合格) | — |
| 4 | 「つながっている」と止められたとき、どこを読むか | どこを見れば挙動が分かるか | hook の実装(一部) | 冒頭のコメントの「呼ばれ方」「限界」、impl.md の構成と既知の制約 |
| 4 再 | 行末の `\` で `-a` を続けたら | どこを見れば挙動が分かるか | 限界に当たる形。冒頭のコメントを見る(合格) | 問いの前提(止められる)は誤りで、実際は `-a` を拾わずステージを調べる。ページで訂正した |

- ユーザーの判断: このまま進む。後続として、PR のときに CI でも ID を調べるタスクを GitHub issue にする(D23。#50)
