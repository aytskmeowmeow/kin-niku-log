# ADR-0009. Workers のプレビュー URL を無効にする

- 状態: 有効
- 決定日: 2026-10-12
- 出典: #20 D15(design.md の決定事項)
- 置き換え元: なし
- テスト: 未作成(`apps/web` と `apps/api` の `cloudflare.config.ts` で `previewUrls: false` であること)

## 決定

web と api の両方の Worker で、Workers のプレビュー URL(`previewUrls`)を無効にする。公開するのは本番の `*.workers.dev` の URL だけにする。

## 理由

有効のままだと、デプロイしたバージョンごとに本番とは別の URL が、誰でもアクセスできる形で発行され、決めた公開範囲より広がる。

## 影響・制約

- `workers.dev` 自体は、独自ドメインが無いため有効のまま
- PR ごとのプレビューは作らない(ADR-0026)
