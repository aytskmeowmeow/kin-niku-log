# ADR-0011. CD 用の Cloudflare API トークンは、2 つの Worker の Editor だけを持つ Account API トークン 1 本にする

- 状態: 有効
- 決定日: 2026-11-23
- 出典: #23 D1・D2、#24 D19、#32 D12(design.md の決定事項)
- 置き換え元: なし
- テスト: なし: 設定が Cloudflare のアカウントにある(確認手順は `docs/operations/external-settings.md`)

## 決定

- CD が使う Cloudflare の API トークンは、Account API トークン(`cfat_` で始まる)1 本にする
- 権限は、Worker `kin-niku-log` と `kin-niku-log-api` の Editor だけにする。Workers プロダクト全体には付けない
- CD が呼ぶ API(`cf deploy`、デプロイの一覧の読み取り、ロールバックの `cf workers deployments create`)で権限が足りないと分かったら、必要な権限だけを最小限足し、運用文書(`docs/operations/cloudflare-api-token.md`)に書く

## 理由

Account API トークンは CI/CD 向けとして公式に推奨され、個別の Worker に絞る権限の前提になる。権限を 2 つの Worker に絞れば、漏れたときの影響がその 2 つに限られる。

## 影響・制約

- CD では Worker の作成・削除ができない。Worker を足すときは、人間がローカルから作り、トークンの対象に足す
