# ルート: 運用ルートの小さな修正 [kn-dev-route-ops-small]

**対象:** 仕様の変更を伴わず、アプリのコード・振る舞いに触れない小さな修正(判断の基準と例は [kn-dev-route-criteria]、仕様の変更として扱うものは [kn-dev-spec-change])。通常のフローのタスクか運用ルートのタスクかは問わない。理解度チェック後の改善提案や PR レビュー対応(design.md の記述の修正、lint の設定の修正など)。

## 読むファイル

| 段階 | ID | ファイル |
|---|---|---|
| バグ修正の再現(バグ修正のとき) | `kn-dev-step-repro` | `steps/verify.md` |
| 検証 | `kn-dev-route-ops-flow` の「検証」と、「ユーザーの環境でしか確かめられない確認」「検証:」の箇条(5. 検証の 1 を使う場合は `kn-dev-step-verify` も) | `routes/ops.md`(`steps/verify.md`) |
| 6. レビュー | `kn-dev-step-review` | `steps/review.md` |
| 7. コミット | `kn-dev-step-commit` | `steps/finish.md` |

## フロー

```
バグ修正なら、再現の手順を impl.md に書き、失敗を確かめる([kn-dev-step-repro])
→ メインが直す → 検証([kn-dev-route-ops-flow] と同じ。バグ修正なら、同じ再現の手順も流す)
→ 6. レビュー(kn-code-reviewer)
→ 7. コミット
→ push(既存の PR がある場合。push 確認 hook でユーザーが承認する)
```

- 省くのは、ドキュメントレビューと理解度チェック
- 検証・コミット・push と周回の上限([kn-dev-loop-limit])は、[kn-dev-route-ops]・[kn-dev-route-light] と同じ扱い(D9・D28)
- kn-code-reviewer には、通常のフローのタスクなら acceptance.md も渡す(design.md の修正と AC の食い違いを照合させるため)
- アプリのコード・振る舞いに触れると分かった時点で [kn-dev-route-light] に移す
- 仕様に触れると分かった時点で、元のタスクのフロー([kn-dev-route-normal] か [kn-dev-route-ops])に移す。アプリのコード・振る舞いにも触れるなら、[kn-dev-route-normal] に移す
