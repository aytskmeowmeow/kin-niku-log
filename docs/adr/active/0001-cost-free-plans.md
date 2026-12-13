# ADR-0001. 本番は Workers Free と Neon Free で動かし、請求を発生させない

- 状態: 有効
- 決定日: 2026-10-12
- 出典: #20 D3(design.md の決定事項)
- 置き換え元: なし
- テスト: なし: 設定が Cloudflare と Neon のアカウントにある(確認手順は `docs/operations/external-settings.md`)

## 決定

本番は Cloudflare Workers Free プランと Neon Free プランで動かす。有料プランにはしない。

## 理由

「請求が発生しない」をプランの仕組みで保証できるのは Free だけ。上限を超えると Workers は Error 1027 を返し、Neon はコンピュートが止まる。課金は発生せず、代わりにサービスが止まる。Workers Paid には支出の上限を設定する機能が無い。

## 影響・制約

- 上限に達すると本番が止まることを受け入れる(クロール対策との関係は ADR-0002)
- 有料プランが必要になったら、クロール対策とセットで見直す
