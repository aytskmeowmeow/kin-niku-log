# ADR-0004. 本番の Worker は DB につながない

- 状態: 有効
- 決定日: 2026-10-12
- 出典: #20 D6(design.md の決定事項)
- 置き換え元: なし
- テスト: 未作成(本番の Worker の設定に DB の接続(`DATABASE_URL` のシークレットの宣言)が無いこと)

## 決定

本番の Worker は DB(Neon)につながない。本番の Worker に `DATABASE_URL` を登録せず、`cloudflare.config.ts` にも `bindings.secret()` を宣言しない。

## 理由

今の本番は、デプロイの経路を通すための構成で、DB を使う画面・API を公開していない(ADR-0006)。今ある users テーブルはサンプルで、本番向けには作り直す予定なので、つなぐ意味が無い。

## 影響・制約

- 「Worker → Neon」の接続と、Neon のブランチの構成の選択は、DB を使い始める後続の issue で行う
