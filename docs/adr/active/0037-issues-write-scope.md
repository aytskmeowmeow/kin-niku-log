# ADR-0037. issues: write の権限は、issue を作るジョブにだけ付ける

- 状態: 有効
- 決定日: 2026-11-23
- 出典: #32 D13(design.md の決定事項)
- 置き換え元: なし
- テスト: 未作成(`.github/workflows/deploy.yml` のワークフロー全体の `permissions` が `contents: read` だけで、`issues: write` が `report-rollback` ジョブにだけあること)

## 決定

CD のワークフローで issue を作る権限(`issues: write`)は、issue を作るジョブにだけ付ける。デプロイ前の確認のジョブには付けない。

## 理由

最小権限。issue を作らないジョブに、書き込みの権限を持たせない。
