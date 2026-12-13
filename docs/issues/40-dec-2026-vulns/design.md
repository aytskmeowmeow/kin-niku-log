# #40 2026年12月の脆弱性に対応する(Node 22.24.0・依存パッケージ) — design.md

- issue: https://github.com/aytskmeowmeow/kin-niku-log/issues/40
- 状態: 2026-12-13 にメインが影響範囲を調査。同日、ユーザーが「脆弱性はすべて対応する」「承認なしで PR まで進めてよい」と指示した(D1)。未決事項なし
- 調査結果は 2026-12-13 時点の記録
- ルート: 通常のフロー(依存ライブラリと Node の更新)。ただし D1 のとおり手順を縮める

---

## 目的・背景

- ユーザーから「Node.js と vite に脆弱性が出ているかもしれない。調べてほしい」と依頼があった。調査の結果を受けて、ユーザーが「脆弱性はすべて対応する」と指示した
- Node.js の 2026-12-09 のセキュリティリリースの対象に、使っている 22.23.5 が入っている。`bun audit` にも 11 件の指摘がある。vite は該当しない

### 完了条件

- Node の指定(Volta・`engines`・CI)が 22.24.0 になっている
- `bun audit` の指摘が 0 件
- web と api の build と dev サーバーが今までどおり動く。drizzle-kit が今までどおり動く

### 範囲外

- `@cloudflare/vite-plugin` と `cf` を、beta 版から GA 版(2026-12-08 以降に公開)へ上げること(D3)
- Node のメジャーバージョンを 24 や 26 に上げること。Node 22 のサポートは 2027-04-30 まで
- Bun の更新
- 指摘に関係しない依存の更新

---

## 調査結果(2026-12-13 確認)

### 1. Node.js

- 2026-12-09 のセキュリティリリース(https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)。22.x の修正版は 22.24.0。22.x に該当する CVE は 14 件で、High が 4 件
  - CVE-2026-143941: HTTP/2 の `respondWithFD()` の use-after-free。未認証のリモートからプロセスを落とせる
  - CVE-2026-143942: TLS の再ネゴシエーションで証明書を差し替えても `socket.authorized` が true のまま
  - CVE-2026-143943: IPv6 のブラケット付きリテラルで IP SAN が照合されない
  - CVE-2026-143948: PEM 公開鍵のヘッダで OpenSSL が stdin を読みにいき、イベントループが止まる
- llhttp・OpenSSL・undici・zstd も更新されている
- このリポジトリでの使い道: ローカルの開発・ビルド(Volta で 22.23.5 に固定)と、CI の `deploy.yml`(`actions/setup-node` で 22.23.5)。本番は Cloudflare Workers で、Node のランタイムは載らない。TLS や HTTP/2 のサーバーとして外に公開する使い方はしていないので、実際に突かれるリスクは低い

### 2. vite

- 使っている 8.3.8 は、vitejs/vite の公開済みの advisory のどれにも該当しない(`gh api repos/vitejs/vite/security-advisories` で確認)。直近の GHSA-p4f5-76q4-ffq7 は 8.3.7 で修正済み(#33)

### 3. `bun audit`(11 件: critical 1 / high 6 / moderate 4)

すべて開発用ツールの依存。本番の Workers のバンドルには入らない。

| パッケージ | 指摘 | 経路と、範囲内の更新で直るか |
|---|---|---|
| cross-spawn 7.0.6 | Windows でのコマンド・引数の注入(critical 1・high 2) | eslint・execa(orval)が `^7.0.6`。範囲内で 7.1.1 に上がる |
| js-yaml 4.1.1 | マージキーなどで CPU を食い尽くす(high 3・moderate 1) | `@redocly/openapi-core` 1.34.11(openapi-typescript 経由)が `4.1.1` に固定。`@redocly/openapi-core` を openapi-typescript の範囲(`^1.34.6`)内の 1.34.25 に上げれば、js-yaml 4.3.3 になる |
| minimatch 10.2.5 | globparts の DoS、`escape()` の誤り(moderate 2) | `@typescript-eslint/typescript-estree` 8.58.1 が `^10.2.2`。typescript-eslint を直接の指定(`^8.50.0`)の範囲内の 8.75.0 に上げれば、minimatch 11.0.13 になる。3.x・5.x は影響範囲外 |
| ws 8.21.0 | 自動の pong 応答でメモリを使い果たす(high 1) | `@cloudflare/vite-plugin` 2.0.0-beta.v.9 と miniflare の beta 版が `8.21.0` に固定。範囲内の更新では直らない。修正版を使う GA 版のプラグイン(2.0.3、ws 8.23.1)はある(D3) |
| esbuild 0.18.20 | dev サーバーに任意のサイトからリクエストして応答を読める(moderate 1) | drizzle-kit → `@esbuild-kit/esm-loader` → `@esbuild-kit/core-utils`(非推奨。tsx に統合済み)が `~0.18.20`。最新の drizzle-kit 0.31.11 でも変わらない。drizzle-kit の配布物は `@esbuild-kit` を読み込んでおらず、インストールされるだけで実行されない |

---

## 要件

### 機能要件

- R1. ローカルと CI で使う Node を 22.24.0 にする
- R2. `bun audit` の指摘を 0 件にする

### 非機能要件

- R3. web と api の `vite build` が今までどおり成功する
- R4. web と api の dev サーバー(`bun run dev`)が今までどおり起動し、ページ・API に応答する。HMR の WebSocket が今までどおりつながる
  - ws の override が効くのは `@cloudflare/vite-plugin` と miniflare(vite は ws を自分の中に同梱していて、override の対象外)。プラグインは、vite 以外の WebSocket の接続を ws で Worker へ中継し、vite の HMR の接続は vite に任せる。アプリには WebSocket の口が無いので、中継の動作を前後で比べる手段は無い。ws の更新の確認は、プラグインと miniflare を読み込んだ dev サーバーが起動して応答すること、プラグインの upgrade の処理が HMR の接続を妨げないことで代える
- R5. lint / check-types が今までどおり通る
- R6. drizzle-kit が今までどおりスキーマを読める(esbuild の override のため)

## 仕様

- 外から観測できる振る舞い(画面・API)は変わらない
- Node: ルートの `package.json` の `volta.node` を 22.24.0、`engines.node` を `>=22.24.0` に、`deploy.yml` の `node-version` を 22.24.0 にする。README と `docs/project-overview.md` の Node の版の記述も合わせる
- `docs/project-overview.md` に、Bun の版の固定と lock の版、`overrides` の一覧と外す条件を書く(D6)
- 依存: 調査結果 3 の表のとおりに更新する(ws と esbuild は D3・D4)

---

## 未決事項

なし

## 決定事項

| ID | 決定日 | 内容 | 理由 |
|---|---|---|---|
| D1 | 2026-12-13 | 通常のフローを縮めて進める。#33 の D1・D5 にならい、受け入れ要件は R1〜R6 と完了条件の確認にとどめ、すべて ② で確認する。impl.md のドキュメントレビューと、kn-implementer による実装(VM)は省き、メインが直接更新する。acceptance.md のドキュメントレビュー、kn-code-reviewer のレビュー、コミット、PR は行う。acceptance.md の承認と理解度チェックは、ユーザーの指示によりユーザーの手を経ずに進める(理解度チェックは、希望があればマージの前に行う) | ユーザーの指示(「脆弱性全部対応して」「私の承認不要で、PR まで突っ走っていいよ」)。依存と Node の版を上げるだけで、外から見た振る舞いは変わらない |
| D2 | 2026-12-13 | Node は 22.24.0(22.x の修正版)にする。依存は調査結果 3 の表のとおりにする。typescript-eslint は、`packages/eslint-config` の指定の下限も `^8.75.0` に上げる | 指摘を解消できる最小の更新。D1 の委任のもとでメインが決めた。下限を上げると、脆弱な minimatch を使う版に戻らない |
| D3 | 2026-12-13 | ws は、ルートの `package.json` の `overrides` で 8.23.2 に固定して直す。`@cloudflare/vite-plugin` と `cf` を GA 版に上げることはしない | D1 の委任のもとでメインが決めた。GA 版は公開から数日しか経っておらず、beta 版からの変更がビルドとデプロイ(`cf build`・`cf deploy`)に及ぶ。ws は 8.x の中の更新で、API の互換が保たれる。GA 版への移行は別のタスクにし、移行のときに ws の override を外す |
| D4 | 2026-12-13 | esbuild 0.18.20 は、入れ子の `overrides`(`@esbuild-kit/core-utils` の下の esbuild)で 0.25.12 にする | D1 の委任のもとでメインが決めた。drizzle-kit を上げても直らず、ほかの esbuild(vite・tsx・orval・drizzle-kit 本体が使う)は変えたくない。0.25.12 は drizzle-kit 本体が使っている版で、新しいパッケージは増えない。`@esbuild-kit` は実行されないので、動作への影響もない。入れ子の override を記録するため、Bun 1.4.4 は `bun.lock` の `lockfileVersion` を 1 から 3 に上げる。Bun の版は `packageManager`・`deploy.yml`・kn-sandbox(`packageManager` を読む)で 1.4.4 に固定されているので、この変更を受け入れる |
| D5 | 2026-12-13 | main から `fix/40-dec-2026-vulns` を切って作業する | ほかの作業と混ぜない |
| D6 | 2026-12-13 | `overrides` の一覧と、それぞれを外す条件を `docs/project-overview.md` の「リポジトリの現状」の表に書く。Bun の版の固定と lock の版も同じ表に書く | コードレビューの指摘を受けて、D1 の委任のもとでメインが決めた。`package.json` にはコメントを書けず、外す条件がこのタスクの文書にしか無いと、プラグインを GA 版に移すときに見落とす。GA 版への移行の issue を作るかは、PR でユーザーに提案する |
