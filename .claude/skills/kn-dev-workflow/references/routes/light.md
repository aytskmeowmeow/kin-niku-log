# ルート: 軽量ルート [kn-dev-route-light]

**対象:** 仕様の変更を伴わず、アプリのコード・振る舞いに触れる小さな修正(判断の基準と例は [kn-dev-route-criteria])。PR レビュー対応、理解度チェック後の改善提案など。アプリのコード・振る舞いに触れない小さな修正は、タスクの種類を問わず [kn-dev-route-ops-small] で扱う。

## 読むファイル

| 段階 | ID | ファイル |
|---|---|---|
| バグ修正の再現(バグ修正のとき) | `kn-dev-step-repro` | `steps/verify.md` |
| 4. 実装 / 実装エージェントへの戻し方 | `kn-dev-step-implement` / `kn-dev-step-return` | `steps/implement.md` |
| 5. 検証 | `kn-dev-step-verify` | `steps/verify.md` |
| 6. レビュー | `kn-dev-step-review` | `steps/review.md` |
| 7. コミット / 8. 動作確認(③ に関わるときだけ) | `kn-dev-step-commit` / `kn-dev-step-manual-check` | `steps/finish.md` |

## フロー

```
メインが軽量ルートに乗せると判断し、impl.md に 1 行残す
→ バグ修正なら、再現の手順を impl.md に書き、失敗を確かめる([kn-dev-step-repro])
→ 4. 実装(kn-implementer。隔離を保つため、メインは書かない)
→ 5. 検証(バグ修正なら、同じ再現の手順も流す)
→ 6. レビュー(kn-code-reviewer)
→ 7. コミット
→ push(PR レビュー対応のように既存の PR がある場合。push 確認 hook でユーザーが承認する)
```

- 省くのは、ドキュメントレビューと理解度チェック
- ③ の動作確認は、修正が ③ の要件に関わる場合だけ依頼する
- 仕様に触れると分かった時点で、[kn-dev-route-normal] に戻す
