# トランスポーター 公式サイト

福岡県の運送・お引越し「トランスポーター」のホームページ。

- `public/` … サイト本体（静的HTML・画像）
- `wrangler.jsonc` … Cloudflare Workers（静的アセット配信）の設定

`main` に push すると Cloudflare Workers Builds が `npx wrangler deploy` で自動デプロイします。
