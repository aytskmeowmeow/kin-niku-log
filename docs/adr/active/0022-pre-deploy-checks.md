# ADR-0022. デプロイの前に確認を行い、どれかが通らなければどちらもデプロイしない

- 状態: 有効
- 決定日: 2026-11-19
- 出典: #24 D5・D21(design.md の決定事項)
- 置き換え元: なし
- テスト: 既存(`.github/workflows/deploy.yml` の `check` ジョブの step「Lint」「Check types」「Dry-run deploy api」「Dry-run deploy web」「Check the api bundle has no dev-only code」)

## 決定

デプロイの前に次を確かめ、どれかが通らなければ、どちらの Worker もデプロイしない。

1. `bun run lint` と `bun run check-types`
2. 両アプリの `cf deploy --prebuilt --mode production --dry-run`
3. api の本番バンドルに、開発用のもの(`/doc`・`openapi.yaml` の中身・`localhost:3000`)が含まれていない。対象は実行されるバンドルだけで、ソースマップ(`.map`)は対象にしない

## 理由

- PR 時の CI がまだ無いので、その安全網を兼ねる
- (3)は ADR-0007 と ADR-0008 を本番のビルドで守るため
- ソースマップには元のソース(開発用のルートを含む)が入るので、対象にすると本番のビルドでも必ず失敗する。ソースマップは外から叩けるルートにならない

## 影響・制約

- PR 時の CI を入れたら、(1)を外すかを、その issue で決める
