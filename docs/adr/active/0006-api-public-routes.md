# ADR-0006. api は本番で GET /health だけを公開する

- 状態: 有効
- 決定日: 2026-10-12
- 出典: #20 D8(design.md の決定事項)
- 置き換え元: なし
- テスト: 未作成(一部)。既存: `GET /health` が 200 を返すこと(`.github/workflows/deploy.yml` の step「Smoke test api」)。未作成: `/users` などのほかのルートを本番に出さないこと

## 決定

api の Worker は、本番では DB に触れない `GET /health` だけを公開する。サンプルの `/users` のルートは登録しない。web のプレースホルダーは API を呼ばない。

## 理由

DB にアクセスする API は、そのまま公開できない(ADR-0004)。ヘルスチェックだけなら DB にも費用にも触れずに、api の Worker のデプロイの経路と応答を確かめられる。

## 影響・制約

- `/health` へのアクセスも Workers Free の 1 日の上限に数えられる。超えても Error 1027 で止まるだけで、課金は発生しない
- web → api の経路は、API を呼ぶ最初の機能の issue で確かめる
