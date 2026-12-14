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
| 5 | 見出しの ID(D8〜D17): 規約を書き、見出しに ID を付け、ファイルをまたぐ参照を ID に置き換える | 未着手 |
| 6 | 5 の検証・レビュー・コミット・理解度チェック・PR | 未着手。5a の ADR は、開発の運用の決定でプロジェクトの仕様ではないので作らない |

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
- 参照している ID が定義されているかは、自動チェック(D9。別タスク)ができるまで、`git grep` で確かめる。common.md の規約に、定義の一意・参照先の実在・置き換え漏れを確かめる `git grep` のコマンドそのものを書く(範囲は `.claude CLAUDE.md docs`。終わったタスクの文書は除く)。本タスクの検証方法 4 は、そのコマンドに本タスクの文書の除外を足して流す
- ファイルの地図(SKILL.md の「ルートごとに読むファイル」「段階とファイルの対応」、各 playbook の「読むファイル」)は、ID とファイルのパスを並べる。ID からファイルを引く索引になる

**ID を付ける見出し:** ファイルをまたいで参照される見出し。

| スキル | 見出し → ID |
|---|---|
| kn-dev-workflow(SKILL.md) | 実行手順 → `kn-dev-procedure`、ルートの判断の基準 → `kn-dev-route-criteria`、仕様の変更として扱うもの → `kn-dev-spec-change`(ops-small.md の対象が指す) |
| kn-dev-workflow(common.md) | 周回の上限 → `kn-dev-loop-limit`、エスカレーション → `kn-dev-escalation`、進行報告 → `kn-dev-progress`(新しく足す「見出しの ID と参照」は、ファイルをまたいで参照されないので付けない) |
| kn-dev-workflow(routes/ の各ファイルの表題) | `kn-dev-route-normal`・`kn-dev-route-light`・`kn-dev-route-ops`・`kn-dev-route-ops-small`。ops.md の「フロー」→ `kn-dev-route-ops-flow`(ops-small.md が指す)。各 playbook の「読むファイル」は、SKILL.md が全 playbook に共通の見出しとして一般的に言及しているだけなので付けない(D17) |
| kn-dev-workflow(steps/) | 0 → `kn-dev-step-start`、1 → `kn-dev-step-ac-doc`、2 → `kn-dev-step-ac-test`、3 → `kn-dev-step-plan`、4 → `kn-dev-step-implement`、実装エージェントへの戻し方 → `kn-dev-step-return`、5 → `kn-dev-step-verify`、5a → `kn-dev-step-adr`、バグ修正の再現 → `kn-dev-step-repro`、6 → `kn-dev-step-review`、7 → `kn-dev-step-commit`、8 → `kn-dev-step-manual-check`、9 → `kn-dev-step-quiz`、10 → `kn-dev-step-pr` |
| kn-task-docs(rules.md) | 配置 → `kn-docs-layout`、3 文書の役割 → `kn-docs-roles`、acceptance.md → `kn-docs-ac`、ADR → `kn-docs-adr`、番号・参照 → `kn-docs-adr-numbering`、既存の ADR に影響・制約を足すとき → `kn-docs-adr-amend`、後続への申し送り → `kn-docs-handoff`、ドキュメントレビューの契機 → `kn-docs-review-triggers`、design.md ↔ impl.md レビューの観点 → `kn-docs-impl-review-points` |
| kn-code-review(rules.md) | 読むもの → `kn-review-inputs`、6 つの観点 → `kn-review-points`、指摘しないもの → `kn-review-exclusions`、出力形式 → `kn-review-output`(出力形式の中のテンプレートの見出しには付けない) |
| kn-commit-workflow(rules.md) | ルールから外れる必要がある場合 → `kn-commit-exceptions` |

ID の `ac` は acceptance の略。acceptance ガード hook は、パスと Bash のコマンドに `acceptance` を含むと止める。ID に入れると、実装エージェントがその ID を `git grep` で探せなくなるので入れない。

**ID に置き換える参照(ファイルをまたぐもの):**

| ファイル | 置き換える参照 |
|---|---|
| `.claude/agents/kn-code-reviewer.md` | description の「kn-code-review の 6 観点」と「6. レビュー」・軽量ルート・運用ルート・運用ルートの小さな修正、12 行目の「観点・指摘しないもの・出力形式」、18 行目の「6 観点」「出力形式」 |
| `.claude/agents/kn-doc-reviewer.md` | 「ドキュメントレビューの契機」(description)、12 行目の「3 文書の役割」「acceptance.md」「design.md ↔ impl.md レビューの観点」、25 行目の「design.md ↔ impl.md レビューの観点」 |
| `.claude/agents/kn-implementer.md` | description の「4. 実装」と軽量ルート |
| `.claude/hooks/acceptance-guard.sh` | コメントの「acceptance.md」節 |
| `.claude/scripts/kn-sandbox.sh` | コメントの「4. 実装」 |
| `.claude/skills/kn-code-review/SKILL.md` | TRIGGER の段階とルート、rules.md の「読むもの」「6 観点」(25 行目)「出力形式」 |
| `.claude/skills/kn-code-review/references/rules.md` | 5 行目の段階とルート、32 行目の「ADR」(括弧の中は ADR の節の複数の小見出しにまたがるので `[kn-docs-adr]` で指す)・5a・4 |
| `.claude/skills/kn-commit-workflow/SKILL.md` | 27 行目の「ルールから外れる必要がある場合」 |
| `.claude/skills/kn-commit-workflow/references/rules.md` | 97 行目の段階の番号とルート、140 行目の PR 作成時 |
| `.claude/skills/kn-task-docs/SKILL.md` | rules.md の「配置」「ドキュメントレビューの契機」「ADR」、kn-dev-workflow の「5a. ADR」 |
| `.claude/skills/kn-task-docs/references/rules.md` | 35・116・133・167・197・220・236 行目の kn-dev-workflow への参照 |
| `.claude/skills/kn-dev-workflow/` の各ファイル | ファイルをまたぐ参照すべて: `steps/…` の「…」、`SKILL.md` の「…」、`routes/ops.md` の箇条、kn-task-docs の「…」と SKILL.md 49 行目の「kn-task-docs の配置」、common.md の周回の上限・進行報告の段階の番号(「4 に戻った」「検証(5)」「レビュー(6)」「4〜6 の周回」)、steps/ の「4 に戻す」「7 に進まない」など別ファイルの段階を指す番号、ops-small.md・ops.md の「周回の上限」「進行報告」、各 playbook の他のルートへの「〜に戻す・移す」 |
| `docs/adr/README.md`・`docs/operations/external-settings.md` | kn-task-docs の「ADR」の節 |

置き換えないもの: 終わったタスクの文書(`docs/issues/`・`docs/adr-management/`・`docs/agent-workflow/`)は経緯の記録なので直さない。スキル名だけの参照(「kn-task-docs に従う」など)はスキルの名前が識別子なのでそのまま。

## 技術的判断

- **ファイルをまたぐ参照の書き方(項目 1〜3 の時点。項目 5 で ID に置き換える。D11)**: `` `steps/implement.md` の「4. 実装」 `` のように、ファイルと見出しを両方書く。同じファイルの中の参照は今の書き方のまま。今の文面で別ファイルへの参照になる主な箇所:
  - 「判断の基準と例は『運用ルート』の対象の定義」(light.md・ops-small.md など)→ `SKILL.md` の「ルートの判断の基準」
  - 「検証(運用ルートと同じ)」「運用ルート・軽量ルートと同じ扱い」(ops-small.md)→ `routes/ops.md` の該当の箇条
  - SKILL.md に移す箇条の「受け入れテストだけの修正…もここで扱う」→「『運用ルートの小さな修正』で扱う」(移した結果、指示語の指す先が変わるため)
  - 「2 の『テストを変えずに通した』」(verify.md)、「4 の『実装エージェントがテスト・仕様の誤りを指摘してきたら』」(prepare.md)、「『実装エージェントへの戻し方』」(review.md・ops.md)、「10 の集計」(review.md)、「手順は 4」(common.md)、「5 の 1」(ops.md)→ それぞれのファイルと見出し
- **バグ修正の再現を verify.md に置く**: 軽量ルートと運用ルートの小さな修正の両方が使い、どちらも verify.md を読むので、1 か所に置ける(二重管理しない)。再現は直す前の確認と直した後の確認の対なので、検証の段階のファイルに置く
- **ルートの判断の基準を SKILL.md に置く**: どのルートでも、最初にルートを選ぶときに要る。routes/ に置くと、ルートを選ぶためにすべての playbook を読むことになる(D6)
- **文面は変えない**: 移すときに文面を書き直さない(要件 2)。変えるのは次だけ: 表題と見出しの階層、ファイルをまたぐ参照になった箇所と指す先が変わった指示語、各 playbook の「対象」と「読むファイル」、SKILL.md の「参照」「実行手順」「ルートごとに読むファイル」「段階とファイルの対応」「ルートの判断の基準」、D4(バグ修正の再現)、D5(kn-task-docs)。項目 5 では、これに加えて D8〜D17 の変更(見出しへの ID の追加(小見出しを含む。D14)、common.md の「見出しの ID と参照」、ファイルの地図への ID の追加、参照の ID への置き換え)を行う。検証方法 1 は項目 1〜3 の時点(コミット 29e55f2)の確認で、項目 5 は検証方法 4 で確かめる

## 検証方法

awk / sed などで節を切り出さない(グローバルの CLAUDE.md の禁止事項)。

1. 移し漏れ・書き換えの確認: main の SKILL.md と rules.md を `git show` で連結したものと、分けた後のファイル(SKILL.md・common.md・routes/*.md・steps/*.md)を `cat` で連結したものを `diff` で比べる。移動として出る塊を目で照らし合わせ、差分が技術的判断の「文面は変えない」に挙げたものだけであることを確かめる
2. 参照切れの確認: `git grep -n "kn-dev-workflow/references/rules.md"` と、`.claude/skills/kn-dev-workflow` の下での `git grep -n "rules.md"` がどちらも 0 件であること
3. 「変えないもの」が名前・番号で参照している段階とルート(「4. 実装」「5a. ADR」「6. レビュー」「10. PR」「軽量ルート」など)が、SKILL.md の「段階とファイルの対応」と「ルートごとに読むファイル」から引けること。各 playbook の「読むファイル」と、ファイルをまたぐ参照の見出しが実在することを `grep -n` で確かめる
4. 見出しの ID(D8〜D17)。範囲は `.claude CLAUDE.md docs ':!docs/issues' ':!docs/adr-management' ':!docs/agent-workflow' ':!docs/workflow-playbooks'`(以下「範囲」)。どれも `git grep` を単独で実行し、パイプでつながない(並べ替えなどの加工はせず、出力を目で照らし合わせる):
   - 定義の一意: `git grep -n -E "^#+ .*\[kn-[a-z0-9-]+\]$" -- .claude` で ID 付きの見出しを一覧し、同じ ID が 2 回出ないこと
   - 参照先の実在: `git grep -n -o -E "\[kn-[a-z0-9-]+\]" -- <範囲>` で使われている ID を一覧し、それぞれが定義の一覧にあること
   - 置き換え漏れ(「」の形): `git grep -n -E "(kn-dev-workflow|kn-task-docs|kn-code-review|kn-commit-workflow|rules\.md|SKILL\.md|steps/|routes/)[^。]*の「" -- <範囲>` のヒットが、ファイルの地図とスキル名だけの参照を除いて 0 件であること
   - 置き換え漏れ(「」の無い形): `git grep -n -E "周回の上限|エスカレーション|進行報告|実装エージェントへの戻し方|バグ修正の再現|ルートの判断の基準|[0-9]+a?\. (開始|受け入れ|方針|実装|検証|ADR|レビュー|コミット|動作確認|理解度|PR)|軽量ルート|運用ルート|通常のフロー|[0-9]・[0-9]|の [0-9]+a? |に戻|該当節|観点|出力形式|指摘しないもの" -- <範囲>` の各ヒットを、同じファイルの中の参照・概念としての使用(D12・D17・D18)・ID の付いた見出しそのもの、のどれかとして説明できること。あわせて `git grep -n -E "kn-(dev-workflow|task-docs|code-review|commit-workflow)( スキル)?の" -- <範囲>` で、スキル名の後の参照を一覧して確かめる
5. コードに触れないので、lint / check-types / build は流さない

## 検証の結果(2026-12-14)

1. diff: 差分は、移動した塊(同じ文面)と、表題・見出しの階層、ファイルをまたぐ参照の書き換え、指示語の書き換え(「もここで扱う」、common.md の「このファイルは」→「kn-dev-workflow は」、ops.md の「対象の定義で」→「`SKILL.md` の『ルートの判断の基準』で」)、SKILL.md の「仕様の変更として扱うもの」の導入文、各 playbook の「対象」と「読むファイル」、SKILL.md の「参照」「実行手順」「ルートごとに読むファイル」「段階とファイルの対応」「ルートの判断の基準」、D4 の追加だけだった
2. 参照切れ: `kn-dev-workflow/references/rules.md` のヒットは、終わったタスクの文書(`docs/adr-management/impl.md`)と本タスクの impl.md だけ。どちらも経緯の記録なので直さない。`.claude/skills/kn-dev-workflow` の下の `rules.md` は 0 件
3. 見出し: playbook と SKILL.md が示す見出し(段階 0〜10・5a・実装エージェントへの戻し方・バグ修正の再現・ルートの判断の基準・仕様の変更として扱うもの)と、ops.md の「検証:」の箇条がすべて実在する

## 既知の制約・未解決の疑問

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
