# ADR-0003. Cloudflare Access を使わず、認証認可はアプリ側で行う

- 状態: 有効
- 決定日: 2026-10-12
- 出典: #20 D5(design.md の決定事項)
- 置き換え元: なし
- テスト: なし: 設定が Cloudflare のアカウント(Zero Trust)にある(確認手順は `docs/operations/external-settings.md`)

## 決定

web と api の Worker の前に Cloudflare Access を置かずに公開する。DB を使う機能を公開する時点でも Access は使わず、アプリ側の認証認可(Better Auth を想定)で守る。

## 理由

今公開しているものは守るべき DB・データを持たない。Access を入れると、Access の設定、支払い情報の登録、Access と CORS・Cookie の組み合わせの複雑さを持ち込むことになり、得るものに見合わない。
