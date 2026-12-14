# 開発フローの playbook 化とバグ修正の再現 — impl.md

- design.md: `docs/workflow-playbooks/design.md`
- ルート: 運用ルート(acceptance.md なし。メインが直接実装する)

## 実装状況

| # | 項目 | 状態 |
|---|---|---|
| 1 | kn-dev-workflow の `references/rules.md` を、SKILL.md・common.md・routes/・steps/ に分ける | 未着手 |
| 2 | バグ修正の再現の手順を足す(verify.md・light.md・ops-small.md) | 未着手 |
| 3 | kn-task-docs を直す(参照の書き換えと D5) | 未着手 |
| 4 | 検証・レビュー・コミット・理解度チェック・PR | 未着手。5a の ADR は、開発の運用の決定でプロジェクトの仕様ではないので作らない |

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
| `.claude/skills/kn-dev-workflow/SKILL.md` | (1)「参照」を読む順(SKILL.md → common.md → playbook → playbook が示す段階のファイル)に書き換える。「関連スキルとの分担も rules.md に書いてある」は「common.md に書いてある」に直す。(5) ルートごとに読むファイルの表を置く(通常のフロー → routes/normal.md、軽量ルート → routes/light.md、運用ルート → routes/ops.md、運用ルートの小さな修正 → routes/ops-small.md)。(2)「段階とファイルの対応」の表を置く(0〜3 → prepare.md、4 と戻し方 → implement.md、5・5a・バグ修正の再現 → verify.md、6 → review.md、7〜10 → finish.md)。他のスキルが段階の名前・番号で参照しているので、ここから 1 回で引けるようにする。(3)「実行手順」: 手順 1 を common.md を読むに、手順 3 の前置きの「判断の基準と例は rules.md の『運用ルート』の対象の定義」を同じ SKILL.md の「ルートの判断の基準」に、手順 3 を「判断したルートの playbook(routes/*.md)の段階を順に進める」に、手順 3 の「仕様の変更を伴う」の基準の参照先を同じ SKILL.md の「ルートの判断の基準」に、手順 4 の「エスカレーション」を common.md に直す。(4)「ルートの判断の基準」の節を足す。description はフローの中身を書いているので変えない |
| `references/routes/*.md` | 冒頭に「読むファイル」として、そのルートで使う段階を `段階の名前 → ファイル` で並べる。段階の並びと、省くもの・ルート固有の扱いは今の rules.md の文面のまま |
| `references/routes/ops-small.md` | 「検証(運用ルートと同じ)」などの運用ルートへの参照を、`routes/ops.md` の該当の箇条への参照にする。冒頭の「読むファイル」に `routes/ops.md` の検証の箇条も入れる |
| `references/steps/verify.md` | 「バグ修正の再現」の節を足す。design.md の「バグ修正の再現(D4)」の対象の定義・手順 1〜3・通常のフローには足さないこと、をすべて入れる。手順 2 は `steps/implement.md` の「実装エージェントへの戻し方」を参照する |
| `references/routes/light.md`・`ops-small.md` | 段階の並びに、バグ修正なら再現を先に行うことを足し、`steps/verify.md` の「バグ修正の再現」を示す |
| `.claude/skills/kn-task-docs/references/rules.md` | 「作る順番」の「判断の基準はそちらの対象の定義」を、kn-dev-workflow の「ルートの判断の基準」に直す。impl.md の「含める内容」に「再現の手順」を足す(D5) |

変えないもの: 次のファイルは kn-dev-workflow を段階・ルートの名前や番号(「4. 実装」「5a. ADR」「6. レビュー」「10. PR」「2・3・7・9」「軽量ルート」など)だけで参照し、`rules.md` のパスを指していない。名前と番号は変えず、SKILL.md の「段階とファイルの対応」から移し先を引けるので、変えない。

- `.claude/agents/kn-code-reviewer.md`・`.claude/agents/kn-implementer.md`
- `.claude/skills/kn-code-review/SKILL.md`・`.claude/skills/kn-code-review/references/rules.md`
- `.claude/skills/kn-commit-workflow/references/rules.md`
- `.claude/skills/kn-task-docs/SKILL.md`(「5a. ADR」)
- `CLAUDE.md`・`.claude/scripts/kn-sandbox.sh`

## 技術的判断

- **ファイルをまたぐ参照の書き方**: `` `steps/implement.md` の「4. 実装」 `` のように、ファイルと見出しを両方書く。同じファイルの中の参照は今の書き方のまま。今の文面で別ファイルへの参照になる主な箇所:
  - 「判断の基準と例は『運用ルート』の対象の定義」(light.md・ops-small.md など)→ `SKILL.md` の「ルートの判断の基準」
  - 「検証(運用ルートと同じ)」「運用ルート・軽量ルートと同じ扱い」(ops-small.md)→ `routes/ops.md` の該当の箇条
  - SKILL.md に移す箇条の「受け入れテストだけの修正…もここで扱う」→「『運用ルートの小さな修正』で扱う」(移した結果、指示語の指す先が変わるため)
  - 「2 の『テストを変えずに通した』」(verify.md)、「4 の『実装エージェントがテスト・仕様の誤りを指摘してきたら』」(prepare.md)、「『実装エージェントへの戻し方』」(review.md・ops.md)、「10 の集計」(review.md)、「手順は 4」(common.md)、「5 の 1」(ops.md)→ それぞれのファイルと見出し
- **バグ修正の再現を verify.md に置く**: 軽量ルートと運用ルートの小さな修正の両方が使い、どちらも verify.md を読むので、1 か所に置ける(二重管理しない)。再現は直す前の確認と直した後の確認の対なので、検証の段階のファイルに置く
- **ルートの判断の基準を SKILL.md に置く**: どのルートでも、最初にルートを選ぶときに要る。routes/ に置くと、ルートを選ぶためにすべての playbook を読むことになる(D6)
- **文面は変えない**: 移すときに文面を書き直さない(要件 2)。変えるのは次だけ: 表題と見出しの階層、ファイルをまたぐ参照になった箇所と指す先が変わった指示語、各 playbook の「対象」と「読むファイル」、SKILL.md の「参照」「実行手順」「ルートごとに読むファイル」「段階とファイルの対応」「ルートの判断の基準」、D4(バグ修正の再現)、D5(kn-task-docs)

## 検証方法

awk / sed などで節を切り出さない(グローバルの CLAUDE.md の禁止事項)。

1. 移し漏れ・書き換えの確認: main の SKILL.md と rules.md を `git show` で連結したものと、分けた後のファイル(SKILL.md・common.md・routes/*.md・steps/*.md)を `cat` で連結したものを `diff` で比べる。移動として出る塊を目で照らし合わせ、差分が技術的判断の「文面は変えない」に挙げたものだけであることを確かめる
2. 参照切れの確認: `git grep -n "kn-dev-workflow/references/rules.md"` と、`.claude/skills/kn-dev-workflow` の下での `git grep -n "rules.md"` がどちらも 0 件であること
3. 「変えないもの」が名前・番号で参照している段階とルート(「4. 実装」「5a. ADR」「6. レビュー」「10. PR」「軽量ルート」など)が、SKILL.md の「段階とファイルの対応」と「ルートごとに読むファイル」から引けること。各 playbook の「読むファイル」と、ファイルをまたぐ参照の見出しが実在することを `grep -n` で確かめる
4. コードに触れないので、lint / check-types / build は流さない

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
