# 段階: 0. 開始 〜 3. 方針

## 0. 開始 [kn-dev-step-start]

- [kn-docs-layout] に従って文書のディレクトリを作る
- design.md をユーザーと作る。**外から見た契約(API は `openapi.yaml`、画面の操作)をここで決める**
- 既存タスクの再開なら、design.md / acceptance.md(あれば)/ impl.md を読んでから入る
- 今の仕様は `docs/adr/active/README.md` の索引から関連する ADR を読んで確かめる。前のタスクからの申し送りは、開いている issue(`gh issue list`)から関係するものを確かめる。design.md の前提には、関連する決定を ADR の ID で、申し送りを issue の番号で書く([kn-docs-adr]・[kn-docs-handoff])

## 1. 受け入れ要件 [kn-dev-step-ac-doc]

- メインがユーザーとの会話から acceptance.md を起案する(書式は kn-task-docs)
- 各要件に確認方法 ①自動テスト ②Claude が localhost で確認 ③ユーザーの手動確認 を付ける
- kn-doc-reviewer にレビューさせる(毎回新しく起動する。観点: design.md の要件を漏れなく網羅しているか)
- ユーザーに「承認済み」にしてもらう。**承認されるまで 2 に進まない**

## 2. 受け入れテスト [kn-dev-step-ac-test]

- メインが ① の要件をテストにする。対象は外から観測できる振る舞いだけ(API の入出力、画面の操作)。内部構造に依存させない
- 置き場所はパスに `acceptance` を含める(VM の作業場所からの除外と、acceptance ガードの判定に使う)
- 全件が red になることを確認し、**実装の前にコミットする**(テストを変えずに通したことを、後から差分で確かめられるようにする)。このコミットに design.md と acceptance.md も含める。実装を通すために受け入れテストを変えない。例外は、テストの誤りの修正([kn-dev-step-implement] の「実装エージェントがテスト・仕様の誤りを指摘してきたら」)と、[kn-dev-step-adr] での ADR の ID の追加

## 3. 方針 [kn-dev-step-plan]

- メインが impl.md を書く(構成・技術的判断・実装状況)
- kn-doc-reviewer にレビューさせる(毎回新しく起動する。観点: design.md ↔ impl.md)。レビューの指摘を反映したら impl.md をコミットする
