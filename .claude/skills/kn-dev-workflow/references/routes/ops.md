# ルート: 運用ルート [kn-dev-route-ops]

**対象:** 新しく始めるタスクのうち、スキル・hook・設定・ドキュメントの変更で、アプリのコード・振る舞いに触れないもの(既存タスクの中で出た小さな修正は、[kn-dev-route-light] か [kn-dev-route-ops-small] で扱う)。既存の運用ルートのタスクの中で仕様の変更を伴い、アプリのコード・振る舞いに触れない修正もここで扱う。判断の基準と例は [kn-dev-route-criteria] と [kn-dev-procedure]。

## 読むファイル

| 段階 | ID | ファイル |
|---|---|---|
| 0. 開始 / 3. 方針 | `kn-dev-step-start` / `kn-dev-step-plan` | `steps/prepare.md` |
| 検証(5. 検証の 1 を使う場合) | `kn-dev-step-verify` | `steps/verify.md` |
| 5a. ADR | `kn-dev-step-adr` | `steps/verify.md` |
| 6. レビュー | `kn-dev-step-review` | `steps/review.md` |
| 7. コミット / 9. 理解度チェック / 10. PR | `kn-dev-step-commit` / `kn-dev-step-quiz` / `kn-dev-step-pr` | `steps/finish.md` |

## フロー [kn-dev-route-ops-flow]

```
0. 開始(design.md。issue にしないタスクは docs/<slug>/)
→ 3. 方針(impl.md。kn-doc-reviewer のレビューあり。レビューを反映したら design.md と impl.md をコミットする)
→ メインが直接実装する
→ 検証(hook ならテストケースを流す、など対象に合わせて。方法を impl.md に残す)
→ 5a. ADR
→ 6. レビュー(kn-code-reviewer)
→ 7. コミット → 9. 理解度チェック → 10. PR
```

- 省くのは、受け入れ要件(1)・受け入れテスト(2)・動作確認(8)。隠す受け入れ要件が無いので、実装は委譲しない
- ユーザーの環境でしか確かめられない確認(グローバル設定の変更など)が要るときは、impl.md の検証方法に「ユーザーに確認を依頼」と書き、コミット後に依頼する
- 完了条件は design.md の要件・決定事項。kn-code-reviewer にも acceptance.md が無いことを伝え、design.md と照合させる
- 検証: リポジトリの設定・ツール設定(tsconfig・lint の設定・package.json の scripts など)かテストコードに触れる場合は、[kn-dev-step-verify] の 1(`bun run lint` / `bun run check-types`)と `bun run build` も実行する。テスト基盤が入った後(Phase 3 から)は、触れた範囲によらず、単体テストと受け入れテストを毎回実行する
- メインが author になるので、コードレビューは必ず kn-code-reviewer に渡す(セルフレビューで代えない)
- 検証の未達・レビューの指摘で戻るときは、メインが直接直す。[kn-dev-step-return] の言い換えは要らない。[kn-dev-progress] の「lint / テスト / ② の結果」は、impl.md に残した検証方法の結果に置き換える(レビュー指摘の件数はそのまま報告する)
- 理解度チェックは省かない(issue にしないタスクでは、タスクごとに 1 回)
- アプリのコード・振る舞いに触れる([kn-dev-route-criteria] で「通常のフロー」に当たる)と分かった時点で、[kn-dev-route-normal](小さな修正なら [kn-dev-route-light])に戻す
