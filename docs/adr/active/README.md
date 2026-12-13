# 有効な ADR の索引

このプロジェクトの今の仕様。運用のルールは [`docs/adr/README.md`](../README.md)、無効になった ADR は [`docs/adr/archive/README.md`](../archive/README.md)。

| ID | タイトル | 出典 |
|---|---|---|
| [ADR-0001](0001-cost-free-plans.md) | 本番は Workers Free と Neon Free で動かし、請求を発生させない | #20 D3 |
| [ADR-0002](0002-no-crawl-protection.md) | 追加のクロール対策をしない(robots.txt も置かない) | #20 D4 |
| [ADR-0003](0003-auth-in-app-not-access.md) | Cloudflare Access を使わず、認証認可はアプリ側で行う | #20 D5 |
| [ADR-0004](0004-production-without-db.md) | 本番の Worker は DB につながない | #20 D6 |
| [ADR-0005](0005-worker-layout.md) | web は静的アセットだけの Worker、api は別の Worker にする | #20 D7 |
| [ADR-0006](0006-api-public-routes.md) | api は本番で GET /health だけを公開する | #20 D8 |
| [ADR-0007](0007-no-api-docs-in-production.md) | /doc と /openapi.yaml を本番に出さない | #20 D9 |
| [ADR-0008](0008-cors-allowed-origins.md) | CORS の許可オリジンを環境ごとに 1 つに絞る | #20 D10・D20・D23 |
| [ADR-0009](0009-no-preview-urls.md) | Workers のプレビュー URL を無効にする | #20 D15 |
| [ADR-0010](0010-pin-cloudflare-vite-plugin.md) | @cloudflare/vite-plugin の beta を固定し、明示的に上げる | #20 D16・D17 |
| [ADR-0011](0011-cd-token-scope.md) | CD 用の Cloudflare API トークンは、2 つの Worker の Editor だけを持つ Account API トークン 1 本にする | #23 D1・D2、#24 D19、#32 D12 |
| [ADR-0012](0012-cd-token-expiry.md) | CD 用のトークンの有効期限は 90 日、IP 制限は付けない | #23 D3 |
| [ADR-0013](0013-local-cf-logged-out.md) | ローカルの cf は、ふだんはログアウトしておく | #23 D4 |
| [ADR-0014](0014-cd-token-rotation.md) | CD 用のトークンは、有効期限の前と漏洩の疑いがあるときに入れ替える | #23 D5 |
| [ADR-0015](0015-production-environment-secrets.md) | CD のシークレットは、main だけに限った Environment production に置く | #23 D7 |
| [ADR-0016](0016-token-expiry-reminders.md) | トークンの期限の 14 日前から、hook・定期実行・カレンダーの 3 つで知らせる | #23 D8・D9・D11 |
| [ADR-0017](0017-ops-issue-convention.md) | 運用の issue は、タイトルを [運用] 〜 にし、ラベル human と ops を付ける | #23 D10、#32 D7 |
| [ADR-0018](0018-cd-triggers.md) | CD は main への push と手動実行で起動する | #24 D1 |
| [ADR-0019](0019-deploy-both-apps.md) | CD は起動のたびに web と api の両方をデプロイする | #24 D2 |
| [ADR-0020](0020-deploy-order-api-then-web.md) | デプロイは api → web の順に行い、api が失敗したら web は出さない | #24 D3・D14 |
| [ADR-0021](0021-build-once-deploy-prebuilt.md) | 各アプリを 1 回だけビルドし、確認した成果物をそのままデプロイする | #24 D4 |
| [ADR-0022](0022-pre-deploy-checks.md) | デプロイの前に確認を行い、どれかが通らなければどちらもデプロイしない | #24 D5・D21 |
| [ADR-0023](0023-post-deploy-checks.md) | 各 Worker のデプロイの直後に、応答と公開範囲を確かめる | #24 D6・D14・D20 |
| [ADR-0025](0025-no-approval-for-app-deploy.md) | アプリのデプロイに人間の承認を挟まない | #24 D8 |
| [ADR-0026](0026-no-pr-preview-environments.md) | PR ごとのプレビュー環境を作らない | #24 D9 |
| [ADR-0027](0027-deploy-concurrency.md) | main のデプロイは 1 本ずつ動かし、main 以外の実行は順番待ちに入れない | #24 D10・D15 |
| [ADR-0028](0028-non-main-runs-check-only.md) | main 以外からの手動実行は、デプロイ前の確認までで終える | #24 D12 |
| [ADR-0029](0029-empty-deploy-is-failure.md) | 何も上げずに終わった cf deploy は、デプロイの失敗として扱う | #24 D18 |
| [ADR-0030](0030-auto-rollback-failed-worker.md) | デプロイ後の確認が失敗したら、失敗した Worker だけを自動で戻す | #32 D1 |
| [ADR-0031](0031-rollback-triggers.md) | 確認の失敗と、新しいデプロイを作った後のデプロイの失敗で戻す | #32 D2・D18 |
| [ADR-0032](0032-rollback-verification.md) | 戻したことを一覧で確かめ、戻した後にもう一度確認を流す | #32 D3・D16 |
| [ADR-0033](0033-no-forced-rollback.md) | Cloudflare に戻すのを止められたら、強制しない | #32 D4 |
| [ADR-0034](0034-rollback-failure-notification.md) | 自動で戻せなかったとき・戻しても確認が通らないときは、運用の issue を作る | #32 D5・D7・D8・D9・D17 |
| [ADR-0035](0035-simulate-check-failure-input.md) | main からの手動実行に、確認を失敗扱いにする入力を置く | #32 D6・D15 |
| [ADR-0036](0036-no-deploy-without-rollback-target.md) | 戻し先を取れなければ、デプロイしない | #32 D11 |
| [ADR-0037](0037-issues-write-scope.md) | issues: write の権限は、issue を作るジョブにだけ付ける | #32 D13 |
