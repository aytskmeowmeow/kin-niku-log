# 段階: 5. 検証・5a. ADR・バグ修正の再現

## 5. 検証 [kn-dev-step-verify]

メインが実行する:

1. `bun run lint` / `bun run check-types`
2. 単体テスト・受け入れテスト(①)
3. ② の要件を localhost + ブラウザで確認する

**テスト基盤が入るまで**(Phase 3 の最初の issue で入れる)は、1 に加えて `bun run build` を検証とし、テストを省いたことを impl.md に記録する。黙って省かない。

未達は [kn-dev-step-implement] に戻す。

## 5a. ADR [kn-dev-step-adr]

検証が通ったら、レビューの前に、メインが design.md の決定事項のうちプロジェクトの仕様の決定を ADR にする(書き方・無効にするときの手順は [kn-docs-adr])。

- 新しい仕様の決定 → `docs/adr/active/` に ADR を足す
- active の ADR を覆す決定 → 古い ADR を archive に移し、新しい ADR を足す
- 条件付きの申し送り(D にしたもの)→ 関係する ADR の影響・制約に足す([kn-docs-adr-amend])
- 仕様の決定が無いタスク(仕様を変えないバグ修正など)では何もしない
- ADR を守る受け入れテストには、ADR の ID(テスト名かコメント)だけを足す。それ以外は変えない。足した後、受け入れテストのコミットからの差分(`git diff <受け入れテストのコミット> -- <受け入れテストのパス>`)が ID の追加とテストの誤りの修正だけであることを確かめる([kn-dev-step-ac-test] の「テストを変えずに通した」を保つ)

レビューの前に置くのは、ADR(メインが design.md から書いたもの)を kn-code-reviewer に見せるため。[kn-dev-step-review] から [kn-dev-step-implement] に戻って仕様が変わったら、ここで ADR も直す。

## バグ修正の再現 [kn-dev-step-repro]

**対象:** 軽量ルートと運用ルートの小さな修正のうち、バグ修正(今の振る舞いが design.md・active の ADR・ドキュメントに書かれた振る舞いと違うものを直す修正)。通常のフローは、受け入れテストを実装の前に red にする([kn-dev-step-ac-test])ので、この手順を足さない。

1. 直す前に、メインが再現の手順(コマンド / localhost での操作 / ユーザーの手動確認の手順)を impl.md の「再現の手順」に書き、手順どおりに失敗することを確かめる。ユーザーにしか確かめられない手順は、ユーザーに確認を依頼する
2. 軽量ルートで kn-implementer に渡すときは、[kn-dev-step-return] と同じ形(design.md の言葉と観測された振る舞い)で渡す
3. 検証で同じ手順を流し、結果を impl.md に残す

impl.md は kn-implementer に渡るので、再現の手順と結果は、[kn-dev-step-return] と同じく、受け入れ要件を引用せず design.md の言葉と観測された振る舞いで書く。受け入れテストで再現したときは「受け入れテストで失敗を確認」とだけ書き、コマンドや失敗の出力は書かない。
