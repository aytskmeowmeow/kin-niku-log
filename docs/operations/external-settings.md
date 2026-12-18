# リポジトリの外にある設定の確認

設定がリポジトリの外(Cloudflare・Neon・GitHub の設定、開発者のローカル環境など)にあり、リポジトリのテストで守れない ADR の確認手順。ADR の「テスト」欄が「なし」の部分は、ここで確かめる。

- 確かめる時機: トークンの入れ替えのとき(ADR-0014)と、これらの設定を変える作業をしたとき
- ADR を無効にしたり追加したりしたときは、この表も同じコミットで直す(ルールは kn-task-docs スキルの `references/rules.md` の [kn-docs-adr])
- **トークンの値とアカウント ID は、この文書・issue・ログに書かない**

| ADR | 確かめること | 手順 |
|---|---|---|
| ADR-0001 | Cloudflare のアカウントが Workers Free プランであること | Cloudflare のダッシュボードの **Workers & Pages** で、プランが Free であることを見る |
| ADR-0001 | Neon のプロジェクトが Free プランであること | Neon のコンソールの **Billing** で、プランが Free であることを見る |
| ADR-0003 | Worker の前に Cloudflare Access を置いていないこと | Cloudflare のダッシュボードの **Zero Trust → Access → Applications** に、`kin-niku-log` と `kin-niku-log-api` の `workers.dev` のホストを対象にしたアプリケーションが無いことを見る |
| ADR-0011 | CD 用のトークンの種類と権限 | [`cloudflare-api-token.md`](cloudflare-api-token.md) の「トークンの仕様」の表と見比べる。発行の手順は同じ文書の「初回の発行」 |
| ADR-0012 | トークンの有効期限と IP 制限 | 同上 |
| ADR-0013 | ローカルの `cf` がログアウトしていること | [`cloudflare-api-token.md`](cloudflare-api-token.md) の「ローカルの認証情報」 |
| ADR-0014 | 入れ替えの時期と手順 | [`cloudflare-api-token.md`](cloudflare-api-token.md) の「入れ替え(期限前)」「漏洩の疑いがあるとき」 |
| ADR-0015 | Environment `production` の Deployment branches が `main` だけであること、シークレットがそこにあること | GitHub のリポジトリの **Settings → Environments → production** を見る。手順は [`cloudflare-api-token.md`](cloudflare-api-token.md) の「初回の発行」の手順 5・6 |
| ADR-0016 | カレンダーに期限の予定があること | 自分のカレンダーに、期限の 14 日前から終了日までの予定があることを見る。手順は [`cloudflare-api-token.md`](cloudflare-api-token.md) の「初回の発行」の手順 7 |
| ADR-0025 | Environment `production` に Required reviewers が付いていないこと | GitHub のリポジトリの **Settings → Environments → production** で、Required reviewers が無いことを見る |
