# #40 2026年12月の脆弱性に対応する(Node 22.24.0・依存パッケージ) — impl.md

- design.md: `docs/issues/40-dec-2026-vulns/design.md`
- ルート: 通常のフロー(design.md D1 のとおり縮めている)。impl.md のドキュメントレビュー、kn-implementer による実装は省き、メインが直接実装する

---

## 実装状況

| 項目 | 状態 | 確認した事実 |
|---|---|---|
| I1. Node を 22.24.0 にする | 完了 | `volta pin node@22.24.0` で `volta.node` を更新し、`engines.node`・`deploy.yml` の 2 か所・README・`docs/project-overview.md` を書き換えた。`docs/issues/24-cd/` の 22.23.5 は当時の記録なので変えない |
| I2. cross-spawn を範囲内で上げる | 完了 | `bun audit fix` で 7.0.6 → 7.1.1。ほかのパッケージは変わらなかった |
| I3. `@redocly/openapi-core` を範囲内で上げる | 完了 | `bun update @redocly/openapi-core` で 1.34.11 → 1.34.25、その下の js-yaml が 4.1.1 → 4.3.3。`package.json` は変わらない(推移的依存) |
| I4. typescript-eslint を上げる | 完了 | `packages/eslint-config` で `bun update typescript-eslint`。8.58.1 → 8.75.0(指定は `^8.50.0` → `^8.75.0`)。`@typescript-eslint/*` 一式も 8.75.0 になり、minimatch は 11.0.13 |
| I5. ws と esbuild を `overrides` で直す | 完了 | ルートの `overrides` に `"ws": "8.23.2"` と `"@esbuild-kit/core-utils": { "esbuild": "0.25.12" }` を足した。lock の ws は 8.23.2 の 1 つだけになり、esbuild 0.18.20 の入れ子のエントリは消えた。lock の `lockfileVersion` は 1 → 3 |
| I6. `docs/project-overview.md` に Bun の固定と overrides を書く | 完了 | 「リポジトリの現状」の表に「Bun」「依存の `overrides`」の行を足した(design.md D6) |
| I7. 検証 | 完了 | 「検証の結果」のとおり |
| I8. CI の check ジョブの手動実行 | 完了 | 2026-12-13 にユーザーが `fix/40-dec-2026-vulns`(PR #41 の head の bfe83f8。マージコミット ea898d0 と tree が同じ)から実行(run 49071768914。gh の書き込みガードによりメインは実行できなかった)。check ジョブは成功。`actions/setup-node` が 22.24.0 を入れ(`node: v22.24.0`)、Bun 1.4.4 の `bun install --frozen-lockfile` が v3 の lock で通り、lint・check-types・api / web の build・dry-run deploy・api のバンドルの検査・成果物のアップロードまで成功した。deploy ジョブは main 以外のためスキップ |
| I9. マージ後の本番へのデプロイの確認 | 完了 | 2026-12-13。PR #41 のマージで動いた CD(run 49071887834)が成功。下の「マージ後の確認」 |

## 構成

| ファイル | 変更 |
|---|---|
| `package.json` | `volta.node`・`engines.node` を 22.24.0 に。`overrides` に ws と、`@esbuild-kit/core-utils` の下の esbuild を追加 |
| `packages/eslint-config/package.json` | typescript-eslint の指定を `^8.75.0` に |
| `bun.lock` | 上の更新と、それに伴う推移的依存が変わる。入れ子の override を記録するため `lockfileVersion` が 3 になる |
| `.github/workflows/deploy.yml` | `actions/setup-node` の `node-version` を 22.24.0 に(2 か所) |
| `README.md` | Node の版の記述を 22.24.0 に |
| `docs/project-overview.md` | Node の版の記述を 22.24.0 に。Bun の固定と lock の版、`overrides` の一覧と外す条件の行を追加 |

アプリのソース・vite などの設定は変えない。

## 技術的判断

### 範囲内の更新と override の使い分け

- 親パッケージの指定の範囲内で直せるもの(cross-spawn・js-yaml・minimatch)は、その親か本体だけを上げる。`bun update`(引数なし)は使わない。指摘に関係しない依存まで上がってしまうため
- 親が版を完全に固定していて、範囲内の更新では直らないもの(ws・esbuild 0.18)だけを `overrides` で直す(design.md D3・D4)

### ws の override

- `overrides` はパッケージ名で全体に効く。lock で ws を使っているのは `@cloudflare/vite-plugin` と 2 つの miniflare(どれも `8.21.0` に固定)だけなので、全体に効かせても対象は変わらない。`cf` の下の miniflare(`cf build`・`cf deploy` が使う)にも効く
- vite は ws を自分の中に同梱していて、Node で動くときは同梱の ws を使う(npm の ws を読むのは Bun で動くときだけ。`bun run dev` は vite の shebang に従って Node で動く)。プラグインは `vite` で始まるプロトコルの接続を vite に任せ、それ以外の接続を ws で Worker へ中継する。なので、HMR の WebSocket の確認は ws 8.23.2 の経路を通らない。ws 8.23.2 は、プラグインと miniflare が読み込んだうえで dev サーバーが起動して応答すること、`/health` が miniflare を通って返ることで確かめた(design.md R4)
- 値は、今の最新の 8.23.2 に固定する(`^` を付けない)。zod の override と同じく、解決される版を 1 つにするため
- ws 8.21.0 に固定しているのは、プラグインと、プラグインと `cf` がそれぞれ引き込む miniflare。override を外せるのは、プラグインと `cf` の両方を ws 8.23.1 以上を使う版(プラグインの GA 版 2.0.3 は 8.23.1)に上げたときで、外したら `bun audit` で確かめる(`docs/project-overview.md` に記録した)。プラグインだけを上げて外すと、`cf build`・`cf deploy` が使う miniflare の ws が 8.21.0 に戻る

### esbuild の入れ子の override

- Bun 1.4.4 は、入れ子の `overrides`(親パッケージの名前の下に子を書く形)に対応している。`bun install` の後に、`node_modules/.bun/@esbuild-kit+core-utils@3.3.2/node_modules/esbuild` が `esbuild@0.25.12` を指すことを確かめた
- 版は、drizzle-kit 本体が使っている 0.25.12 にした。lock に既にある版なので、新しいパッケージは増えない
- drizzle-kit 0.31.10 の配布物(`bin.cjs`・`api.*`・`index.*`)には `@esbuild-kit` への参照が無い(`grep` で 0 件)。drizzle-kit が読み込むのは直接依存の `esbuild` だけなので、この override は drizzle-kit の動作を変えない

### lock の版(`lockfileVersion` 1 → 3)

- main の lock から手順を 1 つずつやり直して原因を確かめた。`bun audit fix`、`@redocly/openapi-core` と typescript-eslint の更新、ws の override までは 1 のままで、esbuild の入れ子の override を足して `bun install` したときに 3 になった。v3 の lock には、入れ子の override がそのまま書かれる
- やり直して作った lock は、前に作ったものとバイト単位で同じだった
- Bun の版は `packageManager`・`deploy.yml`(2 か所)・kn-sandbox(`packageManager` を読む)で 1.4.4 に固定されていて、どれも同じ Bun が lock を読み書きする。なのでこの変更を受け入れる(design.md D4)

### 作業場所

- 調査中に、別のセッションが同じ作業ツリーで別のブランチ(`docs/adr-management`)に切り替えた。そのままコミットすると相手のブランチに入るため、`git worktree add` で `.claude/worktrees/40-dec-2026-vulns` を作り、変更を写して作業を続けた。共有の作業ツリーにあった自分の変更は、写したものと同じであることを確かめてから戻した

## 検証方法

テスト基盤が無いため、kn-dev-workflow の 5 のとおり、lint / check-types と build を検証とし、単体テスト・受け入れテストは省く。

1. `bun install --frozen-lockfile`
2. `bun run lint -- --force` / `bun run check-types -- --force`(turbo のキャッシュを使わない)
3. `bun run build -- --force`
4. `bun audit` と、lock の main からの差分
5. api と web の dev サーバーを起動し、HTTP の応答と HMR の WebSocket を確かめる
6. drizzle-kit の generate を、リポジトリの外に置いた設定で、main の依存と #40 の依存の両方で実行する(AC-7)

### 検証の結果(2026-12-13、メイン、macOS。worktree で実行)

| 項目 | 結果 |
|---|---|
| `node --version` | v22.24.0 |
| `bun install --frozen-lockfile` | 変更なしで通る |
| lock の差分 | 変わったのは、cross-spawn、`@redocly/openapi-core` とその下の js-yaml、`typescript-eslint` と `@typescript-eslint/*` 一式(と、その下の minimatch・semver。tinyglobby・picomatch の入れ子が無くなり、`@isaacs/nonrecursive-glob-match` が増えた)、ws、`@esbuild-kit/core-utils` の下の esbuild 0.18.20 一式の削除、`lockfileVersion`、入れ子の override の記録。`@cloudflare/vite-plugin` は 2.0.0-beta.v.9、`cf` は 1.0.0-beta.26 のまま。ほかの esbuild(0.25.12・`@orval/core` の 0.28.2・`tsx` の 0.27.2)は変わらない |
| `bun run lint` / `bun run check-types` | 成功(キャッシュなし) |
| `bun run build` | web・api とも成功(キャッシュなし) |
| `bun audit` | `No vulnerabilities found` |
| api の dev サーバー | 8080 が空いていることを確かめてから起動。`VITE v8.3.8`、`Local: http://localhost:8080/`、エラーなし。`GET /health` は 200 `{"status":"ok"}`。HMR の WebSocket のアップグレード(`vite-hmr`、`Origin` なし)は 101 |
| web の dev サーバー | `Local: http://localhost:3000/`、エラーなし。`/`・`/src/main.tsx`・`/src/routes/index.tsx`・`/@vite/client` は 200。`index.tsx` の変換結果に「Hello World」が含まれる。HMR の WebSocket のアップグレード(`vite-hmr`、`Origin` なし)は 101 |
| dev サーバーのログ | リクエストの後も error・warn・fail は出ていない |
| drizzle-kit | main の依存(`@esbuild-kit` の esbuild は 0.18.20)と #40 の依存(0.25.12)の両方で、`No schema changes, nothing to migrate` が出た。出力先のコピーにも変更なし |

## 既知の制約・未解決の疑問

- ブラウザでの画面の確認はしていない。HTTP の応答とモジュールの変換、HMR の WebSocket のハンドシェイクで代えた。外から見た振る舞いを変える変更ではないため
- ws 8.23.2 が Worker への WebSocket の中継で動くことは確かめていない。アプリに WebSocket の口が無く、比べる手段が無いため(design.md R4)
- ws と esbuild の override は、親パッケージを上げるときに外す必要がある(`docs/project-overview.md` に記録)
- `deploy.yml` は PR では動かない。CI での Node 22.24.0 の動作は、`fix/40-dec-2026-vulns`(bfe83f8)からの手動実行(main 以外からの実行は、トークンを使わない check ジョブまでで終わる)で確かめた(I8)。本番へのデプロイもマージ後の CD で確かめた(I9)

## マージ後の確認(2026-12-13)

PR #41 は 2026-12-13 05:29(UTC)にマージされ、main への push で CD(run 49071887834)が動いた。メインがログを読んで確かめた。

| 項目 | 結果 |
|---|---|
| ジョブ | `check`・`deploy` とも成功。`report-rollback` はスキップ(ロールバックは起きていない) |
| Node・Bun | `check`・`deploy` とも `node: v22.24.0`、`bun install v1.4.4` の `--frozen-lockfile` が通った(v3 の lock を読めた) |
| api | `Current Version ID: ec43685a-d2eb-47ea-a3e9-ae6191be1719`。デプロイの ID は before `95edadab-e5a5-4398-8706-d5370fc9889c` → after `1801aae9-c01f-4006-a513-da594d0dac98`(新しいデプロイが作られた)。スモークテストは `/health` 200、`/doc`・`/openapi.yaml` 404、許可オリジン以外に CORS ヘッダーなし、のすべてが ok |
| web | `Current Version ID: f7703969-940e-4409-8dae-29ba6a6f0e9a`。デプロイの ID は before `aa8f3608-1fb6-4e94-a8c3-763e9adbe635` → after `d28f2626-4265-4ac5-9870-02cc14e8e1c1`(新しいデプロイが作られた)。スモークテストは `GET /` 200 で ok |
| 警告 | `actions/download-artifact` の中で `DEP0005`(`Buffer()` の非推奨)が出た。`actions/download-artifact` は前回の CD(run 49067841856)と同じ SHA(9000827…)のままで(このタスクの `deploy.yml` の差分は `node-version` の 2 行だけ)、`setup-node` で入れた Node ではなくランナーに同梱の Node で動く。前回も同じ 2 件が出ていて、このタスクの変更とは関係ない |

- PR #41 のマージでブランチが消された後、メインが記録のコミットを push して、リモートに `fix/40-dec-2026-vulns` を作り直してしまった。ユーザーの了承を得てリモートから消し、記録はマージ後の main から切った `docs/40-post-merge` で出し直した
- PR #41 の本文の design.md・acceptance.md・impl.md へのリンクは、消したブランチを指しているため切れている。main の同じパスで読める
- `@cloudflare/vite-plugin` と `cf` の GA 版への移行の issue を作るか(design.md D6 で PR に回した提案)は、ユーザーの判断待ち

### レビュー(マージ後の記録、2026-12-13、コード、5 件: 実装判断 4 / 仕様・設計 1)

- **指摘:** I8 などの「このブランチ」が、記録を出す `docs/40-post-merge` を指すように読める(実装判断)
  - **対応:** ブランチ名と SHA(`fix/40-dec-2026-vulns` の bfe83f8)を明記した
  - **状態:** 対応済み
- **指摘:** `DEP0005` を Node の版の比較で無関係としているが、`actions/download-artifact` はランナー同梱の Node で動く(実装判断)
  - **対応:** 根拠を、action の SHA が変わっていないことと、ランナー同梱の Node で動くことに差し替えた
  - **状態:** 対応済み
- **指摘:** I8 に、CI で lint・check-types・dry-run deploy なども通ったことが書かれていない(実装判断)
  - **対応:** 書き足した
  - **状態:** 対応済み
- **指摘:** デプロイの前後の ID が残っていない(実装判断)
  - **対応:** api・web の行に before → after を書き足した
  - **状態:** 対応済み
- **指摘:** D6 で PR に回した GA 版への移行の issue の提案の結果が記録に無い(仕様・設計)
  - **対応:** 「判断待ち」と書き、ユーザーに確認した
  - **状態:** ユーザーの判断待ち
- lint 化の候補: なし

## レビュー指摘と対応

### レビュー第 1 回(2026-12-13、ドキュメント: acceptance.md の初版)

| # | 指摘 | 対応 | 状態 |
|---|---|---|---|
| 1 | R4 は web と api の両方の HMR を求めているのに、HMR の確認が AC-6(web)にしか無い | AC-5 に api の HMR の WebSocket の確認を足し、確かめた | 対応済み |
| 2 | R4 の「ws を上げるため」は不正確。vite は ws を同梱していて、override は HMR に効かない | design.md R4 の理由づけを、ws の経路とその確認方法の説明に書き直した(要件は変えていない。D1 の委任のもとでメインが判断) | 対応済み |
| 3 | vite は `Origin` があるとトークンを要求するので、HMR の確認の結果が道具で変わる | AC-5・AC-6 の When に「`Origin` ヘッダを付けない」と書き足した | 対応済み |
| 4 | AC-7 に基準と、設定ファイルの置き場所・実行場所が無い | Given に main の依存での基準の確認と、置き場所・実行場所を書いた。基準も確かめた | 対応済み |
| 5 | D3・D4・範囲外(プラグインを上げない、ほかの esbuild を変えない)を見る AC が無い | AC-2 に、lock の差分の確認を And で足した | 対応済み |
| 6 | CI の Node は AC で見ていない | acceptance.md の冒頭に、AC に含めないことと、手動実行とマージ後のデプロイで確かめることを書いた | 対応済み |

### レビュー第 1 回(2026-12-13、コード)

- **指摘:** R4 の「ws を上げるため」の HMR の確認は、override した ws を通らない(仕様・設計)
  - **対応:** ドキュメントレビューの指摘 2 と同じ。design.md R4 を書き直し、vite が Node で同梱の ws を使うことを技術的判断に書いた
  - **状態:** 対応済み
- **指摘:** `bun.lock` の `lockfileVersion` が 1 → 3 に上がったことが impl.md に無い(実装判断)
  - **対応:** 手順をやり直して、esbuild の入れ子の override が原因であることを確かめた。Bun の版は 1.4.4 に固定されているので受け入れ、design.md D4・impl.md の技術的判断・`docs/project-overview.md` に書いた
  - **状態:** 対応済み
- **指摘:** override を外す条件が、このタスクの文書にしか無い。GA 版への移行の issue も無い(仕様・設計)
  - **対応:** `docs/project-overview.md` に overrides の一覧と外す条件を書いた(design.md D6。D1 の委任のもとでメインが決めた)。GA 版への移行の issue を作るかは PR でユーザーに提案する
  - **状態:** 対応済み
- lint 化の候補: なし

### レビュー第 2 回(2026-12-13、コード)

1 回目の対応は妥当との評価。依存と lock は 1 回目から変わっていないことも確かめられた。

- **指摘:** ws の override を外す条件に `cf` が抜けている。`cf` の下の miniflare も ws を 8.21.0 に固定していて、design.md D3 とも食い違う(実装判断)
  - **対応:** `docs/project-overview.md` と impl.md の外す条件を「プラグインと `cf` の両方を ws 8.23.1 以上を使う版に上げたら、`bun audit` で確かめてから外す」にした。固定している側も明記した
  - **状態:** 対応済み
- **指摘:** lock が v3 になったのに、README の前提に Bun の版が無い。`packageManager` はローカルでは版を強制しない(実装判断)
  - **対応:** README の前提に Bun 1.4.4 と、古い Bun では lock を読めないおそれを書いた。`docs/project-overview.md` の「固定」を、ローカルでは強制されない「指定」と分かる書き方にした
  - **状態:** 対応済み
- **指摘:** typescript-eslint の指定の下限を `^8.75.0` に上げたことが design.md に無い(実装判断)
  - **対応:** design.md D2 に書き足した
  - **状態:** 対応済み
- lint 化の候補: なし(Node・Bun の版が複数の場所で一致しているかをスクリプトで確かめる案が参考として挙がった。lint ではなく CI の候補なので、ここには数えない)

第 2 回の対応は文書の記述の修正だけで、依存・lock・設定は変えていないため、第 3 回のレビューは行わない。
