# ADR-0025. アプリのデプロイに人間の承認を挟まない

- 状態: 有効
- 決定日: 2026-11-17
- 出典: #24 D8(design.md の決定事項)
- 置き換え元: なし
- テスト: なし: 設定が GitHub のリポジトリ(Environment `production` の Required reviewers)にある(確認手順は `docs/operations/external-settings.md`)

## 決定

アプリのデプロイには、人間の承認(Environment の Required reviewers)を挟まない。PR のマージを人間の関門とする。

## 理由

`docs/project-overview.md` の方針(人間の承認を挟むのは本番のマイグレーションだけ)に沿う。デプロイの前に、PR のマージで人間が必ず確かめている。

## 影響・制約

- 本番のマイグレーションに承認を入れるときは、Environment を分けることを検討する
