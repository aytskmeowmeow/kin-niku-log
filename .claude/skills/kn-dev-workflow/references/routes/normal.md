# ルート: 通常のフロー [kn-dev-route-normal]

**対象:** 新しく始めるタスクのうち、運用ルートに当たらないもの。既存タスクの中で仕様の変更を伴い、アプリのコード・振る舞いにも触れる修正と、他のルートから戻したタスクもここで扱う(判断の基準と例は [kn-dev-route-criteria] と [kn-dev-procedure])。

## 読むファイル

| 段階 | ID | ファイル |
|---|---|---|
| 0. 開始 / 1. 受け入れ要件 / 2. 受け入れテスト / 3. 方針 | `kn-dev-step-start` / `kn-dev-step-ac-doc` / `kn-dev-step-ac-test` / `kn-dev-step-plan` | `steps/prepare.md` |
| 4. 実装 / 実装エージェントへの戻し方 | `kn-dev-step-implement` / `kn-dev-step-return` | `steps/implement.md` |
| 5. 検証 / 5a. ADR | `kn-dev-step-verify` / `kn-dev-step-adr` | `steps/verify.md` |
| 6. レビュー | `kn-dev-step-review` | `steps/review.md` |
| 7. コミット / 8. 動作確認 / 9. 理解度チェック / 10. PR | `kn-dev-step-commit` / `kn-dev-step-manual-check` / `kn-dev-step-quiz` / `kn-dev-step-pr` | `steps/finish.md` |

## フロー

```
0. 開始 → 1. 受け入れ要件 → 2. 受け入れテスト → 3. 方針 → 4. 実装 → 5. 検証 → 5a. ADR → 6. レビュー
→ 7. コミット → 8. 動作確認 → 9. 理解度チェック → 10. PR
```

4〜6 は、指摘や未達があれば 4 に戻る。
