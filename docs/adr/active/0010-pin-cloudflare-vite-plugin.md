# ADR-0010. @cloudflare/vite-plugin の beta を固定し、明示的に上げる

- 状態: 有効
- 決定日: 2026-10-12
- 出典: #20 D16・D17(design.md の決定事項)
- 置き換え元: なし
- テスト: 未作成(`apps/web` と `apps/api` の `package.json` で、`@cloudflare/vite-plugin` が `^` なしの同じ beta の版であり、`cf` が同じ指定であること)

## 決定

- `@cloudflare/vite-plugin` は v2 の beta を使い、api と web の両方に、`^` を付けずに同じ版で固定する。上げるときは明示的に上げる
- web の `vite.config.ts` にもこのプラグインを組み込む
- web の devDependency にも `cf` を入れ、api と同じ指定にそろえる

## 理由

- 安定版(v1)のプラグインは `cf` と互換が無く、`cf build` が通らない。v2 beta は wrangler に依存しない
- beta の版は `^` の範囲が分かりにくいので固定する
- v2 のプラグインは、web のビルド中に `cloudflare.config.ts` を読み、そこで使う `cf/config` を解決できないとビルドが失敗する。`cf/config` を使わない書き方にすると、設定ファイルの型チェックが効かなくなる

## 影響・制約

- beta への依存がある。上げるときは、api と web をそろえて明示的に上げる
- web のローカル開発も workerd の上で動く
