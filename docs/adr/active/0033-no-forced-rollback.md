# ADR-0033. Cloudflare に戻すのを止められたら、強制しない

- 状態: 有効
- 決定日: 2026-11-23
- 出典: #32 D4(design.md の決定事項)
- 置き換え元: なし
- テスト: 未作成(`scripts/cd/rollback.sh` が `--bypass-deployment-checks` を使わないこと)

## 決定

戻すときに Cloudflare に止められたら(シークレットやリソースの変更など)、`--bypass-deployment-checks` で強制しない。「戻せなかった」として扱う(ADR-0034 の issue を作る)。

## 理由

止められる場面は、人間が判断すべき場面。
