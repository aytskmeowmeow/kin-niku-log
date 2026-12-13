# ADR-0018. CD は main への push と手動実行で起動する

- 状態: 有効
- 決定日: 2026-11-17
- 出典: #24 D1(design.md の決定事項)
- 置き換え元: なし
- テスト: 未作成(`.github/workflows/deploy.yml` の `on` が `push`(main)と `workflow_dispatch` だけであること)

## 決定

本番へのデプロイ(CD)は、main への push(PR のマージ)と、Actions の画面からの手動実行(`workflow_dispatch`)で起動する。

## 理由

手動実行があれば、トークンの入れ替えの後の確認や障害の後のやり直しを、空のコミットなしで行える。main 以外から手動実行してもシークレットは渡らない(ADR-0015)ので、範囲は広がらない。

## 影響・制約

- main 以外からの手動実行の振る舞いは ADR-0028
