# ADR-0014. CD 用のトークンは、有効期限の前と漏洩の疑いがあるときに入れ替える

- 状態: 有効
- 決定日: 2026-11-16
- 出典: #23 D5(design.md の決定事項)
- 置き換え元: なし
- テスト: なし: 作業がリポジトリの外(Cloudflare と GitHub の設定)にある(確認手順は `docs/operations/external-settings.md`)

## 決定

- CD 用のトークンは、有効期限の前と、漏洩の疑いがあるときに入れ替える。それとは別の定期ローテーションは設けない
- 手順は運用文書 `docs/operations/cloudflare-api-token.md` に置き、`docs/project-overview.md` からリンクする

## 理由

有効期限が 90 日(ADR-0012)なので、入れ替えは定期的に起きる。手順を独立した運用文書に置けば、次の入れ替えのときに探せる。
