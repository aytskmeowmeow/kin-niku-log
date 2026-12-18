# 段階: 4. 実装

## 4. 実装 [kn-dev-step-implement]

`kn-implementer` に渡す。kn-implementer は Docker Sandboxes の VM の中で、`.claude/scripts/kn-sandbox.sh` を使って動かす。**Agent ツールでは起動しない**(受け入れ要件のある作業ツリーで動いてしまう)。`<タスク>` は文書のディレクトリ名(例: `23-meal-log`):

1. タスクの最初の委譲の前に `kn-sandbox.sh create <タスク>`(VM を作り、bun を入れ、GitHub への通信を止める)。`sbx` が無いときは、ユーザーに導入と VM の中での `/login` を依頼する
2. 委譲のたびに `kn-sandbox.sh prepare <タスク>`(今の作業ツリーから受け入れ要件を除いて書き出し、規約スキルを写す)
3. 委譲プロンプトを `~/.cache/kn-sandbox/<タスク>/prompt.md` に書き(リポジトリの中に書くと、次の prepare で作業場所に書き出される)、`kn-sandbox.sh run <タスク> <そのファイル>` を Bash のバックグラウンドで動かす。標準出力が kn-implementer の報告
4. `kn-sandbox.sh collect <タスク>` で変更を作業ツリーに取り込む
   - run の間、メインは kn-implementer の範囲のファイルを変えない。同じ箇所を変えると collect が衝突で止まる(何も取り込まない)。prepare は、取り込んでいない変更があれば止まる(`--force` で捨てる)
   - 次のどれかに触れる変更が 1 つでもあれば、collect は何も取り込まない: 受け入れ要件のパス、どの階層の `.claude/`・`CLAUDE.md`・`CLAUDE.local.md`、ルートの `.mcp.json`、`docs/` の下の design.md・acceptance.md・impl.md、`docs/adr/` の下(ADR)、シンボリックリンク。拒まれたら、prepare せずに `run --continue` で kn-implementer にその変更を戻させてから collect し直す
5. PR がマージされたら `kn-sandbox.sh rm <タスク>`。VM が壊れたら `kn-sandbox.sh recreate <タスク>`(VM だけを作り直す。VM の中の会話は消えるので、次の run は `--continue` を付けずに引き継ぐ)

委譲プロンプトに含めるもの:

- design.md / impl.md のパス(リポジトリのルートからの相対パス)と「まず読め」
- 今回の範囲(impl.md の実装状況の項目)と、範囲外の変更をしないこと
- 戻りの場合は、直すべき点(下の「実装エージェントへの戻し方」の形)

実装エージェントの振る舞いはエージェント定義に書いてある(単体テストは自由に書く / impl.md は書かない / git に書き込まない / 疑問は仕様の言葉で返す)。

**1 issue の中では同じ kn-implementer の会話を使い続ける**(`run` に `--continue` を付けて続きを渡す)。コンテキストが膨らんだら、成果と未完了を報告させ、`--continue` を付けずに新しい会話で引き継ぐ。

実装エージェントの報告を受けたら、collect してから、メインが impl.md の実装状況を更新する。

**実装エージェントがテスト・仕様の誤りを指摘してきたら:** テストの誤りならメインが直す。仕様の誤りなら design.md の未決事項に上げる。

## 実装エージェントへの戻し方 [kn-dev-step-return]

検証([kn-dev-step-verify])の未達もレビュー([kn-dev-step-review])の指摘も、**メインが design.md の言葉に言い換えてから**実装エージェントに渡す。

- 渡さないもの: テストの失敗メッセージ(期待値・実際の値)、テストコード、acceptance.md の文面、レビュー指摘のうち受け入れ要件を引用した部分
- 渡すもの: 「design.md の <節> の <要件> が満たされていない。<観測された振る舞い> になっている」
