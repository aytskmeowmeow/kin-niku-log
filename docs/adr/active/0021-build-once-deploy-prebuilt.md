# ADR-0021. 各アプリを 1 回だけビルドし、確認した成果物をそのままデプロイする

- 状態: 有効
- 決定日: 2026-11-17
- 出典: #24 D4(design.md の決定事項)
- 置き換え元: なし
- テスト: 未作成(`.github/workflows/deploy.yml` で、`cf build` が `check` ジョブにだけあり、`deploy` ジョブは `check` の成果物を `cf deploy --prebuilt --mode production` でデプロイすること)

## 決定

CD は各アプリを `cf build` で 1 回だけビルドする。デプロイ前の確認(ADR-0022)を通った同じ成果物を、`cf deploy --prebuilt --mode production` でデプロイする。

## 理由

確認した成果物と、本番に上げる成果物を同じにする。mode がビルドと食い違えば、何も上げずに止まる(安全側。その扱いは ADR-0029)。
