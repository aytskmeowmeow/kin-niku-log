# ADR-0036. 戻し先を取れなければ、デプロイしない

- 状態: 有効
- 決定日: 2026-11-23
- 出典: #32 D11(design.md の決定事項)
- 置き換え元: なし
- テスト: 未作成(`.github/workflows/deploy.yml` の step「Record api's current deployment」「Record web's current deployment」が、取れなければ失敗し、その後のデプロイに進まないこと)

## 決定

各 Worker のデプロイの前に、戻し先(その Worker のデプロイの一覧の先頭のデプロイの `versions`)を取る。取れなかったときは、その Worker をデプロイせずに失敗にする。本番に触れていないので issue は作らず、失敗のメールだけにする。

## 理由

戻せない状態ではデプロイしない。
