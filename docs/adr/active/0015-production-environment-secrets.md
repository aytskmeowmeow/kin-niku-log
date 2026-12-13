# ADR-0015. CD のシークレットは、main だけに限った Environment production に置く

- 状態: 有効
- 決定日: 2026-11-16
- 出典: #23 D7(design.md の決定事項)
- 置き換え元: なし
- テスト: 未作成(一部)。未作成: トークンを使うジョブ(`.github/workflows/deploy.yml` の `deploy`)に `environment: production` があり、ほかのジョブにシークレットが渡っていないこと。なし: Deployment branches が `main` だけであること(設定が GitHub のリポジトリにある。確認手順は `docs/operations/external-settings.md`)

## 決定

- GitHub の Environment `production` を作り、Environment secrets に `CLOUDFLARE_API_TOKEN` と `CLOUDFLARE_ACCOUNT_ID` を置く
- Environment の Deployment branches は `main` だけに限る
- アカウント ID は `cloudflare.config.ts` に書かない

## 理由

Repository secrets だと、作業ブランチ(AI エージェントも push する)で書き換えたワークフローが、マージの前にトークンを使える。Environment を `main` に限れば、人間が必ず通る関門(PR のマージ)を通ったワークフローだけがトークンを使える。ジョブに `environment: production` を書き忘れても、トークンが渡らずにデプロイが失敗する(安全側)。

## 影響・制約

- Required reviewers は付けない(ADR-0025)
- public リポジトリなので、Environment に追加の費用はかからない
