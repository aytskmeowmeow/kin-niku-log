# #40 2026年12月の脆弱性に対応する(Node 22.24.0・依存パッケージ) — acceptance.md

- 状態: 承認済み(2026-12-13、ユーザーの委任による。design.md D1)
- テスト基盤はまだ無い(Phase 3 の最初の issue で入る)。すべての要件を ② Claude が localhost で確認する とし、受け入れテスト(フローの 2)は作らない
- D1 のとおり、受け入れ要件は R1〜R6 と完了条件の確認にとどめる
- CI(`deploy.yml`)は main への push と手動実行でしか動かないため、CI での Node 22.24.0 の動作は AC に含めない。作業ブランチからの手動実行(check ジョブまで)と、マージ後のデプロイで確かめる

---

### AC-1. Node の指定が 22.24.0 になっている

- 種別: 機能
- 出典: design.md R1・仕様、D2
- 確認方法: ② Claude が localhost で確認
- Given 作業ツリー
- When ルートの `package.json`、`.github/workflows/deploy.yml`、README、`docs/project-overview.md` を見て、リポジトリのルートで `node --version` を実行する
- Then `volta.node` が `22.24.0`、`engines.node` が `>=22.24.0` になっている
- And `deploy.yml` の `node-version` がすべて `"22.24.0"` になっている
- And README と `docs/project-overview.md` の Node の版の記述が 22.24.0 になっている
- And `node --version` が `v22.24.0` を返す

### AC-2. `bun audit` の指摘が 0 件

- 種別: 機能
- 出典: design.md R2、完了条件
- 確認方法: ② Claude が localhost で確認
- Given 依存を入れ直した作業ツリー(`bun install --frozen-lockfile` が変更なしで通る)
- When リポジトリのルートで `bun audit` を実行する
- Then 指摘が 0 件である
- And `bun.lock` の main からの差分で、版が変わったのが design.md の調査結果 3 の表のパッケージと、その下の推移的依存だけである(`@cloudflare/vite-plugin` は 2.0.0-beta.v.9、`cf` は 1.0.0-beta.26 のまま。esbuild は `@esbuild-kit/core-utils` の下の 0.18.20 が無くなるだけで、ほかの esbuild の版は変わらない)

### AC-3. build が成功する

- 種別: 非機能
- 出典: design.md R3
- 確認方法: ② Claude が localhost で確認
- Given AC-2 の状態
- When リポジトリのルートで `bun run build -- --force` を実行する
- Then web と api の build がどちらもエラーなく終わる

### AC-4. lint と型検査が通る

- 種別: 非機能
- 出典: design.md R5
- 確認方法: ② Claude が localhost で確認
- Given AC-2 の状態
- When リポジトリのルートで `bun run lint -- --force` と `bun run check-types -- --force` を実行する
- Then どちらもエラーなく終わる

### AC-5. api の dev サーバーが起動して応答する

- 種別: 非機能
- 出典: design.md R4
- 確認方法: ② Claude が localhost で確認
- Given AC-2 の状態で、ポート 8080 が空いている
- When `apps/api` で `bun run dev` を実行し、起動ログに出たポートが 8080 であることを確かめてから、`GET http://localhost:8080/health` を送る。さらに、`http://localhost:8080/` に `Sec-WebSocket-Protocol: vite-hmr` を付け、`Origin` ヘッダを付けずに WebSocket のアップグレードを要求する
- Then 起動ログにエラーが出ない
- And 200 が返り、本文が `{"status":"ok"}` である
- And WebSocket のアップグレードに 101 が返る

### AC-6. web の dev サーバーが起動して応答し、HMR の WebSocket がつながる

- 種別: 非機能
- 出典: design.md R4
- 確認方法: ② Claude が localhost で確認
- Given AC-2 の状態で、ポート 3000 が空いている
- When `apps/web` で `bun run dev` を実行し、`GET http://localhost:3000/`、`/src/main.tsx`、`/src/routes/index.tsx`、`/@vite/client` を送る。さらに、`http://localhost:3000/` に `Sec-WebSocket-Protocol: vite-hmr` を付け、`Origin` ヘッダを付けずに WebSocket のアップグレードを要求する(vite は `Origin` があるとトークンを要求するため)
- Then 起動ログにエラーが出ない
- And どのリクエストにも 200 が返り、`/src/routes/index.tsx` の変換結果に「Hello World」が含まれる
- And WebSocket のアップグレードに 101 が返る

### AC-7. drizzle-kit がスキーマを読める

- 種別: 非機能
- 出典: design.md R6
- 確認方法: ② Claude が localhost で確認
- Given AC-2 の状態。リポジトリの外のディレクトリに、`apps/api/drizzle` のコピーと設定ファイルを置く。設定ファイルは、スキーマを絶対パス(`apps/api/src/db/schema/index.ts`)で、出力先をそのディレクトリの中のコピー(相対パス)で指す。接続文字列を置く開発用の変数ファイル(秘密情報)は読まない
- And 変更前(main の依存)の drizzle-kit で同じ設定を実行し、「No schema changes, nothing to migrate」が出ることを確かめておく(基準)
- When そのディレクトリを作業ディレクトリにして、作業ツリーの `apps/api/node_modules/.bin/drizzle-kit generate --config ./<設定ファイル>` を実行する
- Then エラーなく終わり、基準と同じく「No schema changes, nothing to migrate」が出る
