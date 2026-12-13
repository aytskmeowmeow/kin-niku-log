# ADR-0008. CORS の許可オリジンを環境ごとに 1 つに絞る

- 状態: 有効
- 決定日: 2026-10-13
- 出典: #20 D10・D20・D23(design.md の決定事項)
- 置き換え元: なし
- テスト: 未作成(一部)。既存: 本番で許可オリジン以外を拒むこと(`.github/workflows/deploy.yml` の step「Smoke test api」(`scripts/cd/smoke.sh`。許可オリジン以外の `Origin` に `Access-Control-Allow-Origin` が付かない))と、本番バンドルに `localhost:3000` が無いこと(step「Check the api bundle has no dev-only code」(`scripts/cd/check-api-bundle.sh`))。未作成: 本番の web のオリジンを許可すること、web の dev サーバーのポートの固定

## 決定

- api の CORS は、本番では web のオリジンだけを許可する。ローカルでは `http://localhost:3000` だけを許可する
- 許可オリジンはビルド時の定数で切り替え、`apps/api/src/config.ts` にまとめる(環境の情報をここに集める)
- web の dev サーバーはポート 3000 に固定する(Vite の `strictPort: true`。3000 番が使えないときは別のポートで起動せず、エラーにする)

## 理由

- 他サイトのページから、ブラウザ経由で API を叩かれることを防ぐ。CORS はブラウザにしか効かず、クローラーや curl は防げない
- Vite は 3000 番が使用中だと別のポートで起動し、そのときローカルの web からの API 呼び出しが CORS で拒まれる。許可オリジンを広げずに、web 側のポートを確実に合わせる

## 影響・制約

- 本番の web のオリジンは、アカウントの `workers.dev` のサブドメインに依存する
- 環境変数での切り替えにはしていない。DB の接続などシークレットを扱う issue で、あわせて検討する
