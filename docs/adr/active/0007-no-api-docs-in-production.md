# ADR-0007. /doc と /openapi.yaml を本番に出さない

- 状態: 有効
- 決定日: 2026-10-12
- 出典: #20 D9(design.md の決定事項)
- 置き換え元: なし
- テスト: 既存(`.github/workflows/deploy.yml` の step「Check the api bundle has no dev-only code」(`scripts/cd/check-api-bundle.sh`。本番バンドルにルートと `openapi.yaml` の中身が無い)と step「Smoke test api」(`scripts/cd/smoke.sh`。本番で `GET /doc`・`GET /openapi.yaml` が 404))

## 決定

api の `/doc`(Swagger UI)と `/openapi.yaml` は、ローカル開発でだけ使う。本番のビルドでは登録しない。

## 理由

API の構造(今はサンプルの users API)を外から見えるようにしない。
