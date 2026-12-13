# ADR-0005. web は静的アセットだけの Worker、api は別の Worker にする

- 状態: 有効
- 決定日: 2026-10-12
- 出典: #20 D7(design.md の決定事項)
- 置き換え元: なし
- テスト: 未作成(`apps/web` と `apps/api` の `cloudflare.config.ts` の Worker 名と、web が静的アセットだけであること)

## 決定

- web(`apps/web`)は、Workers の静的アセットだけを配信する Worker `kin-niku-log` にする。Cloudflare Pages は使わない
- api(`apps/api`)は Worker `kin-niku-log-api` にする
- どちらも `cf deploy` でデプロイする

## 理由

デプロイの手段を `cf deploy` にそろえられ、web と api の 2 つのプロジェクトに分けた構成を保ったまま、Cloudflare の推奨(新規は Pages ではなく Workers)に合わせられる。
