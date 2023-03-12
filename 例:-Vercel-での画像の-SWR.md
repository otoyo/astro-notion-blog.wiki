Vercel で SWR を使って画像を取得しなおしたい場合、下記ブランチのコミットを参照してください。

- [example/swr-on-vercel](https://github.com/otoyo/astro-notion-blog/commits/example/swr-on-vercel)

`srg/pages/api/blocks/[id].json.ts`　以外のファイルに `export const prerender = true` を追加する必要があることにご注意ください。